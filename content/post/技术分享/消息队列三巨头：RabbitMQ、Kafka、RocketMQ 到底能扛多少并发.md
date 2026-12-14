---
title: "消息队列三巨头：RabbitMQ、Kafka、RocketMQ 到底能扛多少并发"
description: "RabbitMQ、Kafka、RocketMQ 这三个消息队列谁的并发更高？别被跑分骗了。本文从架构基因入手讲清三者的吞吐、连接数、消费并行度、延迟四条指标的真实量级差异，解释为什么 Kafka 单机十万级而 RabbitMQ 只有万级，为什么消费者数量超过分区数就是纯闲置，以及怎么用官方压测工具测出属于你自己的数字。"
slug: "mq-concurrency-rabbitmq-kafka-rocketmq"
date: 2026-12-14T22:30:00+08:00
math: false
license: "CC BY-NC-SA 4.0"
hidden: false
comments: true
draft: false
categories: ["技术分享"]
tags:
  - 消息队列
  - RabbitMQ
  - Kafka
  - RocketMQ
  - 高并发
  - 性能测试
  - 架构选型
  - 运维
---

## 前言

"我们打算引入 Kafka，听说单机能扛百万级。"

"我们用 RabbitMQ，好像性能不太行，要不要换 Kafka？"

"到底哪个消息队列并发高？给个数。"

这类对话在架构评审桌上出现过无数次。问题在于，**"并发"这个词在消息队列这里根本没有统一答案**。

跑分网站会告诉你 Kafka 单机 100 万 msg/s，RabbitMQ 只有 5 万 msg/s，于是结论看起来很清晰——换 Kafka。但这个结论几乎总是错的，因为：

第一，两个数字是在**完全不同的架构**上测出来的，横向比较本身就不成立。

第二，也是更关键的原因——**你真正会撞到的墙，通常不是吞吐，而是消费并行度**。你的 Kafka 集群吞吐 50 万 msg/s 跑得很漂亮，但如果消费组只有 3 个分区、3 个消费者，那你的实际处理能力就是 3 个消费者的速度，剩下 49 万 7 千的吞吐能力一秒都用不上。

这篇文章要做的，是把"并发"拆成四条独立的指标，然后逐个告诉你三家分别是什么量级、**为什么是这个量级**，以及怎么用自己的数据验证。

---

## 一、先把"并发"拆成四件事

这是全文最重要的一节。后面所有的数字，都挂在这四个维度上。

### 1.1 吞吐（Throughput）

每秒能吞进去多少条消息，单位 msg/s 或 MB/s。

这是 MQ 最硬的指标，也是最常被拿来比较的那个。**但它是四个指标里最容易靠堆机器线性提升的**，所以经常不是瓶颈。

### 1.2 连接并发（Connections）

能同时挂多少个客户端连接。

这个数字经常被严重低估。RabbitMQ 用 Erlang 写的，每个连接都要占用一个 Erlang 进程和调度器时间片，**连接数一多，吞吐反而会掉**。Kafka 和 RocketMQ 这类基于 NIO 的实现，在连接数上的表现好得多。

**很多"MQ 扛不住"的事故，根因在这里**：客户端每条业务逻辑 new 一个连接，或者连接池没设上限，最后连接数打满，所有新连接被拒。

### 1.3 消费并行度（Consumer Parallelism）

**同一时刻，有多少个消费者能同时处理消息。**

这一项和吞吐完全独立，却是架构设计时最容易撞墙的地方：

| 队列 | 并行度由谁决定 |
|---|---|
| Kafka | **分区数**（partition） |
| RabbitMQ | **队列数**（同一个队列的竞争消费者是串行的） |
| RocketMQ | 消费组内的**队列数** |

规则一句话：**给 RabbitMQ 加消费者之前，先加队列。给 Kafka 加消费者之前，先加分区。给 RocketMQ 加消费者之前，先加队列。**

而这里还有一个更硬的约束：**同一个 key 的消息永远落在同一个分区/队列**。这是为了保证有序。所以如果你把整个业务都按同一个 key（比如用户 ID）打散，热点 key 会把一个分区打满，其他分区闲着——这时候你看到的现象是"集群水位很低，但消费不动"。

### 1.4 端到端延迟（Latency）

从生产者发出到消费者收到，之间隔多久。

**低延迟和高吞吐在 MQ 这里经常是取舍关系**，不是"两者都要"。

### 1.5 为什么必须拆开看

用一个例子说明。假设你的系统每秒产生 5000 条消息：

