---
title: "Rust 完全指南：从所有权到异步，系统级编程的现代答案"
description: "为什么 Rust 能同时做到零运行时开销和内存安全？本文从设计理念讲起，逐层拆解所有权、借用检查、生命周期、Trait、泛型、错误处理、并发与 async/await，并用一个完整的命令行工具实战串起全部知识点，最后给出 Go/C++/Java 开发者的迁移对照表与三个月学习路线。"
slug: "rust-complete-guide-ownership-async-systems-programming"
date: 2026-12-14T10:30:00+08:00
math: false
license: "CC BY-NC-SA 4.0"
hidden: false
comments: true
draft: false
categories: ["Rust"]
tags:
  - Rust
  - 所有权
  - 借用检查
  - 生命周期
  - Trait
  - 泛型
  - 异步编程
  - Tokio
  - Cargo
  - 系统编程
  - 内存安全
  - 并发
  - 学习路线
---

## 前言

你可能听过这么一句话：

> "Rust 是近十年最有可能是 C++ 之后的系统级编程语言的继承者。"

Linux 内核、Firefox、Windows 内核、NVIDIA 的固件、腾讯的万亿级日志系统，全都在用 Rust 写那些"错了就出人命"的代码。这不是营销话术，是实打实的代码量。

但问题来了：**你为什么要学一门这么"反人类"的语言？**

我第一次写 Rust 的时候也是满头问号。一个函数传进去一个 String，编译器说"这里发生了 move，值不能再用了"；明明只是把引用传下去，非得让我标注生命周期 `'a`；想返回两个引用，还得跟编译器"讨价还价"。写完一个功能，编译错误比业务代码还多。

后来我想明白了一件事：**Rust 的那些"麻烦"，不是编译器在为难你，而是编译器在替你做 C++ 里必须靠人肉代码审查才能保证的事情。**

C++ 里的 `std::shared_ptr` 循环引用、`std::string_view` 悬垂指针、`new` 忘记 `delete`、数据竞争（data race）——这些在 Rust 里全部是**编译错误**，不是"运行一万次可能挂一次"。

这篇教程，我按"从零到能写出生产代码"的顺序，把 Rust 的核心机制讲透。不堆概念，每一节都用能跑的代码说明，最后用一个完整的命令行工具收尾。

---

## 一、Rust 是什么：为谁设计的

### 1.1 一句话定位

Rust 是一门**编译期保证内存安全、零运行时开销、无 GC 的静态编译型语言**。

这三个词每一个都很重：

- **编译期保证内存安全**：不是靠运行时检查、不是靠代码规范，而是靠编译器在编译时就拒绝所有违反安全规则的代码。
- **零运行时开销**：没有 GC，没有引用计数（大部分场景），没有 VM。编译出来就是原生机器码，性能对标 C/C++。
- **无 GC**：这意味着没有 STW（Stop-The-World）停顿，延迟是稳定的。

### 1.2 它在什么场景下最香

| 场景                     | 适合度   | 原因                                                       |
| ------------------------ | -------- | ---------------------------------------------------------- |
| **CLI 工具**             | ⭐⭐⭐⭐⭐ | 启动快（几毫秒）、单文件分发、体积小                       |
| **后端服务 / 微服务**     | ⭐⭐⭐⭐⭐ | Tokio 生态成熟，无 GC 停顿，内存占用可控                   |
| **系统组件 / 代理 / 网关** | ⭐⭐⭐⭐⭐ | 内存安全 + 零拷贝 + 高并发                                 |
| **嵌入式 / 固件**         | ⭐⭐⭐⭐⭐ | 可 `no_std`，无操作系统依赖                                 |
| **WebAssembly**          | ⭐⭐⭐⭐⭐ | 体积小、启动快、无 JIT 依赖                                 |
| **GUI 桌面应用**         | ⭐⭐⭐⭐   | Tauri 用 Rust 做后端，前端用 Web 技术                      |
| **数据科学 / 数值计算**   | ⭐⭐⭐    | ndarray 生态在成熟中，Python 生态目前更强                   |
| **快速业务原型**         | ⭐⭐     | 编译期心智负担大，写起来比 Go/Python 慢                     |

### 1.3 和 Go 的对比（如果你主要写 Go）

这是最多人拿来对比的一组，我给你一张直白的表：

| 维度         | Go                    | Rust                                |
| ------------ | --------------------- | ----------------------------------- |
| 内存安全     | GC 保证（延迟停顿）   | 编译期保证（无停顿）                |
| 运行时开销   | GC + 调度器           | 接近零                              |
| 编译速度     | 极快（秒级）          | 慢（大型项目分钟级）                |
| 并发模型     | goroutine + channel   | 线程 + `async/await`（Tokio）       |
| 错误处理     | `error` 显式层层传递 | `Result<T, E>` + `?` 运算符         |
| 空值处理     | `nil`（有陷阱）       | `Option<T>`，编译器强制处理          |
| 泛型/抽象    | interface + 生成代码  | Trait（静态派发，零成本）            |
| 学习曲线     | 1 周能上手            | 1-3 个月写出舒服的代码               |

一句话总结：**Go 用"简单"换"性能上限"，Rust 用"难写"换"你写不出内存 bug"。**

### 1.4 和 C++ 的对比

Rust 相对 C++ 的核心增量，不在性能（两者接近），而在**用类型系统把错误消灭在编译期**：

- C++ 的 RAII 是"约定"，忘了写析构就泄漏；Rust 的 `Drop` 是"语言保证"。
- C++ 的智能指针会**循环引用**导致泄漏；Rust 的 `Rc`/`Arc` 靠**编译器的借用检查**堵死了这条路。
- C++ 的迭代器失效是"十大 UB 之一"；Rust 用借用检查直接禁止。
- C++ 的 `std::span` / `string_view` 悬垂指针；Rust 的 `&str` 有生命周期保护。

---

## 二、先把环境装上

### 2.1 安装 Rust

Linux / macOS：

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
```

Windows：

```powershell
winget install Rustlang.Rustup
```

装完**务必关掉终端重开**，然后：

```bash
rustc --version
# rustc 1.83.0 (05db9831e 2024-10-17)

cargo --version
# cargo 1.83.0 (05db9831e 2024-10-17)
```

### 2.2 rustup：版本管理

`rustup` 是 Rust 的官方工具链管理器，类似于 Node 的 `nvm`、Python 的 `pyenv`。

```bash
# 查看已安装的工具链
rustup toolchain list

# 安装最新稳定版
rustup toolchain install stable

# 临时用 nightly（跑实验特性时）
rustup toolchain install nightly
cargo +nightly build

# 为某个项目固定 nightly（CI 常用）
rustup override set nightly
```

三条重要的稳定性承诺，帮你判断能不能上生产：

- **Stable**：每 6 周发一次，向后兼容，可以放心用于生产。
- **Beta**：stable 的下个版本，测试新特性用。
- **Nightly**：随时可能崩，只用于实验。

### 2.3 Cargo：包管理 + 构建 + 测试

Cargo 把"编译、依赖管理、测试、文档、发布"全包了，这一点体验上和 Go 的 `go mod` 很像，但更完整。

```bash
# 创建一个项目
cargo new hello_rust
cd hello_rust

# 目录结构
# hello_rust/
# ├── Cargo.toml      ← 项目清单（相当于 package.json）
# ├── src/
# │   └── main.rs     ← 入口
# └── target/         ← 编译产物（会自动 gitignore）

