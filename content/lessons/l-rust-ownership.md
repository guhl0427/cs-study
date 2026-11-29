---
id: l-rust-ownership
slug: rust-ownership
title: 所有权与借用：没有 GC 的内存安全
difficulty: 3
estMinutes: 90
tags: [Rust, 内存管理]
summary: Rust 不用垃圾回收也不用手动 free——值有唯一所有者，借走要打借条。这篇把移动语义、借用规则、&str vs String 一次讲透，并教你读懂 E0382/E0502 报错。
updated: 2026-11-29
resources:
  - id: r-rust-book-own
    title: The Book · 第 4 章：认识所有权
    url: https://kaisery.github.io/trpl-zh-cn/ch04-00-understanding-ownership.html
    type: book
    difficulty: 3
    note: 所有权系统的官方正篇，本篇是它的浓缩 + 报错排查视角。
  - id: r-rust-visualize
    title: Borrows and Moves（可视化讲解）
    url: https://rufflewind.com/2016-10-30/rust-move-borrow
    type: doc
    difficulty: 3
    note: 用图解方式呈现移动与借用，配合本篇 ASCII 图食用。
---

> 一句话定义：每个值有且只有一个「所有者」，赋值和传参默认是「移动」而非复制；不改所有权的前提下临时使用用「借用」（`&`）——这套编译期规则让 Rust 不需要垃圾回收器也能保证内存安全。

## 概念讲解

**为什么 Rust 要发明所有权？** 内存管理的历史就是两条路线的斗争：

```text
手动管理（C/C++）：malloc/free 自己负责 → 快，但忘记 free = 泄漏，use-after-free = 安全漏洞
垃圾回收（Java/Go/JS）：运行时自动回收   → 安全省心，但要付出运行时开销与停顿
所有权（Rust）：编译期规则 + 零运行时开销 → 快和安全兼得，代价是学习曲线和「和编译器搏斗」
```

所有权规则只有三条，先背下来，本篇结束你会有全新的理解：

1. Rust 中每个值都有一个**所有者**（owner）——通常是某个变量。
2. 同一时刻**有且只有一个**所有者。
3. 所有者离开作用域，值被自动**释放**（调用 drop）。

**移动语义：赋值 = 转让所有权**。这是与所有主流语言差异最大的一点：

```rust
let s1 = String::from("hello");   // s1 拥有堆上的 "hello"
let s2 = s1;                      // 所有权从 s1 移动（move）到 s2
// println!("{s1}");              // ❌ E0382: borrow of moved value: `s1`
println!("{s2}");                 // ✅ s2 是新主人
```

为什么默认是移动？看 `String` 在内存里的结构——它有三件套：栈上的指针 + 长度 + 容量，指针指向堆上的字符数据：

```text
s1（栈）                    堆
┌─────┬────┬─────┐
│ ptr │ len│ cap │──→ "hello"
└─────┴────┴─────┘

如果 s2 = s1 是「复制三件套」→ 两个指针指向同一块堆内存
→ 作用域结束时 drop 两次 → 双重释放（C++ 经典事故）
Rust 的答案：与其复制指针，不如把所有权整个转给 s2，s1 直接作废
```

对比之下，**真正栈上的小值是复制的**（实现了 Copy trait 的类型）：整数、浮点、布尔、字符以及全由 Copy 类型组成的元组——`let x = 5; let y = x;` 之后 x 照样能用，因为复制一个整数就是 memcpy 几个字节，没有堆内存需要仲裁。

需要保留原变量时用 `.clone()` 显式深拷贝——Rust 把「复制有成本」变成你亲手写出的信号：

```rust
let s1 = String::from("hello");
let s2 = s1.clone();          // 显式深拷贝：堆内存真的复制了一份
println!("{s1} {s2}");        // ✅ 都能用
```

**借用：不夺走所有权，只借使用权**。函数传参如果都发生移动，代码就没法写了——每次传参后原变量都不能用。所以 Rust 提供「引用」：

```rust
fn length(s: &String) -> usize {   // 借用：s 只是 s1 的「alias」
    s.len()                         // 用它，不拥有它
}

fn main() {
    let s1 = String::from("hello");
    let n = length(&s1);            // &s1：把引用借给函数
    println!("{s1} 长度 {n}");       // ✅ s1 所有权没动，依然可用
}
```

借用规则只有一条核心约束，却值一整节：**同一时刻，要么有任意多个不可变引用（`&T`），要么只有一个可变引用（`&mut T`）——不可变引用存在期间，不能同时存在可变引用，也不能改动原值本身。**

```rust
let mut s = String::from("hello");

let r1 = &s;
let r2 = &s;        // ✅ 多个只读借用，随便借
println!("{r1} {r2}");

let r3 = &mut s;    // ✅ 只读借用用完了（生命周期结束），现在可以借可变的
r3.push_str(" world");

// let r1 = &s; let r4 = &mut s; println!("{r1} {r4}");
// ❌ E0502：只读借用还活着的时候又借可变借用 → 数据竞争的可能被编译器掐灭
```

为什么这么严？想想并发场景：一个线程在读数据，另一个线程同时在写——读到「写了一半」的数据就是数据竞争。其他语言靠运行时锁或事后调试发现，Rust 在编译期直接拒绝。**借用检查器（borrow checker）不是在刁难你，是在替你挡住一整类 bug**。

**&str 与 String：两个「字符串」到底什么关系**。新手最大的困惑点，一次说清：