- 你的 MQ 是 Kafka，10 个分区，单机吞吐 50 万 msg/s —— **吞吐完全不是问题**
- 但你的消费组只有 2 个分区、2 个消费者，每个消费者处理 1000 条/s 也就跟不上了
- 你会看到：消费延迟持续增长、`consumer lag` 不断累积、告警疯狂响
- 而 MQ 那边一切正常，监控大盘上吞吐曲线平稳漂亮

**问题不在 MQ，在分区数配置。** 如果有人看到"消费延迟高"就去换 MQ，那才是真走了弯路。

---

## 二、架构基因：为什么它们天生不一样

要理解数字，先得理解架构。这三家实际上是**两种完全不同的物种**。

### 2.1 日志型（Kafka、RocketMQ）

```
Producer ──> 追加写入 CommitLog（顺序写磁盘）
                    │
                    ▼
              Partition 0   Partition 1   Partition 2 ...
                    │              │              │
                 Consumer A     Consumer B     Consumer C
```

核心是**日志（Log）**结构：

- 消息**追加**到磁盘上的一个顺序日志文件，绝不原地修改
- 消息有 offset，**只往后走，不删除**（删除靠保留策略，比如保留 7 天）
- 消费者拿着自己的 offset 指针往后读，读过的消息**不销毁**
- 所以 Kafka 天然支持**消息回放**——消费者重置 offset 就能重新消费一遍

**这个结构带来两个决定性优势**：

**优势一：磁盘顺序写。** 顺序写的吞吐能达到 GB/s 级，而随机写只有它的十分之一甚至百分之一。Kafka 把"每条消息写一次随机位置"变成了"全部顺序写一个文件"，这是它吞吐碾压的直接原因。

**优势二：消费和生产解耦。** 消费者读慢不阻塞生产者，消息就堆在磁盘上等着。反过来也一样。这在流量波动大的场景里价值极大——大促时消息堆积在磁盘，生产者毫发无损。

**代价**：

- 消息**必须落盘才能被读到**（虽然 `acks` 和刷盘策略可以放松），所以延迟天然比内存型高
- 内存里的数据可能被 OS page cache 缓存，不算真正的"零拷贝"体验
- offset 管理、rebalance、消息堆积治理全都是要花功夫的

### 2.2 内存型（RabbitMQ）

```
Producer ──> Exchange ──> Routing Key ──> Queue ──> Consumer
                              │                          │
                              │                    ack 确认
                              └────── 消息在内存中 ──────┘
```

核心是**队列（Queue）**结构：

- 消息进 Exchange，按 routing key 路由到队列
- 消息**常驻内存**，消费者取走后就删除
- 消费者 ack 之后消息才真正消失
- **消息不能回放**——消费掉就没了

**这个结构带来两个决定性优势**：

**优势一：延迟极低。** 消息全程在内存里，没有落盘等待，RabbitMQ 的端到端延迟能做到亚毫秒级到几毫秒级，比 Kafka 低一个数量级。

**优势二：路由灵活。** Exchange + Routing Key + Binding 这套机制，能实现复杂路由——按租户分发、按优先级分发、按内容分发、按通配符分发。Kafka 只有"分区"这一个分发维度。

**代价**：

- 消息要**复制到集群多个节点**才能确认，瓶颈从磁盘转移到了网络同步
- 内存队列在高吞吐下容易失控（后面第五节细讲）
- 集群扩展粒度粗：是把**队列**摊到不同节点，不是把一条队列的吞吐摊开
- 消息不能回放，很多场景需要额外设计

### 2.3 归纳

```
┌─────────────────────────────────────────────────────────────┐
│  日志型 (Kafka / RocketMQ)                                   │
│  分发维度：分区                                              │
│  优点：高吞吐、可回放、生产消费解耦                            │
│  缺点：延迟较高、路由能力弱、消费者管理复杂                      │
├─────────────────────────────────────────────────────────────┤
│  内存型 (RabbitMQ)                                           │
│  分发维度：Exchange + Routing Key + 队列                      │
│  优点：低延迟、路由灵活、语义直观                               │
│  缺点：吞吐较低、不能回放、集群扩展粒度粗                       │
└─────────────────────────────────────────────────────────────┘
```

**记住这个分类，选型就简单了一半。**

---

## 三、吞吐：单机量级对比

下面是基于常见配置（4C8G ~ 16C32G、1KB 左右消息、消息持久化）的**估算量级**，不是基准测试结果。

**先说清楚**：这些数字的实际浮动范围很大，取决于消息大小、持久化策略、磁盘类型（SSD vs HDD 能差 3~5 倍）、是否开压缩、acks 策略。**请务必用第六节的方法自己测一遍**，不要拿这些数字去做容量规划。

### 3.1 对照表