# 编译并运行
cargo run

# 快速迭代（只改业务代码时，编译快很多）
cargo watch -x run        # 需要 cargo install watch

# 跑测试
cargo test

# 只跑某个测试
cargo test test_name

# 性能基准测试
cargo bench                # 需要 nightly

# 生成文档并在浏览器打开
cargo doc --open

# 静态检查（Clippy，官方 lint 工具，强烈建议装）
cargo clippy -- -D warnings

# 格式化（rustfmt）
cargo fmt

# 编译 release 版（会做 LTO 和优化）
cargo build --release
```

### 2.4 Cargo.toml：项目清单

```toml
[package]
name = "hello_rust"
version = "0.1.0"
edition = "2021"          # Rust 2015 / 2018 / 2021 / 2024

[dependencies]
serde = { version = "1.0", features = ["derive"] }
tokio = { version = "1", features = ["full"] }
anyhow = "1.0"

[dev-dependencies]
criterion = "0.5"

[profile.release]
opt-level = 3             # 0-3，3 是最高
lto = "thin"              # 链接时优化，进一步压缩体积、提升性能
codegen-units = 1        # 单个编译单元，编译慢但产物更快
panic = "abort"          # 崩溃时直接 abort，不抛异常
strip = true              # 去掉符号表，体积小一大截
```

**`edition` 是什么意思？** Rust 用"版本（edition）"来演进语言，同时保证向后兼容。你可以用 2021 edition 的编译器写 2015 edition 的老代码。这比 Go 每次大版本变更语法（1.18 → 1.21 的 `for` 变化）温和得多。

### 2.5 第一个程序

`src/main.rs`：

```rust
fn main() {
    let name = "刘木深";
    let age = 35;

    println!("你好，{}！今年 {} 岁。", name, age);

    // Rust 也支持具名参数风格
    println!("{name} 的年龄是 {age}");
}
```

```bash
cargo run
# 你好，刘木深！今年 35 岁。
```

第一个细节：Rust 里的字符串有两类。

| 类型      | 所有权 | 可增长 | 用途                         |
| --------- | ------ | ------ | ---------------------------- |
| `&str`    | 借用   | 不可   | 字面量、切片，视图（view）   |
| `String`  | 拥有   | 可     | 拥有堆上数据的字符串         |

`"hello"` 是 `&'static str`（编译进二进制），`String::from("hello")` 是拥有数据的堆分配。函数参数传 `&str`，能接字面量也能接 `&string`，这是 Rust API 设计的一条重要惯例（Go 里的 `string` / `[]byte` 之分就是同一个痛点）。

---

## 三、所有权：Rust 的灵魂

这是整个语言最重要的一章。理解它，Rust 就理解了一半。

### 3.1 为什么需要所有权

```rust
fn main() {
    let s1 = String::from("hello");
    let s2 = s1;                 // 注意：这里发生的是"移动"，不是复制

    println!("{}", s1);          // ❌ 编译错误！
}
```

```
error[E0382]: borrow of moved value: `s1`
 --> src/main.rs:5:20
  |
3 |     let s1 = String::from("hello");
  |            ----- move occurs because `s1` has type `String`,
  |                          which does not implement the `Copy` trait
4 |     let s2 = s1;
  |               -- value moved here
5 |     println!("{}", s1);
  |               ^^^^^ value borrowed here after move
```

**同样的代码在 C++ 里会怎样？** 如果是裸指针，会 double free；如果是 `std::string`，是拷贝，代价是堆分配 + 内存拷贝。Rust 选了第三条路：**移动**。

内存模型变得极其直观：

```
s1 栈帧:  [ptr: 0x7f3a | len: 5 | cap: 5]  ──X──> 堆: "hello"
s2 栈帧:  [ptr: 0x7f3a | len: 5 | cap: 5]  ────> 堆: "hello"

堆上的数据只有一个，两个栈帧都指向它。
s1 被"搬空"了，不能再读 —— 编译器从类型层面保证只释放一次。
```

### 3.2 三条所有权规则

1. Rust 中**每一个值**都有一个**所有者**（owner）。
2. 值在**同一时刻只能有一个所有者**。
3. 当所有者离开作用域，值将被**自动释放**（调用 `Drop`）。

第二条的直接推论就是"移动"语义。第三条就是 RAII，Rust 里没有 `free()`，也没有裸 `new/delete`。

### 3.3 Copy 与 Clone

不是所有类型都会移动。**栈上固定大小、且不持有堆资源的类型**，编译器会在赋值时自动复制，这就是 `Copy` trait：

```rust
let x = 5;
let y = x;           // i32 是 Copy，直接复制
println!("{}", x);   // ✅ 5，没问题
```

常见的 `Copy` 类型：所有整数、浮点数、`bool`、`char`、固定大小数组、`&T`（不可变引用也是 Copy）。

需要**深拷贝**时用 `clone()`：

```rust
let s1 = String::from("hello");
let s2 = s1.clone();      // 堆上重新分配一份
println!("{}", s1);       // ✅ hello
println!("{}", s2);       // ✅ hello
```

> `clone()` 不是免费的（堆分配 + memcpy），但在所有权模型里，**显式的 clone 好过隐式的共享**——后者才是一切并发 bug 的源头。

### 3.4 函数与所有权

```rust
fn main() {
    let s = String::from("hello");
    takes_ownership(s);          // s 被移动进函数
    println!("{}", s);           // ❌ 编译错误：s 已经被移走
}

fn takes_ownership(s: String) {
    println!("{}", s);
}                               // 函数结束时 s 被自动 drop
```

想让函数**借用**而不是拿走？看下一章。

### 3.5 Drop：自动释放

```rust
struct MyResource {
    name: String,
}

impl Drop for MyResource {
    fn drop(&mut self) {
        println!("释放资源: {}", self.name);
    }
}

fn main() {
    let a = MyResource { name: String::from("A") };
    let b = MyResource { name: String::from("B") };
    println!("作用域结束前");
    // 作用域结束，按声明的逆序自动 drop：B 然后 A
}
```

```
作用域结束前
释放资源: B
释放资源: A
```

没有 `delete`，没有 `close()`，没有 `__del__`。这就是 RAII 在 Rust 里的样子。

---

## 四、借用与引用：让函数"只看不拿"

### 4.1 引用（Reference）

```rust
fn calculate_length(s: &String) -> usize {
    s.len()
}                               // 借用结束，s 依然归调用方所有

fn main() {
    let s = String::from("hello");
    let len = calculate_length(&s);   // 注意 &s
    println!("{}", s);                 // ✅ 依然可用
}
```

`&String` 读起来啰嗦，实践中直接用 `&str`（字符串切片）：

```rust
fn calculate_length(s: &str) -> usize {
    s.len()
}

// 两种都能传
let owned = String::from("hello");
calculate_length(&owned);      // &String 自动解引用成 &str
calculate_length("hello");     // 字面量本来就是 &str
```

### 4.2 可变引用

```rust
fn append_world(s: &mut String) {
    s.push_str(" world");
}

fn main() {
    let mut s = String::from("hello");
    append_world(&mut s);
    println!("{}", s);         // hello world
}
```

### 4.3 借用规则（本文最重要的一段）

Rust 的借用检查器基于两条核心规则：

