---
id: l-rust-errors
slug: rust-errors
title: 错误处理：Result、? 与 panic 的边界
difficulty: 3
estMinutes: 85
tags: [Rust, 错误处理]
summary: panic 与 Result 各管什么、? 运算符如何逐层上抛、自定义错误类型怎么设计——把「可能失败」变成函数签名里看得见的承诺。
updated: 2026-11-29
resources:
  - id: r-rust-book-err
    title: The Book · 第 9 章：错误处理
    url: https://kaisery.github.io/trpl-zh-cn/ch09-00-unrecoverable-errors-with-panic.html
    type: book
    difficulty: 3
    note: panic 与 Result 的官方正篇；第 7 节的自定义错误示例值得照抄。
  - id: r-thiserror
    title: thiserror / anyhow 的作者博客：错误处理哲学
    url: https://blog.burntsushi.net/rust-error-handling/
    type: doc
    difficulty: 4
    note: Rust 生态错误处理的事实标准作者长文，进阶再读；本篇只讲标准库玩法。
---

> 一句话定义：不可恢复的程序 bug 用 panic（崩溃并打印现场），可预期会失败的操作用 `Result<T, E>`（成功装 T、失败装 E）——`?` 让失败沿调用链优雅上抛，函数签名从此诚实。

## 概念讲解

**先分清两类错误**。「用户输错了数字」和「数组越界」不是一个量级的问题：

```text
可恢复错误：文件不存在、网络超时、输入解析失败 → 调用方可以处理（提示重试/换路径）
不可恢复错误：数组越界、断言失败、逻辑上的不可能分支 → 程序已经不可信，直接崩溃
```

Rust 把这个区分做进了语言：可恢复用 `Result`，不可恢复用 `panic!`。**关键认知：panic 不是异常（exception）**——它不走调用栈逐层找 catch，而是当场终止线程并打印现场。因此「用 panic 当异常用、到处 catch」的套路在 Rust 里不成立。

**Result：把失败放进类型系统**：

```rust
enum Result<T, E> {
    Ok(T),    // 成功，装着结果
    Err(E),   // 失败，装着错误信息
}

// 标准库的文件读取函数签名——失败可能性写在返回类型里
// fn read_to_string(path: &Path) -> io::Result<String>   // io::Result<T> = Result<T, io::Error>
```

和 Option 一样，编译器强迫你处理两个分支：

```rust
use std::fs;

fn main() {
    let content = fs::read_to_string("config.txt");
    match content {
        Ok(text) => println!("读到了 {} 个字符", text.len()),
        Err(e) => eprintln!("读取失败：{e}"),     // eprintln! 打到 stderr
    }
}
```

**`?` 运算符：失败就上抛，成功就拆包**。层层 match 写起来冗长，`?` 是 Rust 的答案：

```rust
use std::fs;
use std::io;

// 函数返回 io::Result——里面的 ? 遇到 Err 就「立刻把这个 Err 作为本函数返回值」
// 遇到 Ok 则拆包取出 String 继续往下走
fn read_config() -> io::Result<String> {
    let text = fs::read_to_string("config.txt")?;   // 失败？直接 return Err(e)
    let lines: Vec<&str> = text.lines().collect();   // 成功？text 拿到手继续
    Ok(lines.first().unwrap_or_default().to_string())
}

// 等价于手写 match，但六行变一行：
// let text = match fs::read_to_string("config.txt") {
//     Ok(t) => t,
//     Err(e) => return Err(e),
// };
```

`?` 的本质：**「我处理不了这个错，交给我的调用者」**——错误沿调用链逐层冒泡，直到有人真正处理。这是异常机制的上抛能力，但没有隐藏控制流：每个可能失败的调用点都有显式的 `?`，错误路径在代码里看得见。

**自定义错误类型：错误也可以建模**。用上一章的 enum 给「这个程序可能怎么失败」建模：

```rust
use std::fmt;

#[derive(Debug)]
enum ConfigError {
    FileNotFound(String),          // 变体携带上下文：哪个文件
    ParseFailed { line: usize, msg: String },   // 结构体变体：哪一行、什么问题
}

// 实现 Display 才能被 println 的 {} 打印
impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::FileNotFound(name) => write!(f, "找不到文件：{name}"),
            ConfigError::ParseFailed { line, msg } => write!(f, "第 {line} 行解析失败：{msg}"),
        }
    }
}

fn parse_line(line: &str, no: usize) -> Result<u32, ConfigError> {
    line.parse().map_err(|_| ConfigError::ParseFailed {
        line: no,
        msg: line.to_string(),
    })
}
```

多个不同来源的错误要在一个函数里用 `?` 混用怎么办？两种标准姿势：

```rust
// 姿势 1：Box<dyn Error>——「任何错误都行」，原型与 CLI 脚本的实用选择
use std::error::Error;

fn run() -> Result<(), Box<dyn Error>> {
    let text = std::fs::read_to_string("data.txt")?;   // io::Error 自动转 Box
    let n: i32 = text.trim().parse()?;                 // ParseIntError 也自动转
    println!("{n}");
    Ok(())
}

// 姿势 2：定义本程序统一错误枚举 + From 转换——库和正式项目的主流
impl From<io::Error> for ConfigError {
    fn from(e: io::Error) -> Self {
        ConfigError::FileNotFound(e.to_string())
    }
}
// 有了 From，io::Error 遇到 ? 会自动转成 ConfigError 再上抛
```

生态里的 `thiserror`（自动生成上述模板代码）与 `anyhow`（更强的 Box<dyn Error>）是这两个姿势的工程化封装——先掌握标准库写法，用到时再看它们就秒懂。

**unwrap 家族的规范用法**。每个 unwrap 都是一个「我赌它不会失败」：

