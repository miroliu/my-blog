---
title: "从 Rust 到机器码：一次 cargo build 到底发生了什么"
description: "你的 .rs 文件是怎么变成 CPU 能执行的机器码的？本文沿着 Rust 的编译链路逐层拆解：前端如何把文本变成 AST、借用检查器在哪个环节插进来、MIR 是什么、LLVM IR 长什么样、优化 pass 都干了些什么、链接器如何把目标文件拼成可执行文件。最后亲手用命令把每一个中间产物都导出来看一遍，并对比 Go、Java、Python 的完全不同的编译链路。"
slug: "rust-to-machine-code-cargo-build-explained"
date: 2026-12-14T14:00:00+08:00
math: false
license: "CC BY-NC-SA 4.0"
hidden: false
comments: true
draft: false
categories: ["技术分享"]
tags:
  - Rust
  - 编译器
  - cargo
  - LLVM
  - LLVM IR
  - MIR
  - x86-64
  - 汇编
  - 链接器
  - 机器码
  - 性能优化
  - 计算机原理
  - 编译原理
  - Godbolt
---

## 前言

你有没有过这种时刻：

写完一段 Rust，按下 `cargo run`，屏幕刷出结果。你盯着那几行输出，会有一瞬间的恍惚——**刚才那几行文字，是怎么变成 CPU 能吃的东西的？**

中间这一段黑箱，对大多数程序员来说是永恒的雾。我自己学 x86-64 的时候，最缺的正是这块拼图：知道指令长什么样，但不知道**编译器凭什么产出这些指令**。于是学得很散——知道 `mov` 是搬运数据，却说不清编译器在什么情况下会把它优化掉。

这篇文章要做的就是把黑箱打开。我们会亲手把 `.rs` 文件一路拆到 `.ll`（LLVM 中间表示）、拆到 `.s`（汇编）、拆到 `.o`（目标文件），每一个中间产物都导出到硬盘上，用文本编辑器打开看。

用到的命令总共不到十条。看完之后，你对编译器的理解会从"一个黑箱魔法"变成"一条看得见的流水线"。

---

## 一、先破除一个误解：语言不是凭空来的

### 1.1 翻译器模型

大部分人学语言的时候，脑子里有个隐含假设：**语言 = 一套语法规则**。学完语法就能写，写完就能跑，中间是黑箱。

这个假设是错的。更准确的模型是：

> **语言 = 一个翻译器 + 一套运行时约定**

C 是「源文件 → 翻译器 → 机器码」的一次性翻译。
Python 是「源文件 → 字节码 → 解释器」的两段式。
Java 是「源文件 → 字节码 → JIT → 机器码」的翻译加即时编译。

**"黑箱感"来自于把编译器当成了语言的一部分，而它其实是独立的一层。**

### 1.2 三段式流水线

几乎所有编译器都是这个骨架，只是细节和层数不同：

```
        你的源码 (.rs)
              │
              ▼
    ┌─────────────────────┐
    │   前端 Frontend     │   文本 → 语法树 → 语义检查
    │   (编译器本体)       │   类型检查、借用检查都在这
    └─────────────────────┘
              │
              ▼
        中间表示 IR
              │
              ▼
    ┌─────────────────────┐
    │   后端 Backend      │   优化 → 指令选择 → 寄存器分配
    │   (通常是 LLVM)     │   产出目标平台的机器码
    └─────────────────────┘
              │
              ▼
        目标文件 (.o)
              │
              ▼
    ┌─────────────────────┐
    │   链接器 Linker     │   拼接多个 .o + libc
    └─────────────────────┘
              │
              ▼
        可执行文件 (.exe)
```

**为什么要拆成"前端"和"后端"两半？** 因为这样一份前端可以配多个后端。Clang 是 C/C++/ObjC 的前端，Rust 也是同一套思路——理论上 Rust 前端也能接 GCC 后端（当年真做过，rustc-gcc），后来 LLVM 赢了。

这层拆分带来的直接好处，你在日常开发中能感受到：`rustup target add aarch64-linux-gnu` 之后，同一份代码就能编出 ARM 版本，**前端完全不用动**。

### 1.3 自举：先有鸡还是先有蛋

既然编译器是个程序，那它自己也得被编译。追根究底会问出一个循环问题：

> 编译 Rust 的编译器用 Rust 写，编译 Rust 的编译器用 Rust 写……

历史上每门语言都在破这个循环，办法无非三种：

**办法一：用汇编手写**（最原始）。C 当年最早就是在 PDP-7 上用 B 语言实现的，B 又是用汇编实现的。

**办法二：用已有语言写**。Rust 2006 年起步时，编译器是用 **C++** 写的。Go 2007 年刚发布时，编译器（`gc`）是用 **C** 写的。

**办法三：自举 + 交叉验证**。用编译器自己编译自己，然后验证产物一致。

Rust 现在走的是办法三，而且做得极其严格：

```
stage0  →  stage1  →  stage2  →  stage3
```

- `stage0` 是引导用的启动编译器。早期是一个用 C++ 写的极简程序，后来社区用 C2Rust 把它翻译成 Rust，**引导环节基本自举**了
- `stage1` 用 stage0 编译出来的编译器
- `stage2` 用 stage1 编译出来的编译器
- `stage3` 用 stage2 编译出来的编译器

**关键校验点：`stage2` 和 `stage3` 的产物必须逐字节相同。**

这叫 bootstrapping test，CI 每次提交都要跑。理由很硬：如果编译器有 bug，那么"用有 bug 的编译器编译出的编译器"和"用正常编译器编译出的编译器"就会不一致——**这个测试等于在验证编译器本身没有改变语义的 bug**。

