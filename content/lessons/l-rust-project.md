---
id: l-rust-project
slug: rust-project
title: 综合实战：命令行待办工具
difficulty: 4
estMinutes: 100
tags: [Rust, 实战项目, serde]
summary: 把前四篇全部用上：Vec 集合、命令行参数、serde_json 持久化、模块拆分与 cargo test——交付一个能真用的 todo CLI。
updated: 2026-11-29
resources:
  - id: r-serde
    title: serde 文档
    url: https://serde.rs/
    type: doc
    difficulty: 3
    note: Rust 序列化事实标准，本篇用 serde + serde_json 持久化数据。
  - id: r-rust-book-test
    title: The Book · 第 11 章：自动化测试
    url: https://kaisery.github.io/trpl-zh-cn/ch11-00-testing.html
    type: book
    difficulty: 3
    note: cargo test 的官方正篇，本篇「测试先行」小节的延伸阅读。
---

> 一句话定义：一个真实的 Rust 项目 = Vec 集合管理状态 + 参数解析驱动命令 + serde_json 落盘持久化 + 模块拆分（main 薄、逻辑厚）+ cargo test 守住核心逻辑——四门课的知识一次串起来。

## 概念讲解

**先把用到的两个新面孔讲清楚**（都是主线项目必需的最小集）。

**Vec<T>：动态数组**——Rust 最常用的集合：

```rust
let mut v = vec![1, 2, 3];          // vec! 宏创建；Vec<T> 拥有元素所有权
v.push(4);                           // 追加（v 必须 mut）
v.pop();                             // 弹出末尾
let second = v[1];                   // 索引访问（越界 = panic！）
let safe = v.get(10);                // get 返回 Option<i32>——越界安全访问

for x in &v { println!("{x}"); }     // 借用遍历：循环后 v 依然可用
// for x in v { ... }                // 移动遍历：v 被吞掉，循环后不能再用
let doubled: Vec<i32> = v.iter().map(|x| x * 2).collect();   // map + collect 管道
let evens: Vec<&i32> = v.iter().filter(|x| *x % 2 == 0).collect();
```

规则与所有权一脉相承：`Vec` 拥有元素，`&v` 只读借用、`&mut v` 可变借用，越界用 `get` 走 Option 安全路径。

**serde：一行 derive 完成序列化**：

```toml
# Cargo.toml 的 [dependencies] 追加：
serde = { version = "1", features = ["derive"] }
serde_json = "1"
```

```rust
use serde::{Deserialize, Serialize};

#[derive(Serialize, Deserialize, Debug, Clone)]
struct Todo {
    id: u32,
    title: String,
    done: bool,
}

fn main() {
    let t = Todo { id: 1, title: String::from("买菜"), done: false };
    let json = serde_json::to_string_pretty(&t).unwrap();     // 序列化：struct → JSON
    println!("{json}");
    let back: Todo = serde_json::from_str(&json).unwrap();    // 反序列化：JSON → struct
    println!("{:?}", back.title);
}
```

`#[derive(Serialize, Deserialize)]` 编译期生成转换代码——字段名自动对上 JSON key。**格式校验也是编译器给的**：JSON 缺字段/类型不对，`from_str` 返回 Err 而不是静默产出错误数据。

**项目布局：main.rs 薄、lib.rs 厚**。一个 Rust 项目可以同时有入口和库两份代码，职责分开：

```text
todo-cli/
├── Cargo.toml
└── src/
    ├── lib.rs      # 核心逻辑：模型 + 操作函数 + 测试（不碰 I/O）
    └── main.rs     # 入口：解析命令行参数、调用 lib.rs、打印结果
```

拆分的理由不玄学：**核心逻辑不依赖 stdin/stdout，就能用 cargo test 无头测试**——这和前端「组件抽离渲染逻辑、hooks 抽离副作用」是同一条工程纪律（呼应软件工程课程的测试金字塔）。

## 跟做主线：完整源码

```bash
cargo new todo-cli && cd todo-cli
cargo add serde --features derive
cargo add serde_json
```