| 场景配置 | RabbitMQ | Kafka | RocketMQ |
|---|---|---|---|
| 稳妥生产配置<br>（持久化 + 确认） | 1万 ~ 3万 | 5万 ~ 20万 | 8万 ~ 15万 |
| 宽松配置<br>（不落盘 / 少确认） | 3万 ~ 5万 | 20万 ~ 50万 | 15万 ~ 30万 |
| 极限调优 | 10万+ | 50万 ~ 100万+ | 50万+ |
| **集群 10 节点后** | 近似线性 | **近似线性** | **近似线性** |

### 3.2 怎么读这张表

**"稳妥生产配置"和"极限调优"之间那几倍的差距，是最容易被忽略的部分。**

Kafka 从 5 万到 50 万，靠的是这几件事同时做对：

```toml
# producer 配置
acks = 1                      # 不等所有副本确认，吞吐提升明显
linger.ms = 20                # 攒批等待 20ms，用延迟换吞吐
batch.size = 65536            # 单批 64KB
compression.type = lz4        # 压缩，磁盘和网络上省一半
buffer.memory = 1GB           # 加大发送缓冲区
```

而 RabbitMQ 从 1 万到 5 万，靠的是**关掉持久化和确认**——但这两样在生产环境里通常不能关。**所以你在生产上实际拿到的是 1 万那个数，不是 5 万。**

**这两家"极限调优"的数字都是拿生产环境的可靠性换来的。** 拿极限值去做规划，事故会教你做人。

### 3.3 为什么 Kafka 单机能到十万级

拆开看，一个 broker 每秒处理 10 万条 1KB 消息要做这些事：

```
10万条 × 1KB = 100MB/秒 的写入量
   ↓
顺序写 CommitLog → 顺序写吞吐 500MB/s ~ 2GB/s（NVMe）
   ↓  不到 1/5 的带宽占用
3 副本复制 → 网络传输 200MB/秒
   ↓
零拷贝（sendfile）把数据从 page cache 直接发给消费者
   ↓
acks=1 只需等 leader 落盘，不用等全部副本
```

**注意第 4 步：acks=1。** 这意味着 leader 写成功就算成功，副本落后是允许的。这换来了吞吐，代价是极端情况下 leader 挂掉可能丢消息。

### 3.4 为什么 RabbitMQ 单机只有万级

同样的 10 万条/s，RabbitMQ 要做：

```
10万条 × 1KB = 100MB/秒
   ↓
写入内存队列 → 内存带宽不是问题
   ↓
BUT：每条消息要复制到集群其他节点 → 网络同步是串行等待点
   ↓
BUT：Erlang 调度器是单核的，每条消息的收发都要进程调度
   ↓
BUT：持久化消息要写磁盘（RabbitMQ 的持久化队列会刷盘）
```

**三个瓶颈叠加，w 数就卡住了。** 其中 Erlang 调度器是最硬的墙——它是单核的，靠多核加机器是加不上去的。这也是为什么 RabbitMQ 的扩展只能是"多个节点分摊不同队列"，而不是"一个队列跑得更快"。

### 3.5 一个必须知道的反常识点

**RabbitMQ 的单机吞吐，在消息变大时会剧烈下降。**

因为 RabbitMQ 的消息在内存里是连续存储的，消息越大，内存分配和复制的开销越线性增长。而 Kafka 的顺序写对消息大小不敏感（只要不超过 `batch.size`）。

所以：

- **小消息场景**（日志、埋点、状态事件）：Kafka 优势巨大
- **大消息场景**（比如几 MB 的文件内容）：差距会显著缩小，RabbitMQ 用 Streams 类型队列也能上到十万级

---

## 四、连接并发与消费并行度

### 4.1 连接数：RabbitMQ 是最脆弱的

| | 单节点建议连接数 | 硬上限量级 | 备注 |
|---|---|---|---|
| RabbitMQ | **1000 ~ 2000** | 约 1万 | Erlang 调度器压力 |
| Kafka | 1万 ~ 5万 | 取决于 fd 上限 | NIO 模型，成本低 |
| RocketMQ | 1万+ | 取决于 fd 上限 | 5.x Proxy 模式无硬限 |

**RabbitMQ 官方建议单节点连接数控制在 1000 左右。** 超过这个数，吞吐会**下降**而不是上升——因为 Erlang 的调度器开始频繁上下文切换。

排查 RabbitMQ 性能问题时有个经典手法：**把客户端连接数从 1 降到 0.5 个消费者，看看吞吐是升了还是降了。** 如果降了，说明瓶颈在调度器。

Kafka 用的是 Java NIO，一个线程管理成千上万个连接（epoll），连接数的边际成本极低。所以 Kafka 特别适合"海量设备/客户端上报"这种连接数爆炸的场景。

### 4.2 消费并行度：三个最容易配错的地方