这是编译器历史上一个很漂亮的技巧，值得记住。

### 1.4 各语言的家谱

把"编译器用什么写"和"后端用什么"两个维度分开看，全景是这样的：

| 语言 | 编译器用什么写 | 代码生成后端 | 产物形态 |
|---|---|---|---|
| **C** | B → C | 自研 | 机器码 |
| **C++** | C → C++ | 自研 / LLVM | 机器码 |
| **Rust** | C++ → Rust | LLVM（C++） | 机器码 |
| **Go** | C → Go | **自研，不用 LLVM** | 机器码 |
| **Java** | Java | JVM（HotSpot，C++） | 字节码 + JIT |
| **C#** | C# | CLR（C++） | IL 字节码 + JIT |
| **Swift** | Swift | LLVM | 机器码 |
| **Kotlin** | Kotlin | JVM | 字节码 |
| **Python** | C | 无（解释执行） | 字节码 |
| **JavaScript** | C++（V8） | 自研 JIT | 字节码 + JIT |
| **Zig** | Zig | **自研，不用 LLVM** | 机器码 |
| **V** | V | **自研，不用 LLVM** | 机器码 |
| **Haskell** | Haskell | 自研（GHC） | 机器码 |

三个规律：

1. **自举是常态**，不是例外。绝大多数语言的编译器用自己写。
2. **LLVM 统治了后端**。Apple、Google、Meta 全靠它。连追求独立的 Swift 和 Zig 最后也接了它——二十年的优化积累太值钱。V 是少数从头到尾不用 LLVM 且还活着的语言。
3. **Python / Lua / PHP 这类脚本语言没有代码生成阶段**，只做语法检查就交给解释器。

**没有哪门语言真的摆脱了 C/C++**——只是 C 站在了不同的位置上。Java 站在虚拟机那一层，Python 站在解释器那一层，Rust 站在编译器那一层。

---

## 二、前端：把文本变成语法树

### 2.1 第一步：词法分析（Lexing）

编译器读到的第一个东西是一长串字符。它需要把字符流切成有意义的最小单位——**token**。

```
let x = 42 + 3.14;
```

被切成：

```
KEYWORD(let)  IDENT(x)  OP(=)  INT(42)  OP(+)  FLOAT(3.14)  SEMI(;)
```

这一步就像在读中文的词。`letx` 是一个 identifier 还是 `let` 加 `x`？靠的就是词法分析器切分。

Rust 的词法分析有个细节值得知道：它区分**字节流（bytes）和字符流（chars）**。因为 Rust 字符串是 UTF-8，一个汉字占 3 字节。所以 `源文件.rs` 里的中文注释，在字节层面看是这样的：

```rust
// "源" = E6 BA 90 -> 3 bytes
// Rust 的 lexer 先按字节切，再对合法 UTF-8 序列解码成 char
```

这就是为什么 Rust 里"字符数"和"字节数"经常不一样（`len()` 返回字节数，`chars().count()` 才是字符数）。

### 2.2 第二步：语法分析（Parsing）

有了 token 流，语法分析器按语言的文法规则把它们组织成**抽象语法树（AST）**。

上面的代码会变成这样一棵树（简化）：

```
VarDecl
├── name: "x"
├── type: i32 (inferred)
└── init: Binary
    ├── op: +
    ├── left:  Int(42)
    └── right: Float(3.14)
```

**AST 是「语法」的结构化形式**。注意它只记录结构，不记录任何具体值——`42` 是个节点，不是数字本身。

Rust 的文法是 **LALRPOP(1)**，这属于 LR 解析器家族。LR 解析器的特点是：**能检测到所有语法歧义**，而且解析速度极快（线性时间）。这就是为什么 Rust 没有"悬垂 else"（dangling else）这类经典歧义——LALR 解析器在设计上就强制消歧义。

C++ 用的是 yacc/bison（同样是 LALR），JavaScript、Python、Go 用的是 LL(*) 家族（自顶向下，能处理更多上下文相关的规则，但理论上可能更慢）。

**AST 长什么样？** 用 `rustc` 直接导出：

```bash
# 导出 AST（需要 nightly）
rustc +nightly -Zunpretty=expanded hello.rs
```

这个命令把**宏展开后的**源码打印出来——所有 `println!`、`vec!` 之类的宏都已经被展开成普通代码了。这一步能让你直观看到宏在编译期干了什么。

### 2.3 第三步：语义分析与类型检查

AST 建好之后，编译器开始问"这个程序说得通吗"：

- `42 + 3.14` —— i32 加 f64？Rust 不做隐式转换，报错
- `let x; x + 1;` —— x 没初始化就用
- 调用了不存在的函数
- 类型不匹配

这些都在**类型检查**阶段被揪出来。

Rust 这里和别的语言有个显著差别：**Rust 的类型推断做得非常激进**。`let x = 42;` 你不用写类型，编译器从后续用法反推。整条链路是：

```
AST → 类型检查 → HIR（高层中间表示）→ 类型推断 → ...
```

HIR 是 Rust 的"高层中间表示"，它保留了源码的结构（函数、语句、块），但已经完成了名称解析和类型检查。

### 2.4 Rust 独有：借用检查在这一步

**这是 Rust 最独特的地方**：借用检查器（borrow checker）跑在**类型检查之后、代码生成之前**。

它检查的就是你在《Rust 完全指南》里学的那两条规则：

1. 同一时刻，要么多个 `&T`，要么一个 `&mut T`
2. 引用不能比它指向的数据活得久