```rust
// ============ src/lib.rs：核心逻辑层（可无头测试） ============
use serde::{Deserialize, Serialize};
use std::fs;
use std::path::Path;

#[derive(Serialize, Deserialize, Debug, Clone)]
pub struct Todo {
    pub id: u32,
    pub title: String,
    pub done: bool,
}

// 数据文件 = Vec<Todo> 的 JSON。读：文件不存在视为空列表（首次运行体验）
pub fn load(path: &Path) -> std::io::Result<Vec<Todo>> {
    match fs::read_to_string(path) {
        Ok(text) => Ok(serde_json::from_str(&text)
            .map_err(|e| std::io::Error::new(std::io::ErrorKind::InvalidData, e))?),
        Err(e) if e.kind() == std::io::ErrorKind::NotFound => Ok(Vec::new()),
        Err(e) => Err(e),
    }
}

pub fn save(path: &Path, todos: &[Todo]) -> std::io::Result<()> {
    let json = serde_json::to_string_pretty(todos)
        .map_err(|e| std::io::Error::new(std::io::ErrorKind::InvalidData, e))?;
    fs::write(path, json)
}

// 分配 id：当前最大 id + 1。纯函数——输入输出只关于参数，测试友好
pub fn next_id(todos: &[Todo]) -> u32 {
    todos.iter().map(|t| t.id).max().unwrap_or(0) + 1
}

pub fn add(todos: &mut Vec<Todo>, title: &str) -> u32 {
    let id = next_id(todos);
    todos.push(Todo { id, title: title.to_string(), done: false });
    id
}

pub fn toggle(todos: &mut Vec<Todo>, id: u32) -> Result<(), String> {
    let t = todos.iter_mut().find(|t| t.id == id)
        .ok_or(format!("不存在 id 为 {id} 的待办"))?;
    t.done = !t.done;
    Ok(())
}

pub fn remove(todos: &mut Vec<Todo>, id: u32) -> Result<(), String> {
    let before = todos.len();
    todos.retain(|t| t.id != id);                    // retain：原地过滤（保留谓词为真的）
    if todos.len() == before { return Err(format!("不存在 id 为 {id} 的待办")); }
    Ok(())
}

pub fn render(todos: &[Todo]) -> String {
    if todos.is_empty() { return String::from("（空空如也）"); }
    let mut lines = Vec::new();
    for t in todos {
        let mark = if t.done { "✓" } else { " " };
        lines.push(format!("[{mark}] #{:<3} {}", t.id, t.title));
    }
    let done_n = todos.iter().filter(|t| t.done).count();
    lines.push(format!("共 {} 条，完成 {}", todos.len(), done_n));
    lines.join("\n")
}

#[cfg(test)]                                          // 只在 cargo test 时编译
mod tests {
    use super::*;

    fn sample() -> Vec<Todo> {
        vec![
            Todo { id: 1, title: String::from("a"), done: false },
            Todo { id: 2, title: String::from("b"), done: true },
        ]
    }

    #[test]
    fn test_add_assigns_incrementing_id() {
        let mut todos = sample();
        let id = add(&mut todos, "新任务");
        assert_eq!(id, 3);
        assert_eq!(todos.len(), 3);
    }

    #[test]
    fn test_toggle_roundtrip() {
        let mut todos = sample();
        toggle(&mut todos, 1).unwrap();
        assert!(todos[0].done);
        toggle(&mut todos, 1).unwrap();
        assert!(!todos[0].done);
    }

    #[test]
    fn test_toggle_missing_is_err() {
        let mut todos = sample();
        assert!(toggle(&mut todos, 99).is_err());
    }

    #[test]
    fn test_render_contains_stats() {
        let out = render(&sample());
        assert!(out.contains("共 2 条，完成 1"));
    }
}
```

