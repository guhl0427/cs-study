---
id: l-rust-structs
slug: rust-structs
title: 结构体、枚举与模式匹配：给数据建模
difficulty: 3
estMinutes: 85
tags: [Rust, 类型系统]
summary: struct 定义与 impl 方法、enum 携带数据、match 的穷尽性检查——用「待办事项」模型体会 Rust 类型系统如何把非法状态挡在编译期。
updated: 2026-11-29
resources:
  - id: r-rust-book-struct
    title: The Book · 第 5-6 章：结构体与枚举
    url: https://kaisery.github.io/trpl-zh-cn/ch05-00-structs.html
    type: book
    difficulty: 3
    note: 官方正篇，第 6 章的 Option 与 match 是本篇重点。
  - id: r-rust-ex
    title: Rust by Example
    url: https://rust-by-example-ext4.eighty-twenty.net/
    type: doc
    difficulty: 2
    note: 以小例子组织语法速查，看完本篇后当字典用。
---

> 一句话定义：struct 描述「数据长什么样」、enum 描述「数据有哪几种可能」、match 负责把每一种可能都处理掉——三者配合，编译器替你确认「所有情况都处理了，没有漏网之鱼」。

## 概念讲解

**struct：给数据一个形状**。和其他语言的类相似，但没有继承——Rust 用「组合 + trait」代替继承（trait 后续篇章再深入，本篇先用起来）：

```rust
struct Todo {
    id: u32,
    title: String,
    done: bool,
}

// impl 块：为类型挂方法（关联函数 + 实例方法）
impl Todo {
    // 关联函数（没有 self）——类似「静态方法」，惯例用作构造器
    fn new(id: u32, title: String) -> Todo {
        Todo { id, title, done: false }   // 字段名与变量名相同时可简写
    }

    // 实例方法（&self 只读借用自己）
    fn display(&self) -> String {
        let mark = if self.done { "✓" } else { " " };
        format!("[{mark}] #{} {}", self.id, self.title)
    }

    // 实例方法（&mut self 可变借用自己——要改字段必须可变借用）
    fn finish(&mut self) {
        self.done = true;
    }
}

fn main() {
    let mut t = Todo::new(1, String::from("学完 Rust 入门"));
    println!("{}", t.display());
    t.finish();                    // t 必须声明为 mut——调 &mut self 方法
    println!("{}", t.display());
}
```

三个必须记住的细节：

1. **方法接收者的三种形态**：`&self`（只读）、`&mut self`（要改字段）、`self`（吞掉所有权，少见）——和上一章的借用规则完全一致。
2. **调用 `t.finish()` 时 `t` 必须 `let mut`**：不然 E0596。
3. **字段初始化简写**：`Todo { id, title, done: false }` 里 `id` 是 `id: id` 的简写——和 JS 的 `{ id }` 属性简写同源。

**enum：不是「一组常量」，而是「带数据的可能性集合」**。这是 Rust 枚举最让其他语言程序员惊讶的地方——每个变体可以携带不同类型的数据：

```rust
enum Shape {
    Circle(f64),                              // 变体携带圆半径
    Rectangle(f64, f64),                      // 携带宽高
    Point { x: f64, y: f64 },                 // 携带命名字段
}

fn area(s: &Shape) -> f64 {
    match s {                                 // match 处理 &Shape
        Shape::Circle(r) => 3.14159 * r * r,              // r 绑定出携带的数据
        Shape::Rectangle(w, h) => w * h,
        Shape::Point { x, y } => 0.0,                     // 命名字段直接绑定 x、y
    }
}
```

对比其他语言怎么表达同样的东西？JS 里一个对象 `{ kind: 'circle', r: 2 }`，用 if 判断 kind——**漏判一个 kind 运行时才发现**；Rust 的 match **漏一个变体直接编译不过**。这就是「让非法状态无法表达」的一半：可能性封闭在 enum 里。