> **规则一**：在任意时刻，对同一份数据，要么存在**任意多个不可变引用**（`&T`），要么存在**恰好一个可变引用**（`&mut T`）。二者不可共存。

> **规则二**：引用**永远不能比它指向的数据活得更久**（生命周期约束）。

规则一的直接后果：

```rust
let mut s = String::from("hello");

let r1 = &s;
let r2 = &s;
println!("{} {}", r1, r2);      // ✅ 两个不可变引用，OK

let r3 = &mut s;
println!("{} {}", r1, r3);      // ❌ 编译错误！不可变引用还在用，可变引用又来了
```

```
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
```

规则一不是编译器发难，而是**并发正确性的基石**。想象你在多线程里持有 `&mut T` 的同时，别人还拿着 `&T` 读它 —— 这就是数据竞争。Rust 在**编译期**就禁止了这种情况。

### 4.4 悬垂引用：编译器直接拦下

```rust
fn dangle() -> &String {
    let s = String::from("hello");
    &s          // ❌ 编译错误：s 在函数结束时被 drop，引用会悬垂
}
```

```
error[E0106]: missing lifetime specifier
error[E0515]: cannot return reference to local variable `s`
```

C++ 里这叫悬垂指针（dangling pointer），运行时是 UB，调试器里是随机崩溃。Rust 里是编译错误。**这就是 Rust 最有价值的地方之一**。

### 4.5 切片（Slice）

切片是对**连续内存的一段视图**，不拥有数据：

```rust
fn main() {
    let s = String::from("hello world");

    let word = &s[0..5];       // "hello"，&str 类型
    println!("{}", word);

    let bytes = s.as_bytes();
    println!("{}", bytes[0]);  // 104（'h' 的 ASCII）
}
```

数组也能切：

```rust
let arr = [1, 2, 3, 4, 5];
let slice = &arr[1..3];       // [2, 3]
```

切片是 Rust 里**零拷贝**处理文本和二进制数据的主力工具——解析大文件不需要拷贝任何数据。

---

## 五、生命周期（Lifetimes）

### 5.1 为什么需要它

生命周期标注**不改变**任何值的实际存活时间，它只是**告诉编译器引用之间的关系**。编译器的目的是：确保引用不会活得比数据长。

最常见的形式是：

```rust
fn longest<'a>(x: &'a str, y: &'a str) -> &'a str {
    if x.len() > y.len() { x } else { y }
}
```

读作："`x`、`y`、返回值三者的存活时间，都不会超过 `'a` 这个最短的引用周期。"

### 5.2 编译器怎么推断

```rust
fn main() {
    let a = String::from("long long string");
    {
        let b = String::from("short");
        println!("{}", longest(&a, &b));   // ✅ b 在 println 之前就还活着
    }
    println!("{}", a);
}
```

编译器推断出 `'a` 是 `b` 的生命周期（更短的那个），返回值也不会活得比 `b` 长。

### 5.3 结构体里持有引用

```rust
struct Excerpt<'a> {
    part: &'a str,
}

fn main() {
    let novel = String::from("Call me Ishmael. Some years ago...");
    let first_sentence = novel.split('.').next().unwrap();
    let excerpt = Excerpt { part: first_sentence };
    println!("{}", excerpt.part);
}
```

`Excerpt<'a>` 意味着：**任何持有 `Excerpt` 的值，都不能比 `'a` 对应的数据活得久**。这让 `Excerpt` 无法比 `novel` 活得久——编译器自动检查。

### 5.4 生命周期省略规则（90% 的情况不用写）

Rust 有三条"生命周期省略"规则，大部分函数你**不需要写任何标注**：

1. 每个引用参数都会获得一个独立的生命周期参数。
2. 如果只有一个输入生命周期参数，它被赋给所有输出生命周期参数。
3. 如果有多个输入生命周期参数，但其中一个是 `&self` 或 `&mut self`（因为方法必须有明确的 self 生命周期），则 self 的生命周期被赋给所有输出生命周期参数。

```rust
// 规则 2 生效：只有一个输入引用
fn first(s: &str) -> &str { s }

// 规则 3 生效：有 self
struct Parser { data: String }
impl Parser {
    fn text(&self) -> &str { &self.data }
}
```

### 5.5 遇到编译器要生命周期怎么办

先别急着加 `'a`。按这个顺序试：

1. 加 `'static`（表示"活到程序结束"）—— 大多数时候能过，但**不要为了过编译而滥加**。
2. 重新设计函数签名，让返回值不依赖输入引用（比如改成接收 `&mut` 并原地修改，或者返回 `String` 而不是 `&str`）。
3. 最后才考虑引入显式生命周期参数。

> **实战技巧**：编译器报 `missing lifetime specifier` 时，99% 的情况正确答案不是"加个 `'a`"，而是"改设计"。

---

## 六、枚举、match 与可空值

### 6.1 Rust 的枚举是"带数据的"（Tagged Union）

和 Go/Java 的枚举不同，Rust 的 enum 每个变体**可以携带不同类型的数据**：

```rust
enum Shape {
    Circle(f64),                       // 半径
    Rectangle { width: f64, height: f64 },
    Point,
}

fn area(shape: &Shape) -> f64 {
    match shape {
        Shape::Circle(r) => std::f64::consts::PI * r * r,
        Shape::Rectangle { width, height } => width * height,
        Shape::Point => 0.0,
    }
}
```

这个能力对应 Go 里的 `interface{}` + 类型断言，但它是**类型安全**的：编译器强制你处理所有变体。

### 6.2 match：穷尽性检查

```rust
enum TrafficLight {
    Red,
    Yellow,
    Green,
}

fn action(light: TrafficLight) -> &'static str {
    match light {
        TrafficLight::Red => "停",
        TrafficLight::Yellow => "慢行",
        TrafficLight::Green => "行",
    }
}
```

如果以后给 `TrafficLight` 加一个新变体，所有没处理它的 `match` **全部编译报错**。这叫**穷尽性检查**（exhaustiveness checking），是 Rust 消灭一类 bug 的核心机制。

匹配还有几个强大语法：

```rust
let some_num = 7;

match some_num {
    1 => println!("one"),
    2 | 3 | 4 | 5 => println!("small"),
    7..=10 => println!("range"),
    n if n % 2 == 0 => println!("even but not caught above"),
    _ => println!("something else"),          // 通配符
}
```

### 6.3 Option：没有 null

Rust **完全没有 null**。可能为空的类型是 `Option<T>`：

```rust
enum Option<T> {
    None,
    Some(T),
}
```

这带来一个巨大好处：编译器会**强制**你处理 `None` 的情况。

```rust
let v: Vec<i32> = vec![1, 2, 3];
let first = v.first();
match first {
    Some(x) => println!("第一个是 {}", x),
    None => println!("空的"),
}
```

`Option` 上有一整套好用方法：

```rust
let config: Option<String> = None;

let value = config.as_deref().unwrap_or("默认配置");      // Option<&str>
let value2 = config.clone().unwrap_or_else(|| "生成".into());
let value3 = config.unwrap_or_default();                   // 需要 T: Default
```

常用组合拳：

```rust
// and_then：Some 里继续变换
let user_name = Some("bob").and_then(|s| Some(s.to_uppercase()));

// map：变换 Some 里的值
let len = Some("hello").map(|s| s.len());

// filter：筛掉不想要的
let big = Some(100).filter(|n| *n > 50);

// take：取走值，留下 None
let mut opt = Some(5);
let taken = opt.take();

// as_ref：把 &Option<T> 变成 Option<&T>，便于链式调用
```