```rust
// ============ src/main.rs：入口层（参数解析 + 落盘 + 打印） ============
use std::path::Path;
use std::process;
use todo_cli::{add, load, remove, render, save, toggle};   // 依赖 lib 的包名（Cargo.toml 的 name）

fn main() {
    let args: Vec<String> = std::env::args().collect();    // 收集命令行参数
    let data_path = Path::new("todos.json");

    let mut todos = match load(data_path) {
        Ok(t) => t,
        Err(e) => { eprintln!("数据文件损坏：{e}"); process::exit(1); }
    };

    // 子命令路由：todo-cli add <标题> / list / done <id> / rm <id>
    let outcome = match args.get(1).map(String::as_str) {
        Some("add") => match args.get(2) {
            Some(title) => { let id = add(&mut todos, title); Ok(format!("已添加 #{id}")) }
            None => Err(String::from("用法：todo-cli add <标题>")),
        },
        Some("list") => Ok(render(&todos)),
        Some("done") => match args.get(2).and_then(|s| s.parse::<u32>().ok()) {
            Some(id) => toggle(&mut todos, id).map(|_| format!("已切换 #{id} 状态")),
            None => Err(String::from("用法：todo-cli done <id>")),
        },
        Some("rm") => match args.get(2).and_then(|s| s.parse::<u32>().ok()) {
            Some(id) => remove(&mut todos, id).map(|_| format!("已删除 #{id}")),
            None => Err(String::from("用法：todo-cli rm <id>")),
        },
        _ => Err(String::from("子命令：add <标题> | list | done <id> | rm <id>")),
    };

    match outcome {
        Ok(msg) => println!("{msg}"),
        Err(msg) => { eprintln!("{msg}"); process::exit(1); }   // 用错命令：非零退出码
    }

    if let Err(e) = save(data_path, &todos) {                   // 结果落盘
        eprintln!("保存失败：{e}");
        process::exit(1);
    }
}
```

```bash
cargo run -- list              # 首次运行：空空如也
cargo run -- add 学 Rust
cargo run -- add 写周报
cargo run -- done 1
cargo run -- list              # [✓] #1   学 Rust
cargo test                     # 4 个测试全绿
cargo build --release          # 交付：target/release/todo-cli.exe 单文件可执行
```

**工程要点复盘**：参数解析手写 `match args.get(1)` 够用且零依赖（更大的项目用 clap 库声明式定义子命令）；`done` 的语义做成 toggle（切换）而非单向完成——`map(|_| ...)` 把 `Result<(), String>` 映射成 `Result<String, String>` 复用统一出口；错误走 stderr + 非零退出码，是 CLI 与 shell 脚本世界的契约。

## 常见坑

1. **坑 1：main.rs 放全部逻辑再想测**。逻辑粘死在 stdin/stdout 上无法无头测试。先拆 lib.rs/main.rs 再写逻辑，顺序别反。
2. **坑 2：`for t in todos` 移动遍历后继续用**。集合被吞掉，后续访问报 E0382。遍历不改用 `&todos`，要改用 `iter_mut()`。
3. **坑 3：JSON 文件手改坏了程序崩溃**。`load` 里 `from_str` 的 Err 直接 `?` 上抛会在 main 显示晦涩的 serde 报错——主线用 map_err 包装成人话；生产还可以自动备份坏文件。
4. **坑 4：id 分配用 `todos.len() + 1`**。删除后 len 变小，新 id 会撞已有 id。用「最大 id + 1」（或独立计数器）。
5. **坑 5：测试与主逻辑耦合在 main.rs**。`#[cfg(test)] mod tests` 放在逻辑所在的 lib.rs 内，测试能直接调私有函数；main.rs 的测试只能走公开 API。
6. **坑 6：`cargo run -- add xxx` 忘了 `--`**。`cargo run add xxx` 会把 add 当 cargo 的参数。`--` 之后的参数才交给你的程序。

## 小练习

1. 跑通主线全部命令，然后 `cargo test`；故意改坏 `next_id`（返回 0）看哪个测试红——建立「测试抓住回归」的手感。
2. 加 `edit <id> <新标题>` 子命令：在 lib.rs 写 `edit` 函数 + 1 个测试，main.rs 挂路由——完整走一遍「逻辑层→测试→入口」的开发节奏。
3. 给 `load` 加坏文件容错：JSON 损坏时把坏文件重命名为 `todos.json.bak-时间戳` 并返回空列表（提示：`std::fs::rename` + `std::time::SystemTime`），为它写一个测试（测试里用 `std::env::temp_dir()` 建临时文件）。
4. 用 `--help` 思路重做参数路由：无参数时打印用法定向到 stderr 且退出码非 0，写个 shell 脚本循环调用各子命令验证退出码。
5. 思考题：`render` 返回 String 而不是直接 println——这个「纯函数化」决定带来了什么测试便利？如果把 save 也收进 lib，测试策略会有什么不同？