```rust
let mut s = String::from("hello");
let r1 = &s;              // 不可变借用开始
let r2 = &mut s;          // ❌ 借用检查器在这里报错
println!("{}", r1);
```

错误信息长这样：

```
error[E0502]: cannot borrow `s` as mutable because it is also borrowed as immutable
  |
3 | let r1 = &s;
  |        -- immutable borrow occurs here
4 | let r2 = &mut s;
  |        ^^^^^^^^^^ mutable borrow occurs here
5 | println!("{}", r1);
  |               -- borrow later used here
```

**注意这个错误的措辞：它精确指出了借用的三个位置**（发生处、冲突处、使用处）。这是 LLVM 时代的编译器诊断设计（源自 Clang）——不只告诉你"错了"，而是告诉你**在哪、为什么、怎么改**。

这个检查跑在编译期，意味着**那些 bug 永远不会进到生产环境**。对比 C++：同样的代码在运行时是未定义行为，可能当场崩，也可能三个月后随机炸，还可能是最恶劣的"悄悄算出了错的结果"。

### 2.5 顺带看一眼：条件编译和常量传播

编译器做的第一件事永远是**能提前算的先算掉**：

```rust
fn main() {
    if true {
        println!("这行永远会打印");
    }
}
```

`if true` 里的代码在优化阶段会被直接删掉——不是"运行时跳过"，是**编译后这段机器码根本不存在**。

这个能力叫**常量传播（constant propagation）**，是所有优化里最基础的一个。

---

## 三、中间表示 IR：编译器之间的通用语言

### 3.1 为什么要有 IR

如果编译器是一步到底的（源码直接吐机器码），会有两个麻烦：

- 想支持新平台，等于重写整个编译器
- 想做优化，只能在 AST 层面做，而 AST 丢失了太多底层信息

引入 IR 之后：

```
源码 ──前端──> IR ──后端──> 机器码
```

IR 是一种**比源码更接近硬件、比机器码更通用的中间表示**。前端产出 IR，后端消费 IR。LLVM IR 是这个领域的事实标准，GCC 有 GIMPLE，Java 有字节码，Rust 有自己的 MIR。

### 3.2 LLVM IR 长什么样

这是本文最值得看的部分。用 LLVM IR 作为前端（`llc`）或者直接让 rustc 导出：

```bash
rustc --emit=llvm-ir -O hello.rs
```

生成 `hello.ll`。打开它，你会看到：

```llvm
; ModuleID = 'hello'
source_filename = "hello"
target datalayout = "e-m:e-p270:32:32-p271:32:32-p272:64:64-i64:64-f80:128-n8:16:32:64-S128"
target triple = "x86_64-pc-windows-msvc"

@.str = private unnamed_addr constant [13 x i8] c"hello, world\0A\00", align 1

define i32 @main() {
entry:
  %fmt = private unnamed_addr constant [14 x i8] c"hello, world\0A\00", align 1
  %call = call i32 (ptr, ...) @printf(ptr noundef nonnull align 1 %fmt)
  ret i32 0
}
```

几个关键点：

**① IR 是文本格式。** 这非常重要——意味着你**可以直接阅读和修改**编译器的内部表示。这是 LLVM 相对其他后端的巨大优势。

**② 有类型标注。** `i32` 是 32 位整数，`ptr` 是指针，`i8` 是单字节。所有类型都显式写在 IR 里。

**③ 目标平台写在最前面。** `target triple = "x86_64-pc-windows-msvc"` 决定了后端生成什么汇编。同一份前端代码，切这个字符串就能换平台。

**④ SSA 形式（静态单赋值）**。每个变量**只被赋值一次**，后续使用都是引用：

```llvm
entry:
  %sum = add i32 %a, %b
  %sum2 = add i32 %sum, %c
  ret i32 %sum2
```

而不是：

```
sum = a + b
sum = sum + c     ; ← 同一变量被赋值两次
```

SSA 形式让数据流分析变得极其简单——**每个值的定义点唯一，使用点的可达性一眼可见**。这是 LLVM 优化 pass 能做得这么强的根本原因。

**⑤ 有优化标记。** `nsw` = no signed wrap（溢出即 UB），`noundef` = 这个参数一定不是 undef。这些标记给后端优化提供了额外依据。

### 3.3 MIR：Rust 自己的 IR

Rust 在 LLVM IR 之前还有一层 **MIR**（Mid-level Intermediate Representation）。这一层是 Rust **独有的**，LLVM 那边没有。

为什么要多这一层？因为 Rust 的借用检查需要在**比 LLVM IR 更早的阶段**运行。LLVM IR 已经丢失了很多源码结构信息，在那上面做借用检查会很困难。

MIR 的特点：

- **控制流图（CFG）显式化** —— 基本块和跳转关系一目了然
- **操作在基本块内线性排列** —— 非常适合数据流分析
- **只包含三种核心语句** —— 赋值（Assign）、终止（Terminate）、返回（Return）

导出 MIR：

```bash
cargo rustc -- --emit=mir
```

生成的文件在 `target/debug/deps/` 下，文件名类似 `hello-<hash>.mir`。用编辑器打开，是这样的结构：

```rust
fn main() -> () {
    let mut _0: usize;
    let _1: &str;
    let _2: &fmt::Arguments;
    let _3: i32;

    bb0: {
        debug "hello.rs" => 3;
        _1 = const "hello, world\n";
        _2 = std::fmt::Arguments::new_v1(_1);
        _3 = std::io::_print(_2);
        _0 = const 0_i32;
        return;
    }
}
```