### 6.4 unwrap 家族：什么时候能unwrap

```rust
v[0]                        // 直接 panic
v.first().unwrap()          // None 时 panic
v.first().expect("必须有元素")  // None 时 panic，但带自定义信息
v.first().unwrap_or_default()   // None 时用默认值
v.first().unwrap_or_else(|| compute_default())  // None 时惰性计算
```

**规则**：`unwrap()` 用在"逻辑上绝不可能为 None"的地方（写死的测试数据、刚检查过的 `is_some()` 之后）。生产路径上优先用 `match` 或 `?`。

---

## 七、错误处理：没有异常，只有 Result

Rust 没有 `try/catch`，所有可能失败的操作都返回 `Result<T, E>`：

```rust
enum Result<T, E> {
    Ok(T),
    Err(E),
}
```

### 7.1 基础用法

```rust
use std::fs::File;
use std::io::Read;

fn read_config(path: &str) -> Result<String, std::io::Error> {
    let mut file = File::open(path)?;
    let mut content = String::new();
    file.read_to_string(&mut content)?;
    Ok(content)
}
```

`?` 运算符是 Rust 错误处理的灵魂。它的行为是：

- 成功时：把 `Ok` 里的值解包出来，继续往下走。
- 失败时：立刻从当前函数返回，把 `Err` 包成当前函数的错误类型 `E` 传出去。

一行 `?` 相当于 Go 里的：

```go
content, err := os.ReadFile(path)
if err != nil {
    return "", err
}
```

### 7.2 用自定义错误类型

```rust
use std::fmt;

#[derive(Debug)]
enum ConfigError {
    MissingFile(String),
    InvalidFormat(String),
    Io(std::io::Error),
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter) -> fmt::Result {
        match self {
            ConfigError::MissingFile(p) => write!(f, "找不到配置文件: {}", p),
            ConfigError::InvalidFormat(s) => write!(f, "格式错误: {}", s),
            ConfigError::Io(e) => write!(f, "IO 错误: {}", e),
        }
    }
}

impl std::error::Error for ConfigError {
    fn source(&self) -> Option<&(dyn std::error::Error + 'static)> {
        match self {
            ConfigError::Io(e) => Some(e),
            _ => None,
        }
    }
}
```

### 7.3 类型擦除：anyhow（应用层）

写库/服务时，你往往不想给每个函数定义具体错误类型。用 `anyhow`：

```toml
[dependencies]
anyhow = "1"
```

```rust
use anyhow::{Context, Result, bail, ensure};

fn main() -> Result<()> {
    let content = std::fs::read_to_string("config.toml")
        .context("读取 config.toml 失败")?;

    let port: u16 = content.trim().parse()
        .context("端口号必须是数字")?;

    ensure!(port > 0, "端口号必须大于 0");
    if port == 80 {
        bail!("不能占用 80 端口");
    }

    println!("端口: {}", port);
    Ok(())
}
```

- `context()`：给错误加上下文，错误链上会显示"读取 config.toml 失败: No such file or directory"，排查问题非常有用。
- `bail!`：直接返回一个错误。
- `ensure!`：条件不满足就返回错误。

### 7.4 库层：thiserror（定义错误类型）

```toml
[dependencies]
thiserror = "1"
```

```rust
use thiserror::Error;

#[derive(Error, Debug)]
enum ParseError {
    #[error("缺少必填字段: {0}")]
    MissingField(String),

    #[error("第 {line} 行格式错误: {msg}")]
    BadFormat { line: usize, msg: String },

    #[error(transparent)]
    Io(#[from] std::io::Error),
}
```

`thiserror` 用宏帮你生成 `Display` 和 `Error` 实现。`#[from]` 让 `?` 能自动做类型转换。

**组合拳**：库用 `thiserror` 定义精确的错误类型，应用层用 `anyhow` 做上下文包装和聚合。这是目前社区最主流的做法。

### 7.5 什么时候该 panic

| 场景                        | 用什么            |
| --------------------------- | ----------------- |
| 业务逻辑上真的不可能发生     | `panic!` / `unreachable!` |
| 需要调用方处理的失败         | `Result<T, E>`    |
| 初始化失败，程序没法继续跑   | `panic!` / `expect` |
| 可恢复的失败                 | `Result` + `?`    |

`main` 也可以返回 `Result`：

```rust
fn main() -> Result<(), Box<dyn std::error::Error>> {
    // ...
    Ok(())
}
```

Rust 会在返回 `Err` 时自动打印错误并以退出码 1 结束。

---

## 八、结构体、方法与 Trait

### 8.1 结构体与 impl

```rust
#[derive(Debug, Clone, PartialEq)]
struct Server {
    host: String,
    port: u16,
    max_connections: u32,
}

impl Server {
    // 关联函数（无 self，类似静态方法）
    fn new(host: &str, port: u16) -> Self {
        Self {
            host: host.to_string(),
            port,
            max_connections: 100,
        }
    }

    // 方法（第一个参数是 self）
    fn url(&self) -> String {
        format!("http://{}:{}", self.host, self.port)
    }

    // 可变方法
    fn bump_max(&mut self, delta: u32) {
        self.max_connections += delta;
    }

    // 消耗 self：调用后原对象被移动走
    fn into_url(self) -> String {
        self.url()
    }
}

fn main() {
    let mut s = Server::new("127.0.0.1", 8080);
    s.bump_max(50);
    println!("{} max={}", s.url(), s.max_connections);
}
```

`&self` / `&mut self` / `self` 三种接收者，对应 Go 里的指针接收者、指针接收者、值接收者。但 Rust 里 `self` 的三种形式是**显式写在签名里**的，一眼就能看出来。

### 8.2 Trait：定义行为

Trait 类似 Go 的 interface，但默认是**静态派发**（编译期静态分发，零开销）：

```rust
trait Greet {
    // 必须实现的方法
    fn name(&self) -> String;

    // 默认实现的方法
    fn greet(&self) -> String {
        format!("你好，我是 {}", self.name())
    }

    // 关联常量
    const LANG: &'static str = "zh-CN";
}

struct Chinese;
struct English;

impl Greet for Chinese {
    fn name(&self) -> String { "中国人".to_string() }
}

impl Greet for English {
    fn name(&self) -> String { "English person".to_string() }

    // 覆盖默认实现
    fn greet(&self) -> String {
        format!("Hello, I am {}", self.name())
    }
}
```

### 8.3 Trait 边界（Trait Bound）：泛型约束

```rust
fn print_greet<T: Greet>(item: &T) {
    println!("{}", item.greet());
}
```

常用写法：

```rust
use std::fmt::Debug;

fn show<T>(item: T) where T: Greet + Debug {
    println!("{:?} -> {}", item, item.greet());
}
```

### 8.4 Trait 对象：运行时多态

当类型在编译期不确定时，用 `dyn Trait`：

```rust
fn draw(item: &dyn Greet) {
    println!("{}", item.greet());
}

let things: Vec<Box<dyn Greet>> = vec![Box::new(Chinese), Box::new(English)];
```

**泛型 vs Trait 对象**（这是 Rust 新手最常问的问题）：