```rust
let s: String = String::from("hello");   // String：拥有所有权的字符串（堆内存，可增长）
let r: &str = "hello";                   // &str：字符串切片——对一段字符串数据的「借用/视图」

// 关系：&str 是「借用」，String 是「所有者」
let s2 = String::from("world");
let slice: &str = &s2[0..3];             // 从 String 借出一个切片视图 "wor"

// 实战准则：
// 函数参数尽量收 &str（能同时接 String 和字面量，最灵活）
fn greet(name: &str) {
    println!("你好，{name}");
}
greet("张三");                            // 字面量本来就是 &str
greet(&s2);                               // String 可以 & 解引用成 &str 自动适配
```

直觉类比：`String` 是「你自己买的书」，`&str` 是「从别人那借来翻阅的那本书」——借来的书不能撕页（不可变借用），也不能别人翻的时候你撕（借用规则）。

**报错阅读训练：三大高频错误码**。和所有权相关的报错会伴随你第一周，认识它们就不慌：

```text
E0382  borrow of moved value: `x`     → x 的所有权已经移动走了。修法：用 .clone() 保留副本，
                                        或把函数参数改成借用 &T
E0502  cannot borrow `x` as mutable   → 只读借用还活着。修法：缩短借用范围（把借用放进
        because it is also borrowed      更小的 {} 块），或调整使用顺序
E0596  cannot borrow `x` as mutable   → 对不可变变量借了可变引用。修法：变量声明加 mut
        as `x` is not declared as mutable
```

**NLL（非词法作用域生命周期）**：借用「活着」不再按代码块算，而是按「最后一次使用」算——`let r1 = &s; println!("{r1}");` 之后借用就结束了，后面马上 `&mut s` 是合法的。这就是上面代码里注释标注「生命周期结束」的含义。所以报错时先想：这个借用**最后一次用在哪里**？

## 跟做主线：亲眼看移动与借用

```rust
// src/main.rs —— 三段实验，每段解除注释单独跑
fn take_ownership(s: String) {
    println!("函数拿到了：{s}");
}   // s 在这里离开作用域 → 堆内存被释放；外面的 s1 已失效

fn borrow_it(s: &String) {
    println!("只借用：{s}");
}   // s 只是引用，离开作用域什么都不释放

fn try_change(s: &mut String) {
    s.push_str("，追加了一句");
}

fn main() {
    // 实验 1：移动
    let s1 = String::from("我的数据");
    take_ownership(s1);
    // println!("{s1}");            // 取消注释 → E0382，亲手读一遍报错

    // 实验 2：借用
    let s2 = String::from("我的数据");
    borrow_it(&s2);
    println!("{s2}");               // ✅ 依然可用

    // 实验 3：可变借用
    let mut s3 = String::from("我的数据");
    try_change(&mut s3);
    println!("{s3}");
}
```

跑通三段实验后再来一个综合小推理：下面代码为什么错、最小改动怎么修？

```rust
let mut scores = vec![90, 85, 70];
let first = &scores[0];          // 只读借用进来了
scores.push(60);                 // ❌ E0502：push 可能扩容导致堆内存重分配，
println!("{first}");             //    first 这个「指针」会指向失效内存——编译器直接拒绝
```

最小修法：**先 println 再 push**（调整使用顺序），或先取出 `let first = scores[0];`（整数是 Copy，直接复制值不借用引用）。体会一下：报错不是「push 和借用语法冲突」，而是编译器看穿了「重分配会让引用悬空」这条你都没意识到的链路。

## 常见坑

1. **坑 1：以为 `&` 和 `&mut` 是「语法装饰」**。它们是内存安全的核心契约：`&mut` 承诺「我是当前唯一写者」。随手乱借可变引用编译不过，这正是保护在工作。
2. **坑 2：字符串拼接写出 E0502**。`let r = &s; s.push_str("x"); println!("{r}");` 报错——push 前借用已失效吗？注意 println 里 r 才是最后一次使用，push 时它还活着。修法：先 println，或把 push 放进单独语句块。
3. **坑 3：函数参数一律 String**。`fn f(s: String)` 逼调用方交出所有权或 clone——参数类型用 `&str`，调用方零成本适配（String 和字面量都能传）。
4. **坑 4：把 clone 当万能解药**。新手期用 clone 绕过借用检查可以理解，但要养成习惯：每次 clone 前问一句「这里真的需要复制堆内存吗」，频繁大字符串 clone 是性能问题（呼应性能章节的测量意识）。
5. **坑 5：整数以为也要 clone**。`i32/u64/f64` 等基本类型是 Copy 的，赋值传参自动复制，`.clone()` 是多余的——能 Copy 的类型写 clone 只是噪音。
6. **坑 6：误以为所有权 = 引用计数**。所有权是**编译期**的唯一性检查，运行时零开销；`Rc<T>`（引用计数）是另一套机制，留给多所有者场景——先用好单所有者的默认世界。

## 小练习

1. 跑通主线三段实验，并亲手触发 E0382、E0502、E0596 各一次，截图记录编译器的 help 提示。
2. 写函数 `fn longest(a: &str, b: &str) -> &str` 返回较长的那个（提示：比较 `a.len()` 与 `b.len()`，返回时可能返回 a 也可能返回 b——先跑通，体会借用参数与返回引用的配合）。
3. 修一段「先借用后 push」的报错代码，要求给出两种修法（调整顺序 / 先取值）并说明各自适用场景。
4. 写函数 `fn count_char(s: &str, c: char) -> usize` 统计字符出现次数（提示：`s.chars().filter(|x| *x == c).count()`），并用 `&String` 与字面量两种实参各调用一次，验证 `&str` 参数的通用性。
5. 思考题：借用规则「多个读者或一个写者」和数据库的读写锁高度相似——为什么这个规则放编译期比放运行时（锁）更划算？分别从性能和「遗漏加锁」两个角度想。