`bb0` 是基本块（basic block）的名字。真实的代码会有 `bb0`、`bb1`、`bb2`……以及它们之间的跳转。

**借用检查器就工作在 MIR 这一层。** 这就是为什么 Rust 的借用错误信息能给出那么精确的行列位置——因为 MIR 还保留着源码的对应关系，而 LLVM IR 已经彻底丢失了。

### 3.4 MIR 到 LLVM IR

MIR 会经过一系列转换（borrowck → mir_promoted → MIR optimizations → LLVM IR）：

```
MIR
 │
 ├─► borrowck        ← 借用检查在这里跑
 ├─► mir_promoted    ← 内部值提升
 ├─► mir_opt         ← MIR 级优化
 │
 └─► LLVM IR         ← 单态化在这里发生
```

**"单态化"（monomorphization）**是 Rust 转 LLVM IR 时最显著的一步。泛型在 Rust 里不是运行时多态，而是**编译期为每个具体类型生成一份专门的代码**：

```rust
fn print<T>(x: T) { /* ... */ }

print(42_i32);    // 生成一份针对 i32 的代码
print("hello");   // 生成另一份针对 &str 的代码
```

这是"零成本抽象"的实现方式——代价是编译时间和二进制体积变大。`cargo build --release` 时 LLVM 会对这些重复代码做去重和内联优化，但编译时间确实被拖慢了。

---

## 四、后端：IR 到机器码

### 4.1 优化 Pass 管线

IR 交给后端后，要经过一长串优化 pass。这些 pass 大致分几类：

**标量优化（Scalar IR）**

| Pass | 干什么 | 例子 |
|---|---|---|
| `mem2reg` / SROA | 把栈上的局部变量提升成寄存器 | `let mut x = 0;` 里的 x 不再占栈 |
| 常量折叠 | 编译期算掉常量表达式 | `2 * 3` → `6` |
| 死代码消除 | 删掉没人用的计算 | 上面的 `if true` |
| GVN | 消除重复计算 | 两次 `x + 1` 算一次 |
| 内联 | 把小函数体塞进调用点 | `println!` 展开 |
| 循环展开 | 复制循环体减少跳转 | `for i in 0..4` 展开成 4 份 |
| 向量化 | 用 SIMD 一次算多个 | 数组求和用 AVX2 |
| LICM | 把循环不变量提到循环外 | `x * 2` 在循环外算一次 |

**目标相关优化（Machine IR）**

指令选择、寄存器分配、指令调度、机器码膨胀……这些才知道具体的 CPU 特性。

**中间表示本身也在变**：SROA 之后从「有内存操作」变成「纯寄存器操作」，内联之后函数调用变成跳转，跳转之后又可能被进一步优化。LLVM 的 pass 管线有几百个 pass，前后依赖关系复杂。

**有个直观感受 LLVM 优化强度的方法**：在 Godbolt（compiler-explorer.com）里选 `Rust`，写一段有优化空间（比如 `sum += a[i] * b[i]`），然后对比 `Opt 0` 和 `Opt 3` 的汇编。差距会大到让你重新认识"编译器在替你干活"这件事。

### 4.2 指令选择与寄存器分配

优化完的 IR 还要变成真正的机器指令，这里有两大步：

**指令选择**：把 IR 操作映射到具体指令。

```
IR:  %sum = add i32 %a, %b
                ↓
x86:  lea eax, [rdi + rsi]
```

注意这里选的是 `lea`（load effective address）而不是 `add` + `mov` 两条指令——**指令选择会合并多条 IR 操作成一条更优的机器指令**。

**寄存器分配**：把无限个虚拟寄存器（`%a`、`%b`、`%sum`）映射到有限的物理寄存器（`rdi`、`rsi`、`rax`）。x86-64 只有 16 个通用寄存器，这个映射是 NP 完全问题，实际用的是图着色算法的启发式版本。

当寄存器不够用时，就**溢出到栈**（spill）：

```asm
mov  [rbp-8], rbx    ; 寄存器不够，先存栈上
```

### 4.3 x86-64 汇编长什么样

导出汇编：

```bash
rustc --emit=asm -O hello.rs
```

得到 `hello.s`：

```asm
	.text
	.file	"hello.rs"
	.globl	main
	.p2align	4, 0x90
main:
.Lfunc_begin1:
	pushq	%rbp
	.cfi_startproc
	movq	%rsp, %rbp
	.cfi_def_cfa_offset 16
	.cfi_offset %rbp, -16
	movl	$.LC0, %edi
	call	printf
	movl	$0, %eax
	popq	%rbp
	.cfi_def_cfa 7
	.ret
	.cfi_endproc
.Lfunc_end1:
	.section	.rdata,"dr",@progbits
.LC0:
	.string	"hello, world\n"
```

几处值得注意：

- **`.globl main`** —— 导出符号，让链接器能找到它
- **`pushq %rbp` / `movq %rsp, %rbp`** —— 栈帧序言（prologue），保存调用者的栈指针
- **`.cfi_*` 指令** —— CFI（Call Frame Information），给异常展开器看的调试信息，让 backtrace 能正确回溯
- **`.LC0` 和 `.section .rdata`** —— 字符串常量放在只读数据段
- **`movl $.LC0, %edi`** —— System V ABI 约定：第一个整型参数放 `edi`，然后 `call printf`

**这段汇编里没有一处是"分配内存"**——所有工作都在寄存器里完成。这就是 Rust 没有 GC 也没有运行时开销的具体体现。

### 4.4 换个写法看差异

同一段逻辑，Debug 和 Release 的汇编天差地别：