| 特性         | 泛型 `fn f<T: Trait>()` | Trait 对象 `fn f(&dyn Trait)` |
| ------------ | ------------------------ | ---------------------------- |
| 分发方式     | 静态派发（编译期单态化） | 动态派发（虚表，运行时）     |
| 性能         | 更快，可内联             | 有一次虚调用开销             |
| 编译耗时     | 慢（每个类型实例化一份） | 快                           |
| 二进制体积   | 大                       | 小                           |
| 类型数量     | 编译期必须确定           | 运行时可动态添加             |

**默认建议**：能用泛型就用泛型（零成本抽象）；确实需要运行时多态（比如插件系统）才用 `dyn`。

### 8.5 常用 Trait 速查

| Trait            | 作用                                      |
| ---------------- | ----------------------------------------- |
| `Debug`          | `{:?}` 调试输出                            |
| `Display`        | `{}` 用户友好输出                          |
| `Clone`          | 深拷贝                                    |
| `Copy`           | 按位复制（隐式，移动而非拷贝）            |
| `Default`        | `Default::default()` 默认值                |
| `PartialEq`/`Eq` | `==` 相等比较                              |
| `PartialOrd`/`Ord` | `<` `>` 排序                             |
| `Iterator`       | 迭代器协议（`next`, `map`, `filter`...）  |
| `From`/`Into`    | 类型转换                                  |
| `Drop`           | 离开作用域时的清理逻辑                    |
| `Send`/`Sync`    | 能否跨线程传递 / 跨线程共享               |
| `Error`          | 错误类型协议                              |

### 8.6 孤儿规则与新类型模式

Rust 不允许你给**既不是你定义的类型、又不是你定义的 Trait** 实现方法（孤儿规则）。解决办法是**新类型模式**：

```rust
#[derive(Debug, Clone)]
struct Meters(f64);

impl Meters {
    fn to_feet(&self) -> f64 {
        self.0 * 3.28084
    }
}

let d = Meters(100.0);
println!("{:?}", d.to_feet());
```

这个模式还有额外好处：**用类型区分语义**。`Meters` 和 `Feet` 是两个不同类型，不能互相赋值，避免了"把米当成英尺传进去"这类 bug。

### 8.7 Deref：让自定义类型像内建类型

```rust
use std::ops::Deref;

struct MyBox<T>(T);

impl<T> Deref for MyBox<T> {
    type Target = T;
    fn deref(&self) -> &T {
        &self.0
    }
}

let b = MyBox(String::from("hello"));
println!("{}", b.len());   // ✅ 自动解引用，等价于 (*b).len()
```

`Deref` 是 Rust 里**最容易被滥用的 Trait**——编译器会自动 deref，导致代码里悄悄塞满了隐式转换。日常用 `Box`、`Vec`、`String`、`Arc` 就够了，别随便给业务类型实现 `Deref`。

---

## 九、泛型与类型推导

### 9.1 泛型函数

```rust
fn largest<T: PartialOrd>(list: &[T]) -> &T {
    let mut largest = &list[0];
    for item in list {
        if item > largest {
            largest = item;
        }
    }
    largest
}

fn main() {
    let nums = vec![34, 51, 2, 13];
    let result = largest(&nums);
    println!("{}", result);
}
```

### 9.2 泛型结构体与方法

```rust
#[derive(Debug)]
struct Point<T, U> {
    x: T,
    y: U,
}

impl<T: Copy, U: Copy> Point<T, U> {
    fn get_x(&self) -> T { self.x }
}

// 只为特定类型组合实现的方法
impl Point<i32, i32> {
    fn distance(&self, other: &Point<i32, i32>) -> f64 {
        let dx = (self.x - other.x) as f64;
        let dy = (self.y - other.y) as f64;
        (dx * dx + dy * dy).sqrt()
    }
}
```

### 9.3 单态化（Monomorphization）：零成本抽象的真相

```rust
fn print_it<T>(x: T) { println!("{}", x); }
```

编译器会为 `String`、`i32`、`&str` **各生成一份代码**。所以泛型在 Rust 里**真的没有运行时开销**——代价是编译时间和二进制体积。

如果泛型数量爆炸，可以用 `dyn Trait` 换体积。

### 9.4 类型推导

Rust 的类型推导是双向的，能从使用场景反推类型：

```rust
let v = vec![1, 2, 3];         // 编译器不知道是 Vec<i32> 还是 Vec<i64>？
v.push(4);                      // 现在它知道了：Vec<i32>
```

这在容器类型不明确时经常要**显式标注**：

```rust
let v: Vec<i32> = vec![];
```

---

## 十、迭代器与闭包：Rust 的"呼吸感"

写惯 Go 的人会觉得 Rust 的集合操作啰嗦，其实恰恰相反——**Rust 的迭代器链式写法非常优雅**，而且性能不比手写循环差。

### 10.1 闭包

```rust
let add_one = |x: i32| x + 1;
println!("{}", add_one(5));   // 6

// 捕获环境变量
let base = 100;
let add_base = |x| x + base;   // 闭包捕获了 base
```

### 10.2 常用迭代器适配器

```rust
let v = vec![1, 2, 3, 4, 5, 6];

let evens: Vec<i32> = v.iter().filter(|x| *x % 2 == 0).collect();
let doubled: Vec<i32> = v.iter().map(|x| x * 2).collect();
let sum: i32 = v.iter().sum();
let max = v.iter().max();
let pos = v.iter().position(|x| *x == 4);
let chunks: Vec<Vec<i32>> = v.chunks(2).map(|c| c.to_vec()).collect();
```

### 10.3 惰性求值：map 是懒的

```rust
let v = vec![1, 2, 3, 4];

// map 不执行，只有 collect 才真正跑
let result: Vec<i32> = v.iter().map(|x| {
    println!("处理 {}", x);
    x * 2
}).collect();
```

### 10.4 消费型 vs 借用型迭代器

```rust
let v = vec![String::from("a"), String::from("b")];

// 消费型：拿走所有权
let len: usize = v.into_iter().map(|s| s.len()).sum();

// 借用型：只读
let len: usize = v.iter().map(|s| s.len()).sum();

// 可变借用型
let mut v = vec![1, 2, 3];
v.iter_mut().for_each(|x| *x *= 2);
```

**选择原则**：能用 `iter()` 就别用 `into_iter()`，因为后者会拿走所有权，后面就不能再用这个集合了。

### 10.5 常用迭代器速查

| 方法                   | 作用                        |
| ---------------------- | --------------------------- |
| `map`                  | 变换每个元素                |
| `filter`               | 按条件筛选                  |
| `filter_map`           | 筛选 + 变换（返回 Option）  |
| `fold` / `reduce`      | 归约                        |
| `collect`              | 收集成 Vec / HashMap 等     |
| `enumerate`            | 带下标遍历                  |
| `zip`                  | 两个序列配对                |
| `chain`                | 串联两个迭代器              |
| `take` / `skip`        | 取前 n 个 / 跳过 n 个       |
| `any` / `all`          | 任一满足 / 全部满足          |
| `find` / `position`    | 查找元素 / 查找位置          |
| `sort` / `sort_by`     | 排序                        |
| `dedup`                | 去重                        |
| `rev`                  | 反向                        |
| `sum` / `product`      | 求和 / 求积                  |

### 10.6 闭包捕获模式

