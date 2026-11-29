---
id: l-rust-start
slug: rust-start
title: 从 Hello World 到 Cargo 工作流：Rust 的第一步
difficulty: 2
estMinutes: 80
tags: [Rust, 编程语言, 工具链]
summary: rustup 安装、cargo new 建项目、依赖从 crates.io 引入——跟着写完猜数字游戏，Rust 的日常开发循环就建立起来了。
updated: 2026-11-29
resources:
  - id: r-rust-book
    title: The Rust Programming Language（中文版）
    url: https://kaisery.github.io/trpl-zh-cn/
    type: book
    difficulty: 2
    note: 官方入门书「The Book」的中文翻译，第 1-2 章覆盖本篇全部内容，猜数字游戏正是第 2 章的主线。
  - id: r-rust-playground
    title: Rust Playground
    url: https://play.rust-lang.org/
    type: tool
    difficulty: 1
    note: 浏览器里直接跑 Rust，装不上本地环境也能完成本篇练习。
  - id: r-rust-crate
    title: crates.io
    url: https://crates.io/
    type: doc
    difficulty: 1
    note: Rust 的官方包仓库，相当于 npm/pypi——查文档记得配套看 docs.rs。
---

> 一句话定义：Cargo 是 Rust 的「包管理器 + 构建系统 + 测试运行器」三合一——`cargo new` 建项目、`cargo run` 跑起来、`Cargo.toml` 一行引入依赖；配好这条工作流，后面所有章节都在它之上进行。

## 概念讲解

**先装 rustup，别裸装编译器**。rustup 是 Rust 的版本管理器（类似 nvm 之于 Node），一条命令装好编译器、标准库和 Cargo：

```bash
# Windows：下载 https://win.rustup.rs/，或用 winget
winget install Rustlang.Rustup
# macOS / Linux
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh

rustc --version   # 编译器版本，装完验证
cargo --version   # Cargo 版本
```

装完注意两件事：Windows 上会提示需要 MSVC 构建工具（按提示装 Visual Studio Build Tools 即可）；rustup 默认把 `~/.cargo/bin` 加进 PATH，新开终端生效。

**cargo new：项目即文件夹约定**。Rust 不需要手工搭目录，一个项目就是一套固定结构：

```bash
cargo new hello-rust
cd hello-rust
```

```text
hello-rust/
├── Cargo.toml     # 项目清单：名字、版本、依赖（相当于 package.json）
└── src/
    └── main.rs    # 入口源码（库项目则是 lib.rs）
```

打开 `Cargo.toml` 看一眼——这就是 Rust 世界的 `package.json`：

```toml
[package]
name = "hello-rust"
version = "0.1.0"
edition = "2021"        # 语言版本 Edition，决定启用哪套语法规则

[dependencies]
# 依赖写在这里，格式：名字 = "版本"
```

**日常开发循环只有三条命令**：

```bash
cargo run        # 编译 + 运行（开发时 90% 用它）
cargo build      # 只编译：debug 产物在 target/debug/
cargo build --release   # 发布构建：开优化，产物在 target/release/
cargo check      # 只做类型检查不生成二进制——最快验证代码能不能过编译
```

Rust 编译比解释型语言慢，`cargo check` 存在的意义就是「写一段验一段」：改完代码先 `check` 确认没有编译错误，再 `run` 看运行结果。另外 `target/` 是构建产物目录，建 git 仓库时它默认已写进 `.gitignore`（`cargo new` 自动生成）。

**语法速览：变量、函数与控制流**。先记住和主流语言不同的三个点：

```rust
fn main() {
    let x = 5;              // let 声明变量，类型自动推导
    // x = 6;               // ❌ 报错！Rust 变量默认不可变
    let mut y = 5;          // 要能改，必须显式写 mut
    y += 1;
    println!("x = {x}, y = {y}");   // {} 是占位符，{} 里直接写表达式（内嵌插值）

    let z: i32 = 10;        // 显式标注类型的写法
    let inferred = 3.14;    // 浮点默认推导为 f64

    if inferred > 3.0 {     // if 不需要括号；它是表达式，可以赋值
        println!("大圆周率");
    }

    let desc = if y > 5 { "足够大" } else { "不够大" };   // if-else 的值给 desc
    println!("{desc}");
}

// 函数：fn 名字(参数: 类型) -> 返回类型
// 最后一个表达式（无分号）就是返回值——不用写 return
fn add(a: i32, b: i32) -> i32 {
    a + b                   // 注意没有分号！写分号反而变成「语句」返回 ()
}
```

- **默认不可变**是 Rust 的第一课：编译器逼你想清楚「这个值到底会不会变」，可变性成了代码里的显式信号。
- **`{x}` 内嵌插值**比 `%s` 占位安全，类型不对编译期就报错。
- **分号与返回值**：表达式（无分号）有值，语句（有分号）没值——这个区别贯穿整个 Rust，错误处理篇章会再次见到它。

**循环与 match 的初见**。match 是 Rust 的王牌语法之一，第 2 章会展开，这里先在主线里认识它。

## 跟做主线：猜数字游戏

官方书第 2 章的经典项目——它一次性覆盖「依赖引入、标准库调用、循环、错误处理、match」五件事。完整代码先看全貌：