```rust
#[no_mangle]
pub fn add(a: i32, b: i32) -> i32 { a + b }
```

**Debug（`-C opt-level=0`）：**

```asm
add:
	pushq	%rbp
	movq	%rsp, %rbp
	movl	%edi, -4(%rbp)
	movl	%esi, -8(%rbp)
	movl	-4(%rbp), %eax
	addl	-8(%rbp), %eax
	popq	%rbp
	retq
```

**Release（`-O`）：**

```asm
add:
	leal	(%rdi,%rsi), %eax
	retq
```

从 9 条指令压缩到 2 条。中间发生了什么：

1. `mem2reg` 把 `a`、`b` 从栈上提升到寄存器
2. 死代码消除删掉所有中间赋值
3. 指令选择把 `add` + `mov` 合并成 `lea`
4. 因为有 `#[no_mangle]` 且函数极小，栈帧序言也省掉了

**这就是为什么 `cargo build --release` 的程序能快好几倍。** 你写的代码几乎没变，变的是编译器替你做的这些事。

---

## 五、链接：把零件拼成程序

### 5.1 目标文件里有什么

编译器产出的是 `.o`（Windows 是 `.obj`）目标文件。它包含：

```
目标文件结构
├── 文件头 (ELF header)
├── 节表 (Section Table)
│   ├── .text      ← 机器码
│   ├── .rodata    ← 只读数据（字符串常量等）
│   ├── .data      ← 已初始化全局变量
│   ├── .bss       ← 未初始化全局变量（只占位不占文件）
│   └── .debug_*   ← 调试信息
├── 符号表 (Symbol Table)  ← 函数和全局变量的名字与地址
└── 重定位表 (Relocations)  ← 需要链接器填的地址
```

**符号表是关键**。你的代码调用了 `printf`，但 `printf` 的地址在编译时还不知道——它在 libc 里。这个"未知的地址"被记在重定位表里，等链接器来填。

### 5.2 链接器在干什么

链接器做的事：

1. 收集所有 `.o` 和库
2. 合并同类节（所有 `.text` 拼一起，所有 `.data` 拼一起）
3. **分配内存地址**：给每个符号确定最终地址
4. **填重定位**：把调用 `printf` 的地方改成它的真实地址
5. 处理静态库和动态库的符号引用

看一个符号表：

```bash
nm hello.o
```

```
0000000000000000 T main
                 U printf
```

`T` 是全局代码符号，`U` 是未定义（需要链接器解决）。

链接完成后：

```bash
nm hello.exe | grep printf
```

```
0000000000001500 T printf
```

地址填上了。

### 5.3 静态链接与动态链接

Rust 默认怎么链接？

**Linux（gnu target）**：链接 `glibc`。`std` 大部分是静态编进去的，但 libc 是动态的。

```bash
ldd target/release/hello
# linux-vdso.so.1
# libgcc_s.so.1
# libc.so.6
# /lib64/ld-linux-x86-64.so.2
```

**Linux（musl target）**：完全静态链接，产物可以扔进任何同架构 Linux 机器直接跑。

```bash
rustup target add x86_64-unknown-linux-musl
cargo build --release --target x86_64-unknown-linux-musl
file target/x86_64-unknown-linux-musl/release/hello
# ELF 64-bit LSB executable, x86-64, version 1 (SYSV), statically linked
```

**Windows（msvc target）**：链接 MSVC 的运行库（`msvcrt`/`ucrt`）。

想要**完全无依赖**的单文件，可以指定：

```toml
# .cargo/config.toml
[target.x86_64-unknown-linux-musl]
rustflags = ["-C", "target-feature=+crt-static"]
```

**这时候你的 Rust 程序和 libc 的关系**：Rust 通过 `libc` crate 调系统函数，链接期把 glibc 的代码静态塞进你的二进制。运行时你的程序**不再需要**系统上装 glibc。

### 5.4 libc 那一层

这是"都依赖 C"这个说法在 Rust 上唯一真正成立的地方。

Rust 标准库要调系统功能（打开文件、分配内存、创建线程），走的都是 libc 的接口——因为**操作系统内核本身就是 C 写的**，系统调用 ABI 是 C 定的。

但 Rust 有办法绕开：

```rust
#![no_std]
#![no_main]
```

`no_std` 模式下，Rust 不用标准库，不碰 libc，所有系统调用自己用内联汇编发：

```rust
unsafe {
    core::arch::asm!(
        "syscall",
        inlateout("rax") 60 => ret,      // 60 = write 系统调用号
        in("rdi") 1,                      // fd = stdout
        in("rsi") msg.as_ptr(),
        in("rdx") msg.len(),
        out("rcx") _, out("r11") _,
    );
}
```

Linux 内核里的 Rust 代码（`rust/` 目录）就是这么干的。

---

## 六、完整走一遍：亲手观察

现在把前面的东西全部串起来，动手做一遍。

### 6.1 准备

```bash
mkdir hello-llvm && cd hello-llvm
cargo init --name hello-llvm
```

写个 `src/main.rs`：

```rust
fn main() {
    let nums: Vec<i32> = (1..=100).collect();
    let sum: i32 = nums.iter().sum();
    println!("sum = {}", sum);
}
```

这个例子里藏了三样东西：泛型 `collect`（会单态化）、迭代器（会内联）、循环累加（会向量化）。

### 6.2 导出 MIR

```bash
cargo rustc -- --emit=mir
```

```bash
# 找到生成的 .mir 文件
ls target/debug/deps/*.mir
```

打开看，能看到基本块和终结符（terminator）的跳转结构。

### 6.3 导出 LLVM IR