**Option<T>：没有 null 的世界**。Rust 没有空指针——「可能没有值」用枚举表达：

```rust
enum Option<T> {
    Some(T),     // 有值，携带值本身
    None,        // 没有值
}

fn find_by_id(list: &[Todo], id: u32) -> Option<&Todo> {
    list.iter().find(|t| t.id == id)    // 找到 → Some(&todo)，找不到 → None
}

fn main() {
    let todos = vec![Todo::new(1, String::from("买菜"))];
    match find_by_id(&todos, 1) {
        Some(t) => println!("找到：{}", t.title),
        None => println!("没有这个 id"),
    }
}
```

Ten billion dollar mistake（null 的发明者名言）在 Rust 被根除：编译器**强迫**你处理 None 分支，`.is_null()` 式的运行时崩溃不存在。想直接用 Option 里的值？快捷方法：

```rust
let maybe = find_by_id(&todos, 99);
// maybe.unwrap()          // None 时 panic——原型期偷懒可以，工程代码慎用
let t = maybe.unwrap_or(&fallback);       // None 时给默认值
if let Some(t) = find_by_id(&todos, 1) {  // 只关心 Some 的场景用 if let
    println!("找到：{}", t.title);
}
```

**match：穷尽性是它的灵魂**。match 语法要点在猜数字里见过，本篇补全它作为「建模工具」的角色：

```rust
// match 也是表达式——每个分支返回同类型的值
let label = match t.done {
    true => "已完成",
    false => "进行中",
};

// 处理枚举变体时可以嵌套解构 + 守卫条件
enum Event { Click { x: i32, y: i32 }, Key(char), Quit }

fn handle(e: &Event) {
    match e {
        Event::Click { x, y } if *x < 0 => println!("屏幕外点击 {x},{y}"),   // 守卫：if 条件
        Event::Click { x, y } => println!("点击 {x},{y}"),
        Event::Key('q') => println!("按了 q"),
        Event::Key(_) => println!("其他按键"),
        Event::Quit => std::process::exit(0),
    }
}
```

穷尽性检查会计算所有变体 + 守卫的覆盖情况，漏了报错 `E0004 non-exhaustive patterns`。配合 `_` 通配兜底，但**能枚举就别用 `_` 兜底**——新加变体时穷尽的 match 会在每个处理点报编译错误提醒你，`_` 兜底则静默吞掉。

**derive：给类型批量解锁常用能力**。println 打印结构体、比较两个结构体，需要实现对应 trait——`#[derive(...)]` 一行搞定：

```rust
#[derive(Debug, Clone, PartialEq)]      // Debug: {:?} 打印；Clone: .clone()；PartialEq: ==
struct Todo {
    id: u32,
    title: String,
    done: bool,
}

let t = Todo::new(1, String::from("买菜"));
println!("{t:?}");                       // Debug 打印：Todo { id: 1, title: "买菜", done: false }
println!("{t:#?}");                      // 多行美化版（pretty debug）
```

Debug 和 Clone 是日常使用频率最高的两个； PartialEq 让结构体能 `==` 比较（测试断言常用 `assert_eq!`，就依赖它）。

## 跟做主线：待办事项数据模型

第 5 篇综合项目的基础设施——把「一个待办应用需要什么数据」建模出来：

