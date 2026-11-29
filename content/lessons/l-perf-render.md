---
id: l-perf-render
slug: perf-render
title: 渲染与交互：长任务、重排与虚拟列表
difficulty: 3
estMinutes: 90
tags: [前端, 性能, 渲染]
summary: 浏览器渲染管线（style→layout→paint→composite）、重排重绘的代价、长任务拆分与 rAF 节流、万行列表的虚拟滚动——INP 的优化全部发生在这里。
updated: 2026-11-29
resources:
  - id: r-rendering
    title: web.dev · Rendering performance
    url: https://web.dev/learn/performance?hl=zh-cn
    type: doc
    difficulty: 3
    note: 渲染管线的官方讲解；「stick to compositor-only properties」一节与本篇对应。
  - id: r-inp-opt
    title: web.dev · Optimize INP
    url: https://web.dev/articles/inp?hl=zh-cn
    type: doc
    difficulty: 3
    note: INP 优化正篇——长任务拆分、yield 技巧的官方出处。
---

> 一句话定义：交互卡顿的两大根源是**长任务**（一段 JS 堵住主线程超过 50ms）与**强制重排**（读写交错逼浏览器反复布局）——解法是拆任务让路（yield）、合并读写、只动合成属性、大列表虚拟化。

## 概念讲解

**渲染管线：浏览器画一帧的流水线**。理解代价从哪来，先看画一帧要经过什么：

```text
JS 运行 → Style（计算样式）→ Layout（布局：算几何位置）→ Paint（填充像素）
       → Composite（合成图层，GPU 完成）

一帧预算：16.6ms（60Hz）。任何一步超时 → 掉帧 → 用户感知卡顿。
各步代价悬殊：Layout 最贵（牵一发动全身），Composite 最便宜（GPU 上平移图层）。
```

**触发哪种路径，决定了代码的渲染代价**——这是渲染优化的核心坐标系：

```text
只触发 Composite（最便宜）：transform、opacity —— 不碰布局不重画
触发 Paint：color、background-color、box-shadow —— 重画但不重排
触发 Layout（最贵）：width/height/top/left/margin + 读写几何属性 —— 全管线重来
```

经典优化案例：**动画用 transform 而不是 left/top**——

```css
/* 反例：每帧触发 Layout，动画期间全管线连转 */
.slide { animation: move 1s; }
@keyframes move { to { left: 300px; } }
/* 正解：只走合成层，GPU 平移，主线程空闲 */
@keyframes move { to { transform: translateX(300px); } }
```

**事件处理的两个习惯**。渲染优化的入口在事件绑定，两个一分钟的 habit 收益持续：

```js
// 1. 被动监听：告诉浏览器「我不会在 scroll 里 preventDefault」→ 滚动不被 JS 阻塞
window.addEventListener('scroll', onScroll, { passive: true });

// 2. rAF 合帧：一帧内的多次事件回调合并成一次处理
let ticking = false;
window.addEventListener('scroll', () => {
  if (ticking) return;            // 本帧已排队 → 丢弃
  ticking = true;
  requestAnimationFrame(() => {   // 下一帧渲染前统一处理
    updateUI();
    ticking = false;
  });
});
```

**强制同步布局（Layout Thrashing）**。最隐蔽的性能杀手：**读几何属性会强制浏览器 flush 布局**——读写交错时每次读都要重新计算一遍：

```js
// 反例：n 个元素 = n 次强制布局（读写交错，每次读都要 flush）
items.forEach((el) => {
  const h = el.offsetHeight;      // 读（强制 flush 布局）
  el.style.height = h + 10 + 'px'; // 写（使布局失效）
});

// 正解：先全部读完，再全部写——读写分批
const heights = items.map((el) => el.offsetHeight);   // 批量读（只 flush 一次）
items.forEach((el, i) => { el.style.height = heights[i] + 10 + 'px'; });  // 批量写
```

DevTools 里它的指纹：Performance 录制里看到紫色的 Layout 条密集重复（每帧都 Layout）。写框架代码时这个坑常见于「循环里读 offsetWidth 决定样式」——**测量代码里看到「交替的 Read/Write」就是它**。