```bash
cargo rustc --release -- --emit=llvm-ir
```

```bash
ls target/release/deps/*.ll
```

**注意用 `--release`。** Debug 模式下 IR 会非常难看——大量栈上内存操作（因为 `mem2reg` 这类优化在 debug 下不跑）。Release 模式的 IR 才接近真实的优化后状态。

打开 `.ll`，找 `define` 开头的函数。你会看到内联后巨大的函数体，和优化前的样子判若两人。

### 6.4 导出汇编

```bash
cargo rustc --release -- --emit=asm
ls target/release/deps/*.s
```

### 6.5 反汇编看最终产物

最直接的一步——看编译器的最终成品：

```bash
# Linux
objdump -d target/release/hello-llvm | less

# 或者用 LLVM 官方工具（信息更详细）
rustup component add llvm-tools-preview
$(rustc --print sysroot)/lib/rustlib/x86_64-unknown-linux-gnu/bin/llvm-objdump -d target/release/hello-llvm
```

**Windows（PowerShell）**：

```powershell
dumpbin /disasm target\release\hello-llvm.exe
```

或者用 `cargo-asm`（它能把每个 Rust 函数单独 dump 出来，对照源码特别方便）：

```bash
cargo install cargo-asm
cargo asm
```

### 6.6 看体积构成

想知道二进制里什么占地方：

```bash
cargo install cargo-bloat
cargo bloat --release -n 20
```

会列出体积最大的 20 个符号和函数。这个工具能帮你发现"某个泛型被单态化出了巨大的代码"这类问题。

### 6.7 Debug vs Release 对比实验

这个实验最能说明"编译器在替你干活"。

```bash
# Debug
cargo build
objdump -d target/debug/hello-llvm | wc -l

# Release
cargo build --release
objdump -d target/release/hello-llvm | wc -l
```

通常 Release 的代码量会少一个数量级。

再进一步，手动关掉优化看差别：

```bash
# 关闭 LLVM 优化
RUSTFLAGS="-C opt-level=0" cargo build --release --target-dir target-noopt
```

然后对比三个版本的体积和启动时间。

### 6.8 和 C 对比一下

同样逻辑的 C 版本：

```c
#include <stdio.h>

int add(int a, int b) { return a + b; }

int main() {
    int sum = 0;
    for (int i = 1; i <= 100; i++) sum = add(sum, i);
    printf("sum = %d\n", sum);
    return 0;
}
```

```bash
gcc -O2 add.c -o add_c
objdump -d add_c | less
```

把 Rust 和 C 的汇编并排放在一起看，你会发现：**Rust 的产物和 C 的产物结构上高度相似**。差别主要在：

- Rust 的 `println!` 因为有 `format_args!` 宏机制，会生成更复杂的格式化代码
- Rust 有 panic 处理（unwind / abort）相关的额外代码
- Rust 的 panic 路径会调用 `core::panicking` 里的函数

**但核心逻辑的机器码，两者几乎一样快。** 这印证了那句话：Rust 在性能上和 C 是同一梯队。

---

## 七、Rust 特有的三个额外环节

对比其他语言，Rust 的编译链路上多了三件事。

### 7.1 泛型单态化

前面提过。泛型在编译期展开成具体类型：

```rust
fn largest<T: PartialOrd>(list: &[T]) -> &T { ... }
```

`largest::<i32>` 和 `largest::<String>` 会生成两个独立的函数。

**影响**：
- 编译变慢
- 二进制变大
- 但运行时零开销（不像 Java 的类型擦除要装箱，不像 Go 的 interface 要装箱）

**可以关闭吗？** 可以，但会牺牲性能：

```rust
fn largest_dynamic<T: PartialOrd>(list: &[T]) -> &T {
    // 用 dyn Trait，运行时多态
}
```

或者在极少数场景用 `#[boxed]` 风格的 trait object 避免单态化。

### 7.2 溢出检查

Rust 定义了整数溢出行为，而且**两种模式下不一样**：

| 模式 | `i32::MAX + 1` 的行为 |
|---|---|
| Debug | **panic**（程序崩溃并给出明确信息） |
| Release | **回绕**（wrapping，变成 i32::MIN） |

```rust
let x = i32::MAX;
let y = x + 1;   // Debug: panic!("attempt to add with overflow")
                 // Release: y == i32::MIN，静默回绕
```

**C 和 C++ 里整数溢出是未定义行为（UB）**——编译器可以假设它不会发生，然后基于这个假设优化。C++20 之后标准里给了一部分有符号溢出的定义（`std::wraparound` 等），但默认还是 UB。

Rust 在 Release 下选择"回绕"而不是"UB"，是个很务实的设计：**确定的错误行为 > 未定义的错误行为**。

想要 Release 下也 panic，可以在 profile 里开：

```toml
[profile.release]
overflow-checks = true
```

### 7.3 panic 与栈展开

Rust 的 panic 默认是 **unwind**——像 C++ 异常一样沿栈往上展开，调用沿途的 `Drop` 清理资源。

也可以配置成 **abort**——直接终止，不展开：

```toml
[profile.release]
panic = "abort"
```

| 方式 | 行为 | 优点 | 缺点 |
|---|---|---|---|
| `unwind`（默认） | 栈展开，清理资源 | 能 catch，资源正确释放 | 二进制稍大，展开代码有开销 |
| `abort` | 立即终止 | 体积小，无展开开销 | 无法 catch，`Drop` 不执行 |

`abort` 模式下如果 panic 时有资源没释放（比如 `Mutex` 还锁着、`File` 还没关），**这些资源不会被清理**。这是 `abort` 唯一需要注意的地方。