```rust
let n: i32 = "42".parse().unwrap();          // 输入写死才安全；来自外部就可能是 panic
let v = vec![1, 2, 3];
let first = v.first().expect("列表初始化后必有元素");   // expect 带 reason，优于裸 unwrap
// 真正的规范：
// 1. 测试代码随便 unwrap（失败就红，正好）
// 2. 原型期 unwrap 快速推进，交付前全局搜一遍逐个替换
// 3. 有不变量保证时用 expect("为什么这里不可能失败")
```

**main 也能返回 Result**：错误直接冒泡到顶层，失败时程序以非零码退出并打印错误——CLI 程序的标准收尾姿势：

```rust
fn main() -> Result<(), Box<dyn Error>> {
    let n: i32 = std::fs::read_to_string("n.txt")?.trim().parse()?;
    println!("{n}");
    Ok(())           // main 的成功返回值别忘了
}
```

## 跟做主线：健壮的配置读取器

把本章组合成一个真实感十足的小程序：读配置、解析行、逐行报告错误位置——**错误不是打断，而是信息**：

```rust
// src/main.rs
use std::error::Error;
use std::fmt;
use std::fs;

#[derive(Debug)]
enum ConfigError {
    Io(String),
    BadLine { no: usize, raw: String },
}

impl fmt::Display for ConfigError {
    fn fmt(&self, f: &mut fmt::Formatter<'_>) -> fmt::Result {
        match self {
            ConfigError::Io(e) => write!(f, "文件读取失败：{e}"),
            ConfigError::BadLine { no, raw } => write!(f, "第 {no} 行无法解析：{raw:?}"),
        }
    }
}

impl From<std::io::Error> for ConfigError {
    fn from(e: std::io::Error) -> Self { ConfigError::Io(e.to_string()) }
}

// 解析格式：key=value。返回 Result 让调用者决定单行失败怎么办
fn parse_line(raw: &str, no: usize) -> Result<(String, String), ConfigError> {
    match raw.split_once('=') {
        Some((k, v)) => Ok((k.trim().to_string(), v.trim().to_string())),
        None => Err(ConfigError::BadLine { no, raw: raw.to_string() }),
    }
}

fn load_config() -> Result<Vec<(String, String)>, Box<dyn Error>> {
    let text = fs::read_to_string("config.txt")?;    // io::Error --From--> ConfigError
    let mut pairs = Vec::new();
    for (i, line) in text.lines().enumerate() {
        match parse_line(line, i + 1) {
            Ok(kv) => pairs.push(kv),
            // 单行坏了不中断：收集错误信息继续——业务上常比「全有或全无」更合理
            Err(e) => eprintln!("跳过坏行（{e}）"),
        }
    }
    Ok(pairs)
}

fn main() -> Result<(), Box<dyn Error>> {
    let config = load_config()?;
    for (k, v) in &config {
        println!("{k:<10} = {v}");
    }
    Ok(())
}
```

先建一个 `config.txt`（包含一行故意写坏的）跑通，再删掉文件看 `From` 转换后的错误提示。注意设计里的分层：`parse_line` 用枚举错误精确表达「行坏在哪」，`load_config` 选择「跳过坏行继续」的业务策略，`main` 只管冒泡兜底——**错误类型讲「哪里坏了」，错误策略讲「怎么办」**，两者分开设计。

## 常见坑

1. **坑 1：`?` 用在返回值不是 Result 的函数里**。报错「? operator can only be used in functions that return Result」——`?` 上抛给谁？函数返回类型必须是 Result（或 Option）。main 返回 `()` 时用 `?` 同理报错。
2. **坑 2：Option 与 Result 用错**。Option 表「可能没有」，Result 表「可能失败且要说明原因」——查找返回 Option，IO 返回 Result。`.ok()` / `.ok_or(...)` 可互转。
3. **坑 3：panic 当异常抛**。`panic!("参数不合法")` 不是给调用者处理的通道，调用者无法优雅捕获（catch_unwind 很少用）。库代码里一切可预期失败都应返回 Result。
4. **坑 4：错误信息丢上下文**。`Err("解析失败".to_string())` 三个函数都抛一样的字符串，排障无从下手。用枚举变体携带上下文（文件名/行号/原始值），或至少 `format!("解析 {input} 失败")`。
5. **坑 5：`Box<dyn Error>` 用进库的公开 API**。调用方拿到不透明黑盒无法按错误类型分支处理。库用具体错误枚举；Bin（可执行程序）才放心用 Box。
6. **坑 6：忘了 `Ok(())` 的分号艺术**。函数最后一行 `Ok(())` 带不带分号都能编译，但带分号后 `Ok(())` 变语句、函数返回类型推断就错了——保持「最后表达式即返回值」的直觉。

## 小练习

1. 跑通主线：建 config.txt（含一行坏数据）→ 运行观察「跳过坏行」输出 → 删掉文件再运行，观察 From 转换后的错误提示与退出码（`echo %ERRORLEVEL%` / `$?`）。
2. 给 `BankAccount::withdraw` 练习收尾：把上一章的 `Result<(), String>` 升级为 `Result<(), BankError>` 枚举（`Insufficient { need, have }` / `InvalidAmount(f64)`），实现 Display 并在 main 里 match 两种错误分别打印。
3. 写 `fn read_int(prompt: &str) -> i32`：循环读 stdin 直到解析成功（每次失败打印友好提示）——练习「错误作为重试入口」的交互模式。
4. 把主线 `load_config` 的错误策略改成「遇到第一行坏数据立即整体失败」，比较两种策略的适用场景，写出你的判断标准。
5. 思考题：异常机制的调用点看不到「谁会抛」，Rust 的 `?` 让每个可能失败的调用点显式可见——说说这对「读代码时评估某段操作可能怎么失败」的影响。