**长任务：主线程的堵车**。主线程一次只能跑一个任务，任务超 50ms 就是长任务（测量篇的 PerformanceObserver 已能抓到）。解法不是「写更快的 JS」（先 profiling 确认），而是**让路（yield）**：

```js
// 反例：300ms 的巨型任务，期间任何点击都无响应
function heavyWork() {
  for (let i = 0; i < 50000; i++) process(item[i]);
}

// 正解 1：scheduler.yield —— 让出主线程，插队恢复（现代标准 API）
async function heavyWork() {
  for (let i = 0; i < 50; i++) {
    processChunk(i);                       // 每块 <50ms
    await scheduler.yield();               // 让路：排队的输入事件先处理
  }
}

// 正解 2：setTimeout 分片（兼容兜底）——注意消息队列要重新排队
async function heavyWorkFallback() {
  for (let i = 0; i < 50; i++) {
    processChunk(i);
    await new Promise((r) => setTimeout(r, 0));
  }
}

// 按需处理：交互相关的计算放到空闲时段
requestIdleCallback(() => prefetchNextPage());   // 空闲时做，不抢交互
```

yield 的收益用测量说话：拆分后 Performance 面板的 300ms 大块变成 50 个小碎块，碎块之间能插入输入处理——INP 从 400ms 降到 100ms 以内是常见结果。

**万行列表：虚拟滚动**。DOM 数量本身也是代价（上千节点后 Style/Layout 全线变慢）——「渲染 1 万行」的正解是**只渲染视口内 + 缓冲区**的行：

```js
// 虚拟滚动最小原理版（真实实现推荐 vue-virtual-scroller / react-window）
const ROW_H = 40;                                 // 行高固定（简化假设）
const container = document.getElementById('list'); // 滚动容器，视口高 600px

function renderVisible(scrollTop) {
  const start = Math.max(0, Math.floor(scrollTop / ROW_H) - 5);   // 上缓冲 5 行
  const end = Math.min(TOTAL, start + Math.ceil(600 / ROW_H) + 10); // 视口行 + 下缓冲
  container.style.height = TOTAL * ROW_H + 'px';  // 撑起总高度保持滚动条真实
  list.innerHTML = rows.slice(start, end).map(rowHTML).join('');
}
container.addEventListener('scroll', () => renderVisible(container.scrollTop));
// 1 万行数据：DOM 里永远只有 ~30 行——Style/Layout 的输入规模恒定
```

虚拟化把「DOM 规模」与「数据规模」解耦——这是所有大数据量前端列表（聊天记录、表格、日志查看器）的通用架构。配合分页/增量渲染（先渲染 50 行，滚动到底再加载），大多数「列表卡」都能根治。

## 跟做主线：三个卡顿现场逐一修复

```html
<!-- jank-demo.html：三个标签页，每个一个卡顿现场 -->
<body>
  <button id="b1">现场1：动画掉帧</button>   <!-- left 动画 → transform 修复 -->
  <button id="b2">现场2：点击无响应</button> <!-- 巨型任务 → yield 修复 -->
  <div id="b3">现场3：万行列表滚动卡顿</div> <!-- 全量渲染 → 虚拟化修复 -->
</body>
```

```js
// 现场 1 修复：动画改 transform（Performance 面板对比：Layout 条消失）
// 现场 2 修复：把 3e7 次循环拆成 30 块 + scheduler.yield（INP 从 >400ms → <100ms）
// 现场 3 修复：虚拟滚动（上面代码，观察 DOM 元素数恒定 ~30 个）

// 验证手段统一用 Performance 面板：
// 修复前录制 → 记录掉帧/长任务/Layout 次数 → 修复 → 同操作重录 → 对比
```

三个现场的修复全部有「面板证据」：动画修复看 Layout 轨道、yield 修复看长任务块、虚拟化看 DOM 数量与 Elements 面板。**修完必复测，数据必须落在报告里**——性能工程的闭环。

**Web Worker：CPU 密集任务的终极出路**。yield 拆分解决「偶尔的长任务」；持续的 CPU 密集工作（大 JSON 解析、图片处理、复杂计算）应该整体挪出主线程——Worker 是独立线程，有自己的事件循环：