---

## 八、对比其他语言的完整链路

### 8.1 Go：自带后端，不用 LLVM

Go 的编译链路：

```
.go 源码 ──go/parser──> AST ──go/types──> 类型检查
                                          │
                          ┌───────────────┘
                          ▼
                    SSA 形式
                          │
                          ▼
              自研后端 ──> 机器码（静态链接）
                          │
                          ▼
              Go 运行时（GC + 调度器）打包进二进制
```

**Go 的独特之处**：

- **完全不用 LLVM**。Go 从 2007 年就有自己的代码生成器，这是它编译快的根本原因（LLVM 的优化 pass 很重）
- **静态链接**。`CGO_ENABLED=0` 时产出的二进制不依赖任何系统库，扔到 Alpine 就能跑
- **没有 JIT**，也不需要中间表示落地磁盘

**代价**：Go 的后端优化质量不如 LLVM 激进。这也是为什么 Rust 和 C++ 倾向用 LLVM。

顺带一提，Go 的 GC 也被编译进去了——所以 Go 二进制天然带 GC，不像 Rust 那样"零运行时"。

### 8.2 Java：字节码 + JIT

```
.java ──javac──> .class 字节码 ──类加载──> JVM ──JIT──> 机器码
```

**关键点：javac 用 Java 写，但 JVM（HotSpot）是 C++ 写的。**

"Java 虚拟机"这个说法容易让人误以为 VM 是 Java 写的。实际分工是：

- **javac**：Java 写的（自举），把源码编译成字节码
- **HotSpot JVM**：C++ 写的，加载字节码、解释执行、热点代码 JIT 编译成本地代码
- **字节码**：栈式指令，接近汇编但抽象层级高

**JIT 是 Java 的核心**。它靠运行时 profiling 决定优化策略——比如某个虚方法调用在运行中总是同一个实现，就直接内联掉（这是解释型语言能做到"越跑越快"的关键）。

**GraalVM** 正在做一件很酷的事：**用 Java 重写 Java 编译器**，让 Java 摆脱对 C++ 的依赖，做成 native image（启动毫秒级）。

**看字节码**：

```bash
javap -c HelloWorld.class
```

### 8.3 Python：编译成字节码再解释

```
.py ──compile()──> .pyc 字节码 ──解释器逐条执行──> 效果
```

CPython 是用 C 写的，所以：

- `.pyc` 的格式是 C 定义的
- 解释器是 C 写的机器码在逐条解释你的字节码
- 你的 `for` 循环，最终是 **C 编译器编译出来的解释器代码在循环**

**这带来一个重要区别**：Python 里 `for i in range(10**8): pass` 会慢，因为解释器每条语句都要走一遍"取字节码 → 分派 → 执行"的流程。而 Rust 里同样的循环被编译成机器码的跳转，慢不了。

**PyPy** 是另一条路：用 Python 写（实际是 RPython 子语言），JIT 编译，性能接近 C。

**看字节码**：

```python
import dis
dis.dis(func)
```

### 8.4 JavaScript：JIT 的极致

V8 的策略：

```
.js ──解析──> 字节码 ──Ignition 解释器──> 热点代码 ──TurboFan JIT──> 机器码
```

V8 是 C++ 写的。它是 JIT 做得最激进的——不但优化热点函数，还会**去优化（deoptimize）**：如果运行中发现之前的假设错了（比如某个对象形状变了），就把优化代码扔掉，退回解释执行。

**JIT 的收益和代价**：启动慢（要先解释一段才敢优化），但长时间运行后可以超过静态编译语言（因为它知道运行时的实际数据分布）。这也是为什么 V8 编译出来的代码质量经常超过手写的 C。

### 8.5 一张总表

| 语言 | 编译成什么 | 谁执行 | 何时优化 | 启动速度 | 峰值性能 |
|---|---|---|---|---|---|
| C / C++ | 机器码 | CPU | 编译期 | 最快 | 高 |
| Rust | 机器码 | CPU | 编译期 | 最快 | 高 |
| Go | 机器码 | CPU | 编译期 | 最快 | 中高 |
| Swift | 机器码 | CPU | 编译期 | 最快 | 高 |
| Java | 字节码 | JVM | 运行时 JIT | 慢 | 很高（长时间） |
| C# | IL 字节码 | CLR | 运行时 JIT | 慢 | 很高（长时间） |
| JavaScript | 字节码 | V8 | 运行时 JIT | 慢 | 很高（长时间） |
| Python | 字节码 | 解释器 | 基本不优化 | 快 | 低 |

**这张表就是"编译型 vs 解释型 vs JIT"的完整版。** 记住它，你对所有语言的性能特征就有了一张底图。

---

## 九、常见误区与坑

### 误区 1："Debug 模式慢是因为语言慢"

**不对**。Debug 慢是因为关掉了大量优化（`opt-level=0`）、保留了调试信息和溢出检查、**不内联**。

一个在 Debug 下 100ms 的程序，Release 下可能只要 2ms。**性能测试永远要用 Release。**

### 误区 2："Release 模式代表'优化到底了'"

也不对。默认的 release profile 还有优化空间：

```toml
[profile.release]
opt-level = 3        # 默认
lto = "thin"         # 加上链接时优化，跨模块优化
codegen-units = 1    # 单编译单元，利于优化但编译慢
panic = "abort"      # 去掉展开代码
strip = true         # 去掉符号表
```

更激进的：

```bash
RUSTFLAGS="-C lto=fat -C codegen-units=1" cargo build --release
```