| 捕获方式 | 关键字 | 说明                                     |
| -------- | ------ | ---------------------------------------- |
| 不可变借用 | `&`   | 默认，只读访问外部变量                   |
| 可变借用 | `&mut` | 可修改外部变量                           |
| 拿走所有权 | `move` | 把外部变量搬进闭包，之后外部不能再用     |

```rust
let name = String::from("bob");
let print = move || println!("Hello {}", name);
// name 已被移动进闭包
```

---

## 十一、并发：线程、Send、Sync 与 Arc<Mutex>

### 11.1 spawn

```rust
use std::thread;
use std::time::Duration;

fn main() {
    let handle = thread::spawn(|| {
        for i in 1..10 {
            println!("子线程: {}", i);
            thread::sleep(Duration::from_millis(100));
        }
    });

    handle.join().unwrap();   // 等待子线程结束
    println!("主线程结束");
}
```

`join()` 返回 `Result`，如果子线程 panic 了，`unwrap()` 会把那个 panic 重新传播到主线程。

### 11.2 move 闭包传参

```rust
let data = vec![1, 2, 3];

let handle = thread::spawn(move || {
    println!("{:?}", data);   // data 被移动进线程
});

handle.join().unwrap();
```

### 11.3 Send 与 Sync：编译期并发安全

这是 Rust 最硬核的部分，也是它敢于叫板 C++ 的地方。

| Trait | 含义                                     |
| ----- | ---------------------------------------- |
| `Send` | 类型的值可以**被移动到另一个线程**        |
| `Sync` | 类型的**引用**可以安全地跨线程共享        |

规则：

- 大部分类型**自动**是 `Send + Sync`（`i32`、`String`、`Vec<T>` 等）。
- `Rc<T>` **不是** `Send`（引用计数非原子，跨线程会数据竞争）。
- `RefCell<T>` **不是** `Sync`（运行时借用检查非线程安全）。
- `Mutex<T>` 是 `Send + Sync`（前提是 `T: Send`）。
- `Arc<T>` 是 `Send + Sync`（前提是 `T: Send + Sync`）。

```rust
use std::thread;
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};

let counter = Arc::new(AtomicUsize::new(0));
let mut handles = vec![];

for _ in 0..10 {
    let c = Arc::clone(&counter);
    handles.push(thread::spawn(move || {
        for _ in 0..1000 {
            c.fetch_add(1, Ordering::Relaxed);   // 原子操作
        }
    }));
}

for h in handles { h.join().unwrap(); }
println!("结果: {}", counter.load(Ordering::SeqCst));   // 10000
```

### 11.4 Arc\<Mutex\<T\>>：共享可变状态

```rust
use std::sync::{Arc, Mutex};

let data = Arc::new(Mutex::new(vec![1, 2, 3]));
let mut handles = vec![];

for i in 0..3 {
    let d = Arc::clone(&data);
    handles.push(thread::spawn(move || {
        let mut guard = d.lock().unwrap();   // 加锁
        guard.push(i);
    }));
}

for h in handles { h.join().unwrap(); }
println!("{:?}", data.lock().unwrap());   // [1, 2, 3, 0, 1, 2]
```

对比 Go 的 `sync.Mutex` + `sync.WaitGroup`，Rust 的 `Mutex` **不能手动 unlock**，靠 RAII 自动释放 —— 避免了 Go 里"defer 忘了写"或"panic 导致锁没释放"的问题。

### 11.5 消息传递：channel

```rust
use std::sync::mpsc;

let (tx, rx) = mpsc::channel();
let tx2 = tx.clone();

thread::spawn(move || {
    for i in 1..5 {
        tx.send(i * i).unwrap();
    }
});

thread::spawn(move || {
    tx2.send(999).unwrap();
});

for msg in rx {
    println!("收到: {}", msg);
}
```

Rust 的 `mpsc` 是**多生产者、单消费者**。要多个消费者就用 `Arc<Mutex<Receiver>>`，或者上 crossbeam 的多消费者 channel。

### 11.6 并发模型选型

| 场景               | 推荐                            |
| ------------------ | ------------------------------- |
| CPU 密集计算       | `rayon`（数据并行）             |
| IO 密集 / 高并发   | `tokio`（异步单线程多任务）     |
| 需要阻塞式库       | `tokio` 的 `spawn_blocking`     |
| 少量独立任务       | 标准库 `thread` + channel       |

---

## 十二、异步编程：Future / Poll / Async

这是 Rust 近年最大的变化。Rust 的异步**没有**内置运行时，需要自己选（99% 选 Tokio）。

### 12.1 async fn 与 .await

```rust
async fn fetch_user(id: u64) -> Result<String, String> {
    // 模拟网络请求
    Ok(format!("user-{}", id))
}

async fn main_flow() {
    let user = fetch_user(1).await.unwrap();
    println!("{}", user);
}
```

`async fn` 定义的是一个函数，调用它返回一个 `Future`（**不立即执行**）。`.await` 才是"驱动这个 Future 直到完成"。这个区别很关键：

```rust
let f = fetch_user(1);   // 什么都没发生，只创建了 Future
let r = f.await;         // 现在才真正开始跑
```

### 12.2 手写一个 Future

理解 async 的最好方式是手写一个：

```rust
use std::future::Future;
use std::pin::Pin;
use std::task::{Context, Poll};

struct Delay {
    duration: std::time::Duration,
}

impl Future for Delay {
    type Output = ();
    fn poll(self: Pin<&mut Self>, cx: &mut Context<'_>) -> Poll<()> {
        // 真实实现应该记录 deadline，并在到期时返回 Ready
        cx.waker().wake_by_ref();
        Poll::Pending
    }
}
```

`Future` 的核心契约只有一句：

> `poll` 被调用时，要么返回 `Poll::Ready(值)`（完成），要么返回 `Poll::Pending` 并**注册一个 waker**（"我还没完，有进展了再叫我"）。

**没有线程、没有回调注册表**，全靠这个 waker 机制驱动，所以 Rust 的 async 可以跨 `await` 保持状态，且不依赖任何 OS 特性。

### 12.3 Tokio：事实标准运行时

```toml
[dependencies]
tokio = { version = "1", features = ["full"] }
```

```rust
#[tokio::main]
async fn main() {
    // 并发地跑多个任务
    let handles: Vec<_> = (1..=5)
        .map(|i| tokio::spawn(async move {
            tokio::time::sleep(std::time::Duration::from_millis(100 * i)).await;
            println!("任务 {} 完成", i);
            i * 10
        }))
        .collect();

    let results: Vec<i32> = futures::future::join_all(handles).await
        .into_iter()
        .map(|r| r.unwrap())
        .collect();

    println!("结果: {:?}", results);
}
```

### 12.4 select! 与超时

```rust
use tokio::time::{timeout, Duration};

async fn fetch_with_timeout() -> Result<String, String> {
    let fut = async {
        tokio::time::sleep(Duration::from_secs(5)).await;
        Ok("done".to_string())
    };

    match timeout(Duration::from_secs(1), fut).await {
        Ok(v) => v,
        Err(_) => Err("超时了".to_string()),
    }
}
```

多路选择：

```rust
tokio::select! {
    res = fetch_from_a() => { /* ... */ }
    res = fetch_from_b() => { /* ... */ }
    _ = tokio::time::sleep(Duration::from_secs(3)) => { /* 超时兜底 */ }
}
```

### 12.5 spawn_blocking：别把 CPU 活丢给异步运行时

