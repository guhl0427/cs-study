---
id: l-perf-metrics
slug: perf-metrics
title: 测量先行：Core Web Vitals 与性能面板
difficulty: 3
estMinutes: 80
tags: [前端, 性能, 测量]
summary: LCP/INP/CLS 三大指标各自测什么、DevTools Performance 面板怎么读火焰图、Lighthouse 与真实用户数据（RUM）的区别——性能优化的一切从「测得准」开始。
updated: 2026-11-29
resources:
  - id: r-webvitals
    title: web.dev · Core Web Vitals（中文）
    url: https://web.dev/articles/vitals?hl=zh-cn
    type: doc
    difficulty: 2
    note: 三大指标的官方定义与阈值，本篇的权威出处。
  - id: r-pagespeed
    title: PageSpeed Insights
    url: https://pagespeed.web.dev/
    type: tool
    difficulty: 1
    note: 输入 URL 即得实验室数据 + 真实用户数据——测线上站的第一站。
---

> 一句话定义：性能优化的第一戒律是**测量先行**——Core Web Vitals 三指标（加载/交互/稳定）告诉你「什么算慢」，Performance 面板的火焰图告诉你「慢在哪」；没有测量就动手优化 = 闭眼开枪。

## 概念讲解

**Core Web Vitals：三个指标三句话**。Google 把「好网站」定义成三个可测量的指标，每个指标对应一个用户痛点：

```text
LCP（Largest Contentful Paint）  加载有多快？
   视口内最大元素（主图/大标题）渲染完成的时间
   好 ≤ 2.5s   需改进 ≤ 4s   差 > 4s
   → 用户视角：「我等到页面像样用了多久」——白屏/转圈的主观感受量化

INP（Interaction to Next Paint）  交互有多顺？（2024 年替代 FID）
   一次交互（点击/键盘）到下一帧渲染的延迟，取全页交互的最差 98% 分位
   好 ≤ 200ms
   → 用户视角：「点下去到有反应多久」——卡顿的量化

CLS（Cumulative Layout Shift）   稳定吗？
   页面元素意外移动的累计分数
   好 ≤ 0.1
   → 用户视角：「我要点的按钮怎么跑了」——布局抖动（广告/图片无尺寸）的量化
```

三个指标各测一个维度、各有阈值——记住对应关系比记数字更重要：**LCP 管加载、INP 管交互、CLS 管稳定**。优化的优先级判断也由此而来：哪项超标修哪项，不做「没测量就优化」的无用功。

**实验室数据 vs 真实用户数据**。同一个指标有两种来源，各有盲区：

```text
实验室（Lab）：Lighthouse、DevTools——受控环境模拟测
  ✅ 可复现、可定位（能看火焰图、逐帧分析）
  ❌ 你测的是你的网速/设备，不是用户的

真实用户（RUM，Real User Monitoring）：PageSpeed 的「实际性能」区块、自埋点上报
  ✅ 反映真实分布（不同设备/网络/地区）
  ❌ 只有数字没有现场（慢在哪要靠实验室回看）

纪律：线上看 RUM 定「有没有问题」，实验室定位「问题在哪」——两个都要做。
```

**Performance 面板：火焰图入门**。DevTools 的 Performance 面板是定位「慢在哪」的主武器。录制一次页面加载/交互，核心看三行：

```text
① 顶部时间轴：FPS 轨道（掉帧=绿条变红/灰）+ 截图条（肉眼对照每一帧）
② Network 行：请求瀑布图——LCP 资源何时开始请求、何时完成
③ Main 火焰图：主线程任务堆叠——每个块的宽度=耗时，高度=调用栈深度
   红角标块 = 长任务（>50ms），INP 元凶基本都在这
```

火焰图读法三步：**找最宽的块**（耗时大户）→ **看它的名字**（函数名告诉你谁的责任）→ **看右侧 Bottom-Up**（聚合出「谁占总时间最多」）。先跑一次为主线任务（跟做）再回来看这段，理解顺序别反。

**LCP 的资源归因**。优化 LCP 前先回答「LCP 元素是哪个、它的瓶颈在哪段」——Performance 面板会标注 LCP 事件，时间拆成四段：