**Kafka——分区数是硬天花板**

```
Topic: order-events (10 个分区)

消费者组 group-a:
  consumer-1 → partition 0
  consumer-2 → partition 1
  ...
  consumer-10 → partition 9
  consumer-11 → ??? 空闲！没有分区给它了
```

**加到第 11 个消费者时，它什么都不干，只会白白占一个连接和心跳。** 这是 Kafka 新手最常见的资源浪费。

而且要注意：**消费组之间是互相隔离的**。同一个 Topic 可以被多个消费组各自完整消费一遍——这正是 Kafka 实现"广播"的方式。

**RabbitMQ——同一个队列的消费者是串行的**

```bash
# 5 个消费者连到同一个队列 → 同时只有 1 个在干活
rabbitmqctl list_queues name messages consumers
# my-queue  0  5     ← 5 个消费者，1 个活跃，4 个空转
```

要并行消费，得**建 5 个队列**，然后每个队列绑一个消费者。这就是为什么 RabbitMQ 里"队列数"是并行度的唯一来源。

**RocketMQ——消费组内按队列并行**

类似 Kafka，但队列在创建 Topic 时或运行时指定（`MessageQueue` 数量）。

### 4.3 Rebalance：Kafka 独有的痛

消费者数量变化、分区分布变化、消费者超时，都会触发 **Rebalance**——重新分配分区。

Rebalance 期间，**整组消费者都要停止消费**。如果 Rebalance 频繁发生（消费者心跳超时、网络抖动、频繁扩缩容），你的消费延迟会剧烈抖动。

调优要点：

```properties
# session.timeout.ms  心跳超时，默认 45s
# heartbeat.interval.ms 心跳间隔，默认 3s
# max.poll.interval.ms 单批处理最大间隔，默认 5 分钟
```

**最常见的翻车场景**：消费者处理一批消息要 6 分钟，超过了默认的 `max.poll.interval.ms`（5 分钟），被认为死了 → 触发 Rebalance → 消息重复消费 → 又超时 → 死循环。

解法：调大 `max.poll.interval.ms`，**或者**把单批处理时间降下来。

### 4.4 预取（Prefetch）：RabbitMQ 的内存杀手

```bash
# 危险配置：消费者一次预取无限多条消息
consumer.prefetch(0)   # 0 = 无限
```

**这是 RabbitMQ 生产环境最经典的事故。** 消费者处理得慢，但 prefetch 是无限的，RabbitMQ 会把队列里的消息全部推给这个消费者，**堆在客户端内存里**。服务端日志不会报错，监控上"堆积"指标甚至是 0（因为消息已经离开队列了），直到客户端 OOM。

正确做法：

```java
channel.basicQos(10);   // 每个消费者最多预取 10 条
```

**prefetch 的值是速度与内存的权衡**：值太小则网络往返频繁（吞吐上不去），值太大则内存可能爆掉。经验值是 `并发消费者数 × 每个消费者处理的批大小`，从 10~50 开始调。

---

## 五、RabbitMQ 独有的三个坑

Kafka 和 RocketMQ 在这一点上反而是安全的，RabbitMQ 需要额外注意。

### 5.1 Classic Queue 的内存失控

RabbitMQ 3.x 之前的 **Classic Queue（经典队列）**，队列状态由单个 Erlang 进程维护。消息量大或消费跟不上时，队列状态会占满内存，触发 **flow control（流控）**，生产端被阻塞。

更糟的是：**消息会堆在磁盘的 msg_store 里（Lazy Queue 机制），但队列元数据仍然在内存中膨胀**。经典队列处理不了超过几十万条消息的规模。

### 5.2 三种队列类型怎么选

| 队列类型 | 原理 | 适用场景 | 吞吐 |
|---|---|---|---|
| **Classic Queue** | 单节点存储 | 低吞吐、简单场景 | 万级 |
| **Quorum Queue** | Raft 复制 | **生产默认选这个** | 中等 |
| **Stream** | Kafka 式日志 | 高吞吐、大数据量 | 十万级 |

**Quorum Queue** 基于 Raft 协议做多副本，节点故障时能自动切换，数据安全性好，是 RabbitMQ 3.8+ 之后生产环境的推荐选择。代价是每次写入都要多数副本确认，吞吐比经典队列低一些。

**Stream** 是 RabbitMQ 3.9 引入的，把消息存成日志结构，吞吐能到几十万 msg/s，语义接近 Kafka。**如果你要的是 Kafka 的吞吐但离不开 RabbitMQ 的路由能力，就用 Stream。**

**Quorum Queue 有一个额外优势：它支持"消费后重投"（Poison Message Handling）**——消息被 ack 之后还能再取回来，处理失败可以重新投递。经典队列做不到。