```js
// main.js：主线程把重活派给 Worker（完全不阻塞 UI）
const worker = new Worker(new URL('./heavy.worker.js', import.meta.url), { type: 'module' });
worker.postMessage({ type: 'parse', payload: bigJsonText });

worker.onmessage = (e) => renderResult(e.data);        // 结果回主线程渲染
// 主线程全程可交互——INP 完全不受影响

// heavy.worker.js：Worker 线程（不能碰 DOM，纯计算天堂）
self.onmessage = (e) => {
  if (e.data.type === 'parse') {
    const result = expensiveParse(e.data.payload);
    self.postMessage({ type: 'parsed', payload: result });
  }
};
```

```text
Worker 的适用判断：
  ✓ >50ms 的持续计算：大文件解析/加密/图像处理/数据聚合
  ✗ 短平快的小计算：创建 Worker 的开销（毫秒级）比任务本身还贵——yield 就够
  约束：不能访问 DOM/window；与主线程靠消息传递（对象要结构化克隆，大对象有拷贝成本）
框架场景：Vite 原生支持 ?worker 导入；React/Vue 里封装成 useWorker hook 的模式很成熟
```

主线程/Worker 的分工哲学：**主线程只做「编排与渲染」，重计算全部下放**——这与后端 Node 课「CPU 密集挪 Worker Threads」是同一条架构定律的浏览器版。

## 常见坑

1. **坑 1：盲目「优化 JS」不先看火焰图**。真正的瓶颈可能是样式复杂度（Style 阶段）或强制重排——先 Performance 定位，再改代码。
2. **坑 2：读写几何交错不自知**。offsetWidth/getBoundingClientRect 读一次 flush 一次——循环内的几何读是 Layout Thrashing 高发区，批量读写分离。
3. **坑 3：用防抖/节流解决一切卡顿**。它们只降低触发频率，单次处理本身的耗时不变——长任务要 yield 拆分，重排要合并读写，工具要按病因选。
4. **坑 4：transform 动画忘了 will-change 的滥用**。will-change 会提前创建合成层（占内存），只给确实频繁动画的元素用，动画完就移除——全局乱加是内存反优化。
5. **坑 5：虚拟滚动实现不处理行高不固定**。本篇简化版假设固定行高；真实动态行高要「预估 + 实测校正」（react-window 的 dynamic size 方案）——直接抄固定行高版本到动态列表会滚动跳变。
6. **坑 6：innerHTML 全量重渲染当更新手段**。每次更新销毁重建整个列表 = Style/Layout 从头来——用 key 复用节点（框架 diff 已帮你做）或增量 append。
7. **坑 7：content-visibility 用在频繁滚动区域**。`content-visibility: auto` 跳过屏外渲染（新 CSS 武器，虚拟列表的轻量替代），但滚动过程中的「突然布局」会抖动——给容器配 contain-intrinsic-size 预估高度，或长列表直接上虚拟滚动。

## 小练习

1. 跑通三个卡顿现场主线，每个现场记录「修复前/修复后」的面板证据（掉帧数、长任务时长、DOM 节点数）。
2. 用代码制造一次 Layout Thrashing（100 个元素读写交错），Performance 面板截图紫色 Layout 密集条，然后改成批量读写对比——记录两种写法的总耗时。
3. 实现「滚动跟随的进度条」两版：一版在 scroll 事件里直接读写 offsetTop，一版用 requestAnimationFrame 合并到帧——对比掉帧数。
4. 给万行虚拟列表加「动态行高」支持：用预估高度渲染，行挂载后回写真实高度修正累计偏移（提示：偏移表 + 二分查找，呼应 DSA 课）。
5. 思考题：为什么 50ms 被定为长任务阈值？从「人类感知 100ms 内的响应是即时的」出发，推导这个数字的来源。
6. Worker 实验：把重计算按钮的逻辑挪进 Web Worker（Vite 的 ?worker 导入），对比「yield 版」与「Worker 版」的 INP 与主线程空闲度——总结两种方案的适用分界。