```rust
// src/main.rs —— todo 模型 + 统计报表
#[derive(Debug, Clone, PartialEq)]
enum Priority { Low, Medium, High }

#[derive(Debug, Clone)]
struct Todo {
    id: u32,
    title: String,
    priority: Priority,
    done: bool,
}

impl Todo {
    fn new(id: u32, title: String, priority: Priority) -> Todo {
        Todo { id, title, priority, done: false }
    }
    fn finish(&mut self) { self.done = true; }
    fn label(&self) -> String {
        let mark = if self.done { "✓" } else { " " };
        let pri = match self.priority {
            Priority::High => "!!!",
            Priority::Medium => "!!",
            Priority::Low => "!",
        };
        format!("[{mark}] #{:<3} {:<4} {}", self.id, pri, self.title)
        // {:<3} 左对齐占 3 格——println 的格式化语法，表格感立现
    }
}

fn main() {
    let mut todos = vec![
        Todo::new(1, String::from("写周报"), Priority::High),
        Todo::new(2, String::from("回复邮件"), Priority::Low),
        Todo::new(3, String::from("准备演示"), Priority::Medium),
    ];

    todos[0].finish();

    for t in &todos {
        println!("{}", t.label());
    }

    // match 统计：枚举的穷尽性在这发挥作用
    let (done_n, mut high_open) = (0, 0);
    for t in &todos {
        if t.done { done_n += 1; }
        match t.priority {
            Priority::High if !t.done => high_open += 1,
            _ => {}
        }
    }
    println!("完成 {done_n}/{}，未完成的高优先级：{high_open}", todos.len());
}
```

运行后观察三点：`label()` 里 match 把每个优先级映射成固定显示；统计里的 `Priority::High if !t.done` 用守卫合并了两个条件；`for t in &todos` 是**借用迭代**——循环体里拿到的 `t` 是 `&Todo`，循环后 todos 完好（写 `for t in todos` 则会发生移动，todos 被吞掉，下一章 vector 细讲）。

## 常见坑

1. **坑 1：给非 mut 结构体调 `&mut self` 方法**。`let t = Todo::new(...); t.finish();` → E0596。结构体可变性属于变量本身，声明 `let mut t`。
2. **坑 2：忘了 derive(Debug) 就 `{t:?}`**。报「Todo doesn't implement Debug」——加 `#[derive(Debug)]`。建议：**每个自定义 struct/enum 默认挂上 `#[derive(Debug, Clone, PartialEq)]`**，需要再删。
3. **坑 3：match 里用了 `_` 兜底却以为全覆盖**。加新枚举变体后编译器不再报错、新变体静默走 `_`——排查半天。原则：枚举分支逐个写全，`_` 只在变体特别多且确实统一处理时用。
4. **坑 4：直接 `.unwrap()` Option**。None 一 unwrap 就 panic，把编译期保证退化回运行时崩溃。原型期可用；要交付的代码用 match / if let / unwrap_or。
5. **坑 5：字符串字段用 &str 存进 struct**。struct 字段必须拥有所有权（`title: &str` 编译报错需要生命周期标注）。字段用 String，方法参数收 &str——「存 String、传 &str」是标准姿势。
6. **坑 6：以为枚举像 C 那样只能存整数**。Rust 的 enum 是「sum type / tagged union」，能携带任意数据——把它当建模工具用，而不只是常量集合。

## 小练习

1. 扩展主线模型：给 Todo 加 `due: Option<String>` 字段（截止日期，可能没有），label() 里用 match 把 None 显示为 `-`、Some(d) 显示为 `d`——练习 Option 与格式化。
2. 写一个 `BankAccount` 结构体（余额 f64 + 存取历史 Vec<f64>），实现 `deposit(&mut self, n: f64)`、`withdraw(&mut self, n: f64) -> Result<(), String>`（余额不足返回错误，为下一章预热）。
3. 定义 `enum Shape` 并实现 `area()` 和 `perimeter()` 两个 match 全覆盖函数，故意删掉一个分支看 E0004 报错长什么样。
4. 用 `if let` 重写一段 match：遍历 `Vec<Option<i32>>`，只打印 Some 且值大于 10 的项（提示：`if let Some(n) = x` 与 `if n > 10` 可以用 `else if let` 链或先 match）。
5. 思考题：JS 里 `{ kind: 'circle', r: 2 }` 的「kind 字段 + if 分发」与 Rust 的「enum + match」，在「新增一种形状时要改哪些地方」这件事上有何不同？从这个角度解释「编译期保证」的价值。