### 5.3 镜像队列 vs Quorum Queue

老版本的 Mirrored Queue 有个致命问题：**主节点挂了之后，队列在选举期间处于不可用状态**。而 Quorum Queue 用 Raft，切换是秒级的且保证不丢数据。

新项目直接用 Quorum Queue，不要再用 Mirrored Queue。

---

## 六、压测：测出属于你自己的数字

**任何跑分网站上的数字都不该直接用于你的容量规划。** 消息大小、持久化策略、磁盘、payload 是否相同、有多少生产者和消费者——这些都会让结果差几倍。

好消息是，三家都自带官方压测工具，而且都不难跑。

### 6.1 RabbitMQ

```bash
# 启动压测工具（RabbitMQ 3.8+ 自带）
rabbitmq-perf-test --help

# 基础测试：1 生产者 1 消费者，10 条消息
rabbitmq-perf-test --uri amqp://guest:guest@localhost:5672/%2f \
  --queue perf-test --size 1024 --producers 1 --consumers 1 \
  --messages 1000000

# 模拟真实场景：多生产者多消费者
rabbitmq-perf-test --uri amqp://guest:guest@localhost:5672/%2f \
  --queue perf-test --size 1024 --producers 4 --consumers 8 \
  --messages-per-second 1000 \
  --queue-type quorum
```

**压测时一定要盯这三个指标**：

```bash
# 另开一个终端，实时看队列状态
watch -n 1 "rabbitmqctl list_queues name messages consumers memory"

# 看内存水位（最关键的指标）
rabbitmqctl status | grep -A5 "Memory"
```

**如果 `consumers` 远大于 1 但 `messages` 持续下降很慢，说明并行度配置有问题**，不是 RabbitMQ 慢。

### 6.2 Kafka

```bash
# 生产者压测
bin/kafka-producer-perf-test.sh \
  --topic perf-test --num-records 1000000 \
  --record-size 1024 --throughput -1 \
  --producer-props acks=1 linger.ms=20 batch.size=65536 compression.type=lz4

# 消费者压测
bin/kafka-consumer-perf-test.sh \
  --topic perf-test --num-records 1000000 \
  --consumer-props fetch.max.bytes=52428800

# 查看消费延迟（关键指标）
bin/kafka-consumer-groups.sh --bootstrap-server localhost:9092 \
  --describe --group <你的消费组>
```

**`--describe` 输出的 LAG 列是最重要的健康指标。** 如果 LAG 持续增长，说明消费能力跟不上生产速度——这时候该加分区，不是加 MQ。

### 6.3 RocketMQ

```bash
# 官方基准测试工具
bash tools.sh org.apache.rocketmq.tools.benchmark.Startup \
  --topic perf-test \
  --threadCount 16 \
  --messageSize 1024 \
  --sendMessagePerThread 10000

# 查看消费进度
mqadmin consumerProgress -n localhost:9876 -g consumer-group-name
```

### 6.4 压测的四个纪律

**一、必须用真实大小的消息。** 1KB 的跑分结果对 100KB 的消息毫无参考价值。消息大小对吞吐的影响是**非线性**的。

**二、必须包含确认机制。** Kafka 的 `acks=0`（不等确认）跑出来的数字，比 `acks=all` 高一个数量级——但那等于消息发出去就当成功了，broker 挂了全丢。**压测配置必须和生产配置一致。**

**三、必须测试集群，而不是单机。** 单机瓶颈和集群瓶颈的成因完全不同。而且要注意：**10 个 broker 不等于 10 倍吞吐**，因为每个 broker 的磁盘和 CPU 都在抢同一台机器的资源。

**四、必须跑够长时间。** 短时压测测不出内存泄漏、GC 抖动、磁盘碎片这些慢病。至少跑 30 分钟，并且观察内存曲线是不是单调上升。

### 6.5 一个容易被跳过的步骤

**压测完之后，把生产配置改回去，再用相同方法复测一次。**

很多团队压测时为了跑出好数字改了配置，测试通过后就忘了改回去，到生产才发现参数全是压测用的激进值。**把压测配置和变更记录一起存档。**

---

## 七、集群扩展：三者怎么横向扩

### 7.1 Kafka

```
Topic 有 P 个分区，分布在 B 个 broker 上

加 broker → 新分区可以分布到新 broker → 吞吐上升
加分区 → 消费并行度上升
```

扩展性最好，但有约束：

- **单 Topic 分区数上限**（默认几千，取决于 broker 配置）
- **分区只能增不能减**（曾经支持删分区，新版本又去掉了）
- **同一分区的副本不能跨多个可用区**——否则延迟会飘
- 分区多 → 每个分区文件小 → **文件句柄和元数据开销上升**，而且**每个 broker 要维护更多分区状态**