Tokio 的工作线程数默认等于 CPU 核数。在它上面跑**阻塞**代码会卡住整个运行时。

```rust
let result = tokio::task::spawn_blocking(|| {
    // 这里是同步的、耗时的操作，比如读大文件、计算、调用阻塞式 C 库
    heavy_computation()
}).await?;
```

**铁律**：异步任务里只放"快速返回"的操作；任何可能阻塞超过几十微秒的活，扔进 `spawn_blocking`。

### 12.6 异步 trait

Rust 目前**没有**原生的 `async fn` in trait，需要用宏或 `async-trait` crate：

```rust
#[async_trait::async_trait]
trait HttpClient {
    async fn get(&self, url: &str) -> Result<String, Error>;
}

struct RealClient;

#[async_trait::async_trait]
impl HttpClient for RealClient {
    async fn get(&self, url: &str) -> Result<String, Error> {
        // reqwest 发送真实请求
        Ok(String::new())
    }
}
```

---

## 十三、宏与常用标准库

### 13.1 声明宏 macro_rules!

```rust
macro_rules! print_struct {
    ($name:ident, $($field:ident : $ty:ty),+) => {
        struct $name {
            $($field: $ty),+
        }
    };
}

print_struct!(Config, host: String, port: u16);
```

### 13.2 过程宏（Procedural Macro）

过程宏是编译期运行的 Rust 程序，能力更强（能解析任意语法）。常用生态：

- `serde` + `serde_derive`：JSON/YAML/TOML 序列化
- `clap`：命令行参数解析（对比 Go 的 `cobra`）
- `tokio-macros`：把 `#[tokio::main]` 展开成运行时初始化代码
- `async-trait`：给 trait 加 async 支持
- `thiserror` / `anyhow`：错误处理
- `tracing`：结构化日志（比 log 更好，替代 println! 做生产日志）

### 13.3 常用标准库速查

```rust
use std::collections::{HashMap, HashSet, BTreeMap, VecDeque};
use std::time::{Duration, Instant};
use std::fs;
use std::path::Path;
use std::io::{BufRead, BufReader};

// 计时
let start = Instant::now();
// ... 干点活 ...
println!("耗时: {:?}", start.elapsed());

// 读文件
let content = fs::read_to_string("/etc/hosts")?;

// 遍历目录
for entry in fs::read_dir(".")? {
    let entry = entry?;
    println!("{:?}", entry.path());
}

// HashMap
let mut m: HashMap<String, i32> = HashMap::new();
m.insert("a".to_string(), 1);
*m.entry("b".to_string()).or_insert(0) += 1;

// 字符串处理
let s = "Hello, World";
let parts: Vec<&str> = s.split(", ").collect();
let upper = s.to_uppercase();
let replaced = s.replace("World", "Rust");
```

---

## 十四、实战：写一个真正能用的命令行工具

前面所有概念串起来，我们写一个 `wordcount` 工具：统计文本文件里的词频，输出 top N。

### 14.1 项目结构

```bash
cargo new wordcount
cd wordcount
```

```
wordcount/
├── Cargo.toml
└── src/
    ├── main.rs      ← 二进制入口
    └── lib.rs       ← 库代码（可被测试、可被复用）
```

**为什么分 lib 和 bin？** Rust 项目里 `src/lib.rs` 是库，`src/main.rs` 是可执行文件。分开写的好处是：库代码可以写单元测试，也可以被别的项目依赖。

### 14.2 Cargo.toml

```toml
[package]
name = "wordcount"
version = "0.1.0"
edition = "2021"

[dependencies]
clap = { version = "4", features = ["derive"] }
anyhow = "1"
thiserror = "1"

[dev-dependencies]
tempfile = "3"

[profile.release]
opt-level = 3
lto = true
strip = true
```

### 14.3 src/lib.rs：核心逻辑

```rust
use std::collections::HashMap;
use thiserror::Error;

#[derive(Error, Debug)]
pub enum WordCountError {
    #[error("读取文件失败: {0}")]
    Io(#[from] std::io::Error),

    #[error("top 必须大于 0")]
    InvalidTop(usize),
}

/// 统计词频。返回 (词, 次数) 的列表，按次数降序。
pub fn count_words(text: &str) -> HashMap<String, usize> {
    let mut counts: HashMap<String, usize> = HashMap::new();

    for raw in text.split_whitespace() {
        // 去掉首尾标点，统一转小写
        let cleaned: String = raw
            .chars()
            .filter(|c| c.is_alphanumeric() || *c == '\'')
            .collect::<String>()
            .to_lowercase();

        if !cleaned.is_empty() {
            *counts.entry(cleaned).or_insert(0) += 1;
        }
    }

    counts
}

/// 取词频最高的 top N 个
pub fn top_n(counts: &HashMap<String, usize>, top: usize) -> Vec<(String, usize)> {
    if top == 0 {
        return Vec::new();
    }

    let mut items: Vec<(String, usize)> = counts
        .iter()
        .map(|(k, v)| (k.clone(), *v))
        .collect();

    // 次数降序；次数相同时按字典序，保证输出稳定
    items.sort_by(|a, b| b.1.cmp(&a.1).then_with(|| a.0.cmp(&b.0)));

    items.truncate(top);
    items
}

/// 读取文件内容
pub fn read_file(path: &std::path::Path) -> Result<String, WordCountError> {
    Ok(std::fs::read_to_string(path)?)
}
```

注意这里的**所有权设计**：

- `count_words(text: &str)` —— 只借用输入，不拿走，调用方的 String 还能继续用。
- `top_n(counts: &HashMap<...>, ...)` —— 借用 map，**返回克隆出来的** `Vec<(String, usize)>`。这样调用方拿到的结果不受原 map 后续修改影响。

如果这里写成 `fn top_n(counts: HashMap<String, usize>)`，就会强行拿走所有权，调用方后面没法再用这个 map —— 这就是所有权系统在你写代码时**帮你做的设计决策**。

### 14.4 src/main.rs：命令行入口

```rust
use anyhow::{Context, Result};
use clap::Parser;
use std::path::PathBuf;
use wordcount::{count_words, read_file, top_n};

#[derive(Parser, Debug)]
#[command(name = "wordcount", version, about = "统计文本文件的词频")]
struct Cli {
    /// 要统计的文件路径
    #[arg(value_name = "FILE")]
    path: PathBuf,

    /// 显示前 N 名
    #[arg(short, long, default_value_t = 10)]
    top: usize,

    /// 忽略大小写
    #[arg(short, long, default_value_t = true)]
    ignore_case: bool,
}

fn main() -> Result<()> {
    let args = Cli::parse();

    let content = read_file(&args.path)
        .with_context(|| format!("读取 {} 失败", args.path.display()))?;

    let content = if args.ignore_case {
        content.to_lowercase()
    } else {
        content
    };

    let counts = count_words(&content);
    let top = top_n(&counts, args.top);

    let width = top.iter().map(|(w, _)| w.len()).max().unwrap_or(0);

    for (word, count) in &top {
        println!("{:<width$}  {}", word, count, width = width);
    }

    Ok(())
}
```

### 14.5 写测试