```bash
cargo new guess && cd guess
cargo add rand          # 引入随机数依赖（写入 Cargo.toml 并自动补语义化版本）
```

```rust
// src/main.rs —— 猜数字完整版
use rand::Rng;              // 引入 trait：rand 的随机能力挂在 Rng trait 上
use std::cmp::Ordering;
use std::io;

fn main() {
    println!("猜数字！范围 1~100");

    let secret = rand::thread_rng().gen_range(1..=100);   // 闭区间 1..=100

    loop {                                          // 无限循环
        println!("请输入你的猜测：");

        let mut guess = String::new();
        io::stdin().read_line(&mut guess).expect("读取输入失败");   // &mut：可变借用，下章展开

        let guess: u32 = match guess.trim().parse() {      // trim 去掉末尾换行，parse 转 u32
            Ok(n) => n,                    // 解析成功 → 拿到数字
            Err(_) => {                    // 解析失败（输入了字母）→ 不崩，重来
                println!("请输入有效数字！");
                continue;
            }
        };

        println!("你猜了：{guess}");

        match guess.cmp(&secret) {         // cmp 比较，返回 Ordering 枚举
            Ordering::Less => println!("太小了！"),
            Ordering::Greater => println!("太大了！"),
            Ordering::Equal => {
                println!("🎉 猜对了！");
                break;                     // 退出循环
            }
        }
    }
}
```

```bash
cargo run
# 猜数字！范围 1~100
# 请输入你的猜测：
# 50
# 太小了！
# abc
# 请输入有效数字！
```

逐点拆解这段代码里值得记住的东西：

1. **`use` 引入路径**：标准库和第三方库一视同仁，`std::io` 与 `rand::Rng` 用法相同。
2. **`cargo add rand`** 是官方的加依赖方式，等价于手改 `Cargo.toml` 后 `cargo build`。依赖版本走语义化版本（`rand = "0.8"` 允许 0.8.x 自动升级），锁定文件 `Cargo.lock` 保证团队构建可复现（要提交进仓库，类比 pnpm-lock.yaml）。
3. **`match` 必须穷尽所有情况**：`Ok`/`Err` 一个都不能少，漏了直接编译不过——这是编译器替你兜底的第一次体验。
4. **`Err(_) =>` 的下划线**：「我不要这个值」。错误处理篇会认真讨论这里该怎么写得更专业。
5. **`continue`/`break`** 和其他语言一致；`loop` 是 Rust 特意的无限循环关键字（比 `while true` 更明确，编译器还能据此做类型推断）。

第一次 `cargo run` 会下载并编译依赖，之后秒级启动——增量编译只重编你改动的部分。

## 常见坑

1. **坑 1：忘记 `mut` 就赋值**。`x = 6;` 报 `E0384 cannot assign twice to immutable variable`——不是 bug，是特性。真要改就声明 `let mut x`；注意读错误信息第一行 + 「help: 」提示，Rust 编译器的报错是出了名的贴心。
2. **坑 2：`println!` 忘记感叹号**。`println(...)` 会报「println is not a function」——带 `!` 的是宏而非函数，Rust 里 `println!`、`vec![]`、`assert_eq!` 都是宏。看到 `!` 就知道是编译期展开的宏。
3. **坑 3：`parse()` 直接 `.unwrap()`**。用户输入不是数字时程序直接崩溃（panic）。本篇主线用 match 接住 `Err` 分支——「解析外部输入永远可能失败」是 Rust 的默认世界观，下一章会系统化它。
4. **坑 4：用 `rustc main.rs` 手工编译**。有 Cargo 不用 Cargo 等于放弃依赖管理和测试——除非学习编译器本身，一切操作都走 `cargo`。
5. **坑 5：中文注释在 Windows 终端乱码**。与 Rust 无关，是终端编码问题：Windows Terminal / PowerShell 7 默认 UTF-8 没事，老的 cmd 可能要 `chcp 65001`。代码文件本身保存为 UTF-8 即可。
6. **坑 6：依赖版本写死太随意**。`rand = "*"` 或空着大版本会让构建不可复现。规范写法 `rand = "0.8"`（语义化版本）+ 提交 `Cargo.lock`，升级用 `cargo update` 显式进行。

## 小练习

1. 跑通主线：建 guess 项目、加 rand 依赖、完成猜数字游戏，并把「太大/太小」的提示改成显示差值（提示：`secret - guess` 需要处理类型与正负）。
2. 用 `cargo new` 建一个 `unit-convert` 项目，写函数 `fn c_to_f(c: f64) -> f64`（摄氏转华氏，`c * 1.8 + 32.0`），在 main 里循环读入数字转换，直到输入 `q` 退出——综合练 parse、loop、break。
3. 故意制造三个编译错误并逐一修复：给不可变变量赋值、`println` 忘写 `!`、函数返回值多写了分号——记录每个错误码（E0384 等）和编译器的 help 提示。
4. 在 crates.io 搜索 `chrono`（日期时间库），用 `cargo add chrono` 引入并打印今天的日期与「今天是本周第几天」——练习查第三方文档（docs.rs）。
5. 思考题：`let x = 5; x = 6;` 在 Python/JS 里毫无问题，Rust 为什么把它定为编译错误？结合「默认不可变」想想这对团队协作时阅读代码的影响。