### 7.2 RocketMQ

和 Kafka 类似，通过 **broker group** 扩展。每个 broker group 独立存储，互不影响。

优势是 **NameServer 极轻量**——它只是路由注册中心，broker 定期上报，不像 ZooKeeper 那样成为性能瓶颈和单点故障。

5.x 版本引入的 **Proxy** 组件意义重大：它把长连接管理和协议转换下沉到无状态的 Proxy 层，让客户端可以用 gRPC/HTTP 接入。这让 RocketMQ 具备了 Kafka 那种"客户端语言无关"的能力。

### 7.3 RabbitMQ

扩展方式最"粗"：**把队列分摊到不同节点**。

```bash
# 看集群里队列在各节点的分布
rabbitmqctl list_queues name node messages
```

问题在于：

- **一条队列不能被拆分**（除了 Streams 的分片特性）
- 队列分摊靠的是 **hash ring**，如果热点队列只有一个，它就只在一个节点上——**加机器没用**
- 集群节点数建议是奇数（3、5、7），避免脑裂

### 7.4 扩展性对比

| | 扩展方式 | 线性度 | 主要限制 |
|---|---|---|---|
| Kafka | 加 broker + 加分区 | 接近线性 | 分区数上限、元数据开销 |
| RocketMQ | 加 broker group | 接近线性 | NameServer 单点（可集群） |
| RabbitMQ | 加节点分摊队列 | **非线性** | 单队列不可拆、hash 分布 |

---

## 八、选型：别问"谁更强"

选型决策的顺序应该是这样的：

### 8.1 第一步：看业务语义

**你需要消息回放吗？**（消息被消费后还要能再消费一遍）

- 需要 → **Kafka / RocketMQ**（日志结构，offset 可重置）
- 不需要 → RabbitMQ 完全可以

**你需要复杂路由吗？**（按租户、优先级、内容类型分发到不同消费者）

- 需要 → **RabbitMQ**（Exchange + Routing Key + Binding 组合能表达很复杂的规则）
- 只需要"按 key 哈希分发" → Kafka/RocketMQ 的分区也够

**你需要延迟消息 / 定时消息吗？**

- 需要 → **RocketMQ**（原生支持任意精度延迟消息、消息回溯）
- 只要简单的过期 → RabbitMQ 的 TTL + 死信队列可以做
- 要精确的定时触发 → RocketMQ 或专门的延迟队列方案

**你需要事务消息吗？**（消息发送和本地事务的最终一致）

- 需要 → **RocketMQ**（原生事务消息）
- 能接受"本地消息表"方案 → 任何 MQ 都能凑合

### 8.2 第二步：看流量特征

```
┌────────────────────────────────────────────────────────────┐
│  高吞吐（日增千万级）、可容忍批量延迟、消费者能并行         │
│  → Kafka                                                  │
├────────────────────────────────────────────────────────────┤
│  电商/订单、需要延迟消息、事务消息、需要顺序               │
│  → RocketMQ                                               │
├────────────────────────────────────────────────────────────┤
│  中等吞吐、要求低延迟、复杂路由、任务分发、堆积需人工处理    │
│  → RabbitMQ                                              │
└────────────────────────────────────────────────────────────┘
```

### 8.3 第三步：看团队和运维成本

这一项经常被低估，但它往往才是决定因素：

| | RabbitMQ | Kafka | RocketMQ |
|---|---|---|---|
| 运维复杂度 | **低** | 中（ZKKRaft 后降低） | **高** |
| 监控指标数量 | 少 | 多（滞后、ISR、GC） | 多 |
| 客户端语言支持 | 好 | 好 | 弱（Java 生态为主） |
| 社区/文档 | 极好 | 极好 | 好（中文文档最全） |
| 资源占用 | 低 | **高**（JVM + 页面缓存） | 高 |

**Kafka 和 RocketMQ 都是 JVM 应用**，内存占用和 GC 调优是绕不开的功课。RocketMQ 更重一些——NameServer + Broker +（可选）Proxy，一套最小集群至少三个进程。

**如果你的团队没有专职运维，RabbitMQ 的运维成本优势是巨大的。**

---

## 九、生产环境容量规划

### 9.1 三个必答问题

**问题一：峰值每秒多少条？**

不要用日均。**用峰值**，通常是日均的 5~10 倍。因为大促、批量任务、数据回补这些场景都会制造尖峰。

**问题二：单条消息多大？**

这个数字决定了存储和带宽：

```
峰值吞吐 (MB/s) = 峰值条数/s × 平均消息大小 (KB)
```

**问题三：消息要留多久？**

磁盘容量：