```text
LCP 总时长 = TTFB（服务器响应）+ 资源发现延迟（谁告诉浏览器要这张图？）
           + 资源加载时长（下载）+ 元素渲染延迟（主线程忙没空画）
优化归因表：
  TTFB 长        → 服务端/CDN 问题（呼应 HTTP 缓存篇）
  资源发现晚     → preload 关键资源、不要用 JS 动态注入 LCP 图
  下载慢         → 图片格式/压缩/尺寸适配（资源篇）
  渲染延迟       → 主线程被 JS 堵（渲染篇的长任务）
```

四段归因让「LCP 3.8s 怎么优化」从模糊焦虑变成具体清单——**性能优化的每个动作都应该指向某一段的缩短**。

**测量代码：PerformanceObserver 埋点**。理解指标定义后，用标准 API 自己观测（也是自建 RUM 的地基）：

```js
// 观测 LCP：浏览器标记「当前最大内容元素」的更新
new PerformanceObserver((list) => {
  const entries = list.getEntries();
  const last = entries[entries.length - 1];
  console.log('LCP:', last.startTime, '元素:', last.element?.tagName);
}).observe({ type: 'largest-contentful-paint', buffered: true });

// 观测长任务（INP 的嫌疑人名单）
new PerformanceObserver((list) => {
  for (const e of list.getEntries()) {
    if (e.duration > 50) console.warn('长任务:', Math.round(e.duration), 'ms');
  }
}).observe({ type: 'longtask', buffered: true });

// 观测布局抖动（CLS 的来源追捕）
new PerformanceObserver((list) => {
  for (const e of list.getEntries()) {
    if (!e.hadRecentInput) console.log('布局抖动:', e.value, '来源:', e.sources?.[0]?.node);
  }
}).observe({ type: 'layout-shift', buffered: true });
```

在控制台跑一遍，你会看到指标从「名词」变成「带着元素名和时间戳的具体事件」——这就是测量的力量：**性能问题一旦被观测，就解决了一半**。

## 跟做主线：给一个「慢站」做全身体检

建一个故意做慢的测试页（超时 JS、无尺寸图片、阻塞脚本齐全），完整走一遍体检流程：

```html
<!-- slow-page.html —— 故意集齐三类问题 -->
<!doctype html><html lang="zh-CN"><head>
<script src="https://slow-cdn.example.com/heavy.js"></script><!-- 阻塞渲染的第三方脚本 -->
</head><body>
  <h1>体检对象</h1>
  <img src="hero.jpg"><!-- 无宽高 → CLS 来源；无懒加载/格式优化 → LCP 下载慢 -->
  <button onclick="for(let i=0;i<3e7;i++)Math.sqrt(i)">重计算按钮</button><!-- 长任务 → INP 恶化 -->
</body></html>
```

```text
体检流程（每步记录数据）：
1. DevTools → Performance → 重新录制加载 → 记录 LCP 四段归因（谁占大头？）
2. 控制台跑三个 PerformanceObserver → 记录长任务清单与抖动来源
3. Lighthouse（移动端模拟）→ 记录三大指标 + 优化建议清单
4. Performance 面板火焰图 → 找出最宽的块，Bottom-Up 确认责任函数
5. Network 面板按「Waterfall」排序 → 找阻塞渲染的脚本与未压缩资源

体检报告模板（写完这份才允许动手优化）：
  LCP: ___s（归因：TTFB__/发现__/下载__/渲染__）
  INP: ___ms（元凶长任务：___函数，___ms）
  CLS: ___（来源：___元素，缺 width/height？）
  阻塞渲染资源：___
  优化动作清单（按收益排序）：1.___  2.___  3.___
```

体检完不急着修——下一篇起才逐项开药。但你现在已经有性能工程师的基本盘：**知道问题长什么样、知道去哪测量、知道怎么归因**。

**web-vitals 库：把指标变成可上报的数据**。PerformanceObserver 的手写版适合学习，生产上报用 Google 官方的 web-vitals 库——它处理了边界情况（分位统计、buffered 补录、跨指标一致性）：