或者用 **PGO**（Profile-Guided Optimization）：先跑一遍带 profiling 的程序，收集实际执行路径，再据此编译。**对分支密集的代码能再快 10-20%。**

### 误区 3："cargo build 慢是 Rust 语言的问题"

三个可能的原因，按概率排序：

1. **第一次构建**要编译整个依赖树（标准库就有一千多个 crate）。用 `cargo build --release` 时尤其慢。
2. **泛型单态化爆炸**。大量泛型 + 复杂 trait 会让 LLVM 优化时间飙升。用 `cargo build --timings` 看时间花在哪。
3. **链接时间**。Linux 上默认用 GNU ld，很慢。换用 `lld` 或 `mold` 立竿见影：

```bash
# .cargo/config.toml
[target.x86_64-unknown-linux-gnu]
linker = "clang"
rustflags = ["-C", "link-arg=-fuse-ld=lld"]
```

```bash
# 或者直接用 mold，Rust 官方支持
sudo apt install mold
```

### 误区 4："LLVM IR 就是汇编"

不是。IR 是**虚拟指令集**，还没有绑定物理寄存器，也没有具体指令编码。它更接近"编译器的通用中间语言"。

而且 LLVM 的优化 pass 会持续把 IR 变换成完全不同的形态——你在 `.ll` 文件里看到的，可能和最终机器码没有一比一对应关系。

### 误区 5："溢出回绕是 bug"

在 Release 模式下 `i32::MAX + 1 == i32::MIN` 是**定义好的行为**，不是 bug。

但如果你在算钱、算数量，**应该在代码里显式检查**，别依赖 Debug 模式的 panic：

```rust
let total = a.checked_add(b).ok_or("溢出")?;
```

### 误区 6："用 `unsafe` 就不安全了"

`unsafe` 只是**让你能写编译器不检查的那几类操作**，它本身不改变代码是否正确。

Rust 里 `unsafe` 覆盖五件事：解引用裸指针、调用 unsafe 函数、访问可变静态变量、实现 unsafe trait、访问 union 字段。

在 `unsafe` 块里，**编译器放弃了检查，但你的义务还在**——不安全代码的正确性由程序员负责。

好的一面是：**这些位置在代码库里是可 grep 的**：

```bash
grep -rn "unsafe" src/
```

C 里没有这个概念——C 代码从头到尾都是 unsafe 的，只是没人标记。

---

## 十、动手练习清单

按顺序做一遍，每一步都有收获：

**第 1 步：看自己的代码编译成什么**

```bash
cargo rustc --release -- --emit=asm
```

打开 `.s` 文件，找到 `main`。对照你的 Rust 源码，找出循环、函数调用、字符串加载分别对应哪几条指令。

**第 2 步：制造一个可观测的优化**

写一个带 `#[inline(never)]` 的简单函数，分别用 `-O0` 和 `-O3` 编译，对比汇编。看看优化器做了什么。

**第 3 步：看 LLVM IR 怎么变**

```bash
cargo rustc --release -- --emit=llvm-ir
cargo rustc -- --emit=llvm-ir          # Debug 版
```

对比两个 `.ll` 文件，看看 `mem2reg` 之后发生了什么。

**第 4 步：用 Godbolt 对比语言**

打开 compiler-explorer.com，左边选 Rust，右边选 C，写同样的逻辑，对比汇编。

**这一步价值最高**——你会亲眼看到 Rust 和 C 生成几乎一样的机器码。**"Rust 比 C 慢"这个说法，在这里被彻底证伪。**

**第 5 步：优化构建配置**

```bash
RUSTFLAGS="-C lto=fat -C codegen-units=1" cargo build --release
cargo bloat --release -n 20
```

**第 6 步：看看别的语言**

- Go：`GODEBUG=gctrace=1 ./program` 看 GC 行为
- Java：`java -XX:+PrintCompilation Main` 看 JIT 编译了哪些方法
- Python：`python -X importtime script.py` 看 import 开销
- Node：`node --trace-opt script.js` 看优化过程

---

## 十一、下一步学什么

如果读完这篇你有了继续往下挖的胃口，几个方向：

**编译器前端**

- 《Crafting Interpreters》——从零实现一个 Lisp 解释器，把词法分析、语法分析、AST 全部过一遍
- Rust 官方教程的 Nomicon（The Rustonomicon）——Unsafe Rust 的权威指南

**LLVM 与后端**

- LLVM 官方文档的 "LLVM IR" 章节
- Chris Lattner 的几场演讲——LLVM 设计的思路讲得最清楚

**x86-64 与汇编**

- 《深入理解计算机系统》（CS:APP）——最好的体系结构入门
- Intel SDM（Software Developer's Manual）——指令集权威手册

**实践项目**

写一个玩具语言的编译器，用 Rust 实现，从词法分析一路做到 LLVM IR 生成。这个项目做完，你在编译原理这一块就通透了。

---

## 参考资料

- Rust 官方文档 The Rustonomicon：https://doc.rust-lang.org/nomicon/
- rustc 开发者指南（了解编译流水线内部）：https://rustc-dev-guide.rust-lang.org/
- LLVM 官方文档：https://llvm.org/docs/
- Compiler Explorer（在线看汇编）：https://godbolt.org/
- Rust Reference（语言规范）：https://doc.rust-lang.org/reference/
- 《Crafting Interpreters》：https://craftinginterpreters.com/
- 《深入理解计算机系统》（CS:APP）：https://www.cs.cmu.edu/afs/cs/academic/class/15213-f15/www/
- Linux 内核的 Rust 支持：https://docs.kernel.org/rust/