```
存储需求 = 日增消息量 × 保留天数 × 副本数 × (1 + 索引开销)
```

举例：日增 5000 万条 × 1KB × 保留 7 天 × 3 副本

```
50,000,000 × 1KB = 50 GB/天
50 GB × 7 = 350 GB
350 GB × 3 副本 = 1.05 TB
再留 30% 余量 → 约 1.4 TB
```

### 9.2 Kafka 的磁盘规划

Kafka 的磁盘是**按分区顺序写**的，所以：

- **单个分区目录不能超过单块磁盘容量**（默认 `log.dirs` 是多块盘，但分区目录是固定分配的）
- **每个 broker 的磁盘要预留 30% 以上空间**——磁盘写满会直接导致分区不可用
- 保留策略用 `retention.bytes`（按大小）和 `retention.ms`（按时间）双保险

### 9.3 监控必须盯的指标

**Kafka：**

```bash
# 消费滞后（最重要的指标）
kafka-consumer-groups.sh --bootstrap-server localhost:9092 --describe --group <group>

# 关键 JMX 指标
kafka.server:type=BrokerTopicMetrics,name=MessagesInPerSec
kafka.server:type=ReplicaManager,name=UnderReplicatedPartitions   # 必须为 0
kafka.server:type=BrokerTopicMetrics,name=TotalFetchRequestsPerSec
```

**`UnderReplicatedPartitions` 不为 0 是严重告警**，意味着副本没跟上，节点挂了会丢数据。

**RabbitMQ：**

```bash
# 队列积压
rabbitmqctl list_queues name messages consumers memory

# 未确认消息数（关键健康指标）
rabbitmqctl list_queues name messages_unacknowledged

# 连接数
rabbitmqctl list_connections pid user peer_host peer_port state

# 内存水位（超过 40% 要预警，85% 会阻塞发布者）
rabbitmqctl status | grep -A8 "Memory"
```

**`messages_unacknowledged` 持续增长 = 消费者卡住了**，比看 `messages` 更早发现问题。

**RocketMQ：**

```bash
# 消费进度差异
mqadmin consumerProgress -n localhost:9876 -g <消费组>

# Broker 关键指标（走 HTTP 接口）
curl http://broker-ip:10911/rocketmq/brokerRuntimeStats
```

### 9.4 三个必须设的告警

**告警一：消费滞后（Lag）持续增长**

这是最重要的告警。**Lag 增长意味着数据在堆积**，而且堆积到一定程度消费者就再也追不上了（处理速度追不上生产速度时，Lag 会发散而不是收敛）。

```yaml
# Kafka 用 Burrow 或 kafka_exporter
- 告警: consumer_lag_growing
  条件: lag 持续 5 分钟增长且超过阈值
  等级: P1
```

**告警二：队列/分区堆积**

对 RabbitMQ 是 `messages` 队列长度，对 RocketMQ 是消费组差异。

**告警三：内存水位（RabbitMQ 专用）**

超过 40% 预警，超过 85% RabbitMQ 会**阻塞所有发布者**——这是 RabbitMQ 特有的雪崩模式。

---

## 十、常见误区

### 误区 1："Kafka 吞吐高，所以选 Kafka"

吞吐只是四个指标之一。如果你的业务需要延迟消息、需要事务消息、需要复杂路由，Kafka 一个都给不了。**先看语义，再看性能。**

### 误区 2："RabbitMQ 太慢，换成 Kafka"

先确认三件事：

1. RabbitMQ 用的队列类型是不是 Classic Queue（换 Quorum 或 Stream 可能直接解决）
2. prefetch 是不是设成了 0（无限预取）
3. 消费并行度够不够（队列数是不是只有一个）

这三条任意一条不对，都不需要换 MQ。**换 MQ 的迁移成本很高，而这三个参数的调整成本几乎为零。**

### 误区 3："消费延迟高是 MQ 的问题"

**99% 的情况不是。** 消费延迟高的排查顺序：

```
1. 消费并行度够不够？（分区/队列数 vs 消费者数）
2. 单条消息处理耗时是不是变长了？（下游接口变慢、GC、锁竞争）
3. 消费者有没有在 Rebalance？（消费组日志）
4. 消费者有没有频繁重试？（毒消息导致死循环）
5. 最后才怀疑 MQ
```

第 2 条是最常见的：**你的下游服务从 10ms 变成 500ms，MQ 一点没变，但延迟指标翻了几十倍。**

### 误区 4："消息队列能保证不丢消息"

**取决于你的配置，不是取决于产品。**

Kafka 要 `acks=all` + `min.insync.replicas >= 2` + 副本跨可用区。
RabbitMQ 要持久化队列 + 持久化消息 + publisher confirm + Quorum Queue。
RocketMQ 要同步双写/主从同步刷盘。