```js
import { onLCP, onINP, onCLS } from 'web-vitals';

onLCP(sendMetric);      // LCP 定格时回调（页面交互后仍可能更新）
onINP(sendMetric);      // 交互后回调
onCLS(sendMetric);      // 抖动累计变化时回调

function sendMetric(metric) {
  // 上报给你的监控服务（示例：navigator.sendBeacon 不阻塞卸载）
  navigator.sendBeacon('/api/rum', JSON.stringify({
    name: metric.name,          // 'LCP' / 'INP' / 'CLS'
    value: metric.value,        // 毫秒或分数
    id: metric.id,              // 该次页面加载的唯一标识
    rating: metric.rating,      // 'good' / 'needs-improvement' / 'poor'
    url: location.pathname,
  }));
}
// 上报后你就有自己的 RUM 系统：按 url 聚合 p75、按 rating 监控劣化——
// PageSpeed 只能看公开站点，自己的库自己埋点才能看「每个路由的健康度」
```

**Lighthouse 审计项的分类解读**。跑完 Lighthouse 除了分数还有一堆「Opportunities/Diagnostics」，按可行动性分三类对待：

```text
Opportunities（有明确收益预估）：如「启用文本压缩可省 120KB」——照做，每条都有量化收益
Diagnostics（诊断提示）：如「避免 CSS @import」「图片未延迟加载」——是线索不是结论，
                        结合火焰图确认真的构成瓶颈再修
Passed audits（已通过项）：不用管，但值得扫一眼理解「为什么它们算通过」——反向学习阈值
```

纪律：Opportunities 全修，Diagnostics 按证据取舍——Lighthouse 的启发式有时会误报（比如对 SVG 背景图的「未优化」提示），**任何动作都要回到自己的测量验证**。

## 常见坑

1. **坑 1：本地「感觉很快」就上线**。开发机的缓存、新设备、内网带宽全是幻觉——用 Lighthouse 移动端模拟（慢 4G + 低端机）测过再下结论。
2. **坑 2：只看均不看分位**。平均值掩盖长尾——RUM 看 p75/p98 分位（Core Web Vitals 的官方口径），长尾用户才是流失来源。
3. **坑 3：优化完不回测**。改完必复测同一环境同一路径，记录前后数据——没有对照的「优化」只是改动。
4. **坑 4：盯着过时指标**。FID 已被 INP 替代（2024-03 起）——学指标认准现行 Core Web Vitals，面试聊 FID 要能说出它为何被替代（只测首个交互、不看整页交互质量）。
5. **坑 5：Lighthouse 分数当唯一目标**。它是启发式（有权重、有宽容度），分数 95 与真实体验可能背离——分数是体检摘要，火焰图才是病历。
6. **坑 6：测 LCP 用了无痕窗口的冷缓存就想当然**。不同缓存状态差异巨大——明确每次测量的缓存条件（首次访问/回访），报告里注明。
8. **坑 8：只测首页**。性能问题常在「长列表页/详情页」——核心路径的每个页面型都要进体检清单，不能首页绿了就全站安心。
7. **坑 7：INP 指标事后测不到**。INP 是「整页交互的统计」——录制中途打开面板会漏前面的交互，长会话场景靠 RUM（web-vitals 库）而不是手动录制。

## 小练习

1. 跑通「慢站体检」主线，完成五步体检报告；然后逐项修复（移除阻塞脚本/图片加尺寸/拆长任务），记录修复前后三指标对比。
2. 用 PerformanceObserver 给自己项目（或任意线上站）埋点，在控制台观察 LCP 元素与长任务清单——体验「指标带元素定位」的观测方式。
3. 对比实验：同一页面分别用 Lighthouse 桌面/移动端模拟、开发者工具「Performance」录制、真实手机访问三种方式测 LCP——记录三组数据并解释差异来源。
4. 找一个你常用的网站跑 PageSpeed，读「实际性能」区块的 p75 数据与「诊断」建议，写 3 条你会在该项目里优先做的优化。
5. 思考题：为什么 CLS 要排除 hadRecentInput 的抖动？从「指标要反映用户真实困扰」的角度，解释 INP 取「最差 98% 分位」而不是平均值的道理。