```rust
// src/lib.rs 底部，或者 tests/wordcount.rs
#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn test_count_words_basic() {
        let text = "the quick brown fox the lazy dog the end";
        let counts = count_words(text);

        assert_eq!(counts.get("the"), Some(&3));
        assert_eq!(counts.get("quick"), Some(&1));
        assert_eq!(counts.len(), 6);
    }

    #[test]
    fn test_count_words_ignores_punctuation() {
        let counts = count_words("Hello, world! hello.");
        assert_eq!(counts.get("hello"), Some(&2));
        assert_eq!(counts.get("world"), Some(&1));
    }

    #[test]
    fn test_top_n_ordering() {
        let counts = count_words("a b b c c c");
        let top = top_n(&counts, 2);
        assert_eq!(top[0], ("c".to_string(), 3));
        assert_eq!(top[1], ("b".to_string(), 2));
    }

    #[test]
    fn test_top_n_zero() {
        let counts = count_words("hello");
        assert!(top_n(&counts, 0).is_empty());
    }
}
```

```bash
cargo test
# running 4 tests
# test test_count_words_basic ... ok
# test test_count_words_ignores_punctuation ... ok
# test test_n_ordering ... ok
# test test_top_n_zero ... ok
# test result: ok. 4 passed; 0 failed
```

### 14.6 运行

```bash
cargo build --release
./target/release/wordcount README.md --top 10
```

```
following  42
the        38
and        31
rust       27
...
```

### 14.7 加上结构化日志

生产环境的工具应该用 `tracing` 而不是 `println!`：

```toml
[dependencies]
tracing = "0.1"
tracing-subscriber = { version = "0.3", features = ["env-filter"] }
```

```rust
fn main() -> Result<()> {
    tracing_subscriber::fmt()
        .with_env_filter(tracing_subscriber::EnvFilter::from_default_env())
        .init();

    tracing::info!("开始统计文件: {}", args.path.display());
    // ...
    Ok(())
}
```

```bash
RUST_LOG=info ./wordcount README.md
```

---

## 十五、Go/Java 开发者上手对照表

| 你想做的事             | Rust 写法                                        |
| ---------------------- | ------------------------------------------------ |
| 声明变量               | `let mut x = 5;`                                 |
| 常量                   | `const MAX: u32 = 100;`                          |
| 结构体                 | `struct S { a: i32 }`                            |
| 接口                   | `trait T { fn f(&self); }`                       |
| 实现接口               | `impl T for S {}`                                |
| 错误返回               | `-> Result<T, E>` + `?`                          |
| 空指针 / nil           | `Option<T>`                                      |
| 指针                   | `&T` / `&mut T` / `Box<T>` / `Rc<T>` / `Arc<T>`   |
| 继承                   | 没有，用 Trait + 组合                             |
| 类型断言               | `as`（保守）/ `TryFrom`（推荐）                  |
| goroutine              | `thread::spawn` 或 `tokio::spawn`                |
| channel                | `mpsc::channel`                                  |
| defer / 析构           | `Drop` trait                                     |
| go.mod                 | `Cargo.toml`                                     |
| 泛型约束               | `T: Trait`                                       |
| 反射                   | `dyn Trait` / 过程宏                             |
| 单元测试               | `#[test]` + `cargo test`                          |

---

## 十六、三个月学习路线

我见过太多人学 Rust 停在"第 3 天，borrow checker 报错太难"。给你一条实际走得通的路：

### 第 1-2 周：语法与工具链

- 装好 rustup / rust-analyzer（VS Code 插件）/ clippy / rustfmt
- 过一遍 The Rust Book 的 1-13 章
- 写出：Hello World、猜数字游戏、命令行参数解析
- **重点**：所有权、借用、`Option`、`match`

### 第 3-4 周：写出"像 Rust"的代码

- 熟练使用 `Result` + `?`
- 学会设计数据结构：枚举 + 匹配，而不是 `if/else` 链
- 读一遍 `clippy` 的常见警告
- 写出：一个 JSON 处理工具（用 serde）、一个日志分析器
- **重点**：不要用 `unwrap()` 逃避错误处理，用 `anyhow`/`thiserror` 正经处理

### 第 2 个月：抽象与并发

- Trait、泛型、生命周期
- `Rc` vs `Arc`，`RefCell` vs `Mutex`
- 线程 + channel
- 写出：一个多线程下载器、一个简易的 HTTP 服务（用 axum）
- **重点**：生命周期标注只在必要时写；并发数据结构选型

### 第 3 个月：异步与工程化

- Future / Poll 机制、Tokio
- `async-trait`、`select!`、`spawn_blocking`
- Clippy 零警告、`cargo bench`
- 写出：一个 async 的 API 客户端、一个完整的 CLI 工具并发布到 crates.io
- **重点**：写自己的异步工具；读 Tokio 官方教程

### 三个"必须提前知道"的事

1. **不要一上来就写异步**。先把同步写舒服，async 只是换了个驱动模型。
2. **不要为了过编译乱加 `'static` 和 `clone()`**。编译器报错时先想"我的设计是不是有问题"。
3. **不要跟编译器较劲**。Rust 的类型系统几乎总能帮你找到真正的设计缺陷，编译器是队友不是敌人。

---

## 十七、常见坑速查

| 现象                          | 原因与对策                                                   |
| ----------------------------- | ------------------------------------------------------------ |
| `cannot borrow as mutable because it is also borrowed as immutable` | 有个不可变引用还活着。想改数据，先让引用结束（用作用域包起来） |
| `does not live long enough`    | 引用比数据活得久。要么改数据的所有权结构，要么加生命周期标注 |
| `use of moved value`           | 值被移动走了。要么克隆、要么传引用、要么用 `mem::take`/`mem::replace` |
| `type annotations needed`      | 编译器推不出类型。显式标注：`let v: Vec<i32> = vec![];`      |
| `temporary value dropped while borrowed` | 在语句里创建临时值又借用了它。把它绑到变量上             |
| `!Send` / `!Sync` 编译错误     | 把 `Rc` 换成 `Arc`，把 `RefCell` 换成 `Mutex`                  |
| `tokio` 运行时卡死             | 异步任务里跑了阻塞代码。改用 `spawn_blocking`                |

`mem::take` 是个很好用的工具，能把"移动走"变成"留下默认值"：

```rust
let mut s = String::from("hello");
let taken = std::mem::take(&mut s);   // taken = "hello"，s = ""
```

---

## 结语

Rust 值得学吗？

如果你的日常是写业务 CRUD，Go 和 Java 完全够用，别为了"追新"硬上 Rust。但如果你写过 C/C++、写过高性能中间件、写过嵌入式、或者被内存 bug 和线上 GC 停顿坑过 —— Rust 那套"编译期消灭错误类别"的设计，是真的能省钱省事故的。

它的学习曲线是真的陡。前三周你会怀疑人生，第四周开始会顺手，第八周你会开始用 Rust 的思维去看其他语言的问题。

**从今天开始，写第一个 `fn main()` 吧。**

```bash
cargo new my_first_rust
cd my_first_rust
cargo run
```

---

## 参考资料

- The Rust Programming Language（Rust Book，官方免费）：https://doc.rust-lang.org/book/
- Rust by Example：https://doc.rust-lang.org/rust-by-example/
- Rustlings（交互式练习）：https://github.com/rust-lang/rustlings
- Tokio 官方教程：https://tokio.rs/tokio/tutorial
- The Rust API Guidelines：https://rust-lang.github.io/api-guidelines/
- Rust Reference：https://doc.rust-lang.org/reference/