**任何一项没配好，"不丢"就不成立。** 而且大部分丢消息的事故不是 MQ 丢的，是**消费端处理成功但 ack 失败导致重复消费**，或者反过来——**处理失败但 ack 成功导致消息静默丢失**。

消费端必须**幂等**。这是使用 MQ 的硬性要求，不是可选项。

### 误区 5："集群部署了所以性能是单机的 N 倍"

**不保证。**

- Kafka 加 broker 还要**加分区**，不然新 broker 闲着
- RabbitMQ 加节点但只有一条热点队列，性能几乎不变
- 三个 JVM 进程（尤其 RocketMQ 的 NameServer + Broker + Proxy）抢同一台机器的 CPU 和内存，可能比单机还慢

**扩容后一定要重新压测。**

---

## 十一、一张速查表

存下来，选型的时候对着看。

| 维度 | RabbitMQ | Kafka | RocketMQ |
|---|---|---|---|
| **架构类型** | 内存队列型 | 日志型 | 日志型 |
| **架构基因** | Erlang | Java + Scala | Java |
| **单机吞吐（生产配置）** | 1万 ~ 3万 msg/s | 5万 ~ 20万 msg/s | 8万 ~ 15万 msg/s |
| **集群吞吐** | 非线性（按队列摊） | 近线性 | 近线性 |
| **端到端延迟** | **亚毫秒 ~ 几毫秒** | 几毫秒 ~ 几十毫秒 | 几毫秒 ~ 几十毫秒 |
| **单节点连接建议** | **1000 ~ 2000** | 1万+ | 1万+ |
| **消费并行度上限** | 队列数 | 分区数 | 消费组队列数 |
| **消息回放** | ❌（Stream 可） | ✅ | ✅ |
| **延迟/定时消息** | TTL + DLX（较别扭） | ❌ | ✅ **原生支持** |
| **事务消息** | ❌ | ❌ | ✅ |
| **复杂路由** | ✅ **Exchange/Routing Key** | ❌ | 有限 |
| **顺序保证** | 单队列有序 | 单分区有序 | 单队列有序 |
| **消费语义** | 竞争消费 / 广播 | 消费组（广播） | 消费组（广播） |
| **消息堆积治理** | 需人工/策略 | 保留策略自动 | 保留策略自动 |
| **运维复杂度** | **低** | 中 | 高 |
| **客户端语言** | 好 | 好 | 弱（Java 生态为主） |
| **典型选型场景** | 任务分发、低延迟、复杂路由 | 日志、埋点、流处理 | 电商订单、延迟消息、事务 |

---

## 十二、总结

回到最初的问题——**"这几个队列能扛多少并发"**。

准确答案是：

- **Kafka** 单机 5 万 ~ 20 万 msg/s（日志型 + 顺序写 + 零拷贝），集群近线性扩展，是三者里吞吐天花板最高的
- **RocketMQ** 单机 8 万 ~ 15 万 msg/s，吞吐和 Kafka 同档，但多了延迟消息和事务消息这两个杀手级功能
- **RabbitMQ** 单机 1 万 ~ 3 万 msg/s（生产配置），低一个数量级，但换来**亚毫秒延迟**和**最灵活的路由能力**

**但这些数字都不是你该关心的。**

真正该关心的是：**你的业务需要消息回放吗？需要延迟消息吗？需要复杂路由吗？消费并行度的天花板在哪？**

前三个问题决定选型，第四个问题决定你会不会在线上半夜被人叫醒。而**吞吐**，在绝大多数实际项目里，都是三个最容易满足的指标。

最后一句实用建议：**上线前一定用官方压测工具测一遍自己的场景**，配置跟生产保持一致。跑分网站的数字只能用来排除明显不合适的选项，不能用来做容量规划。

---

## 参考资料

- RabbitMQ 官方性能测试文档：https://www.rabbitmq.com/docs/perf-test
- RabbitMQ 队列类型对比：https://www.rabbitmq.com/docs/queues
- RabbitMQ 流式队列：https://www.rabbitmq.com/docs/streams
- Apache Kafka 官方性能测试工具：https://kafka.apache.org/documentation/#benchmarking
- Kafka 生产者配置文档：https://kafka.apache.org/documentation/#producerconfigs
- RocketMQ 基准测试工具：https://rocketmq.apache.org/docs/benchmark/
- RocketMQ 延迟消息：https://rocketmq.apache.org/docs/featureMessage/02delaymessage/
- 阿里云消息队列选型文档
- 《Kafka: The Definitive Guide》(O'Reilly)
- 本文姊妹篇：《Kafka完全指南：从应用场景到实战部署》
