---
id: l-perf-loading
slug: perf-loading
title: 资源加载优化：图片、字体与关键请求
difficulty: 3
estMinutes: 85
tags: [前端, 性能, 加载]
summary: 图片三件套（格式/尺寸/懒加载）、字体阻塞的解法、preload/prefetch/priority hints 的分工——LCP 的下载段与发现段，全部在这篇里缩短。
updated: 2026-11-29
resources:
  - id: r-webdev-fast
    title: web.dev · Fast loading（中文）
    url: https://web.dev/learn/performance?hl=zh-cn
    type: doc
    difficulty: 2
    note: 「Learn Performance」课程级资料，图片与字体章节与本篇对应。
  - id: r-squoosh
    title: Squoosh（Google 图片压缩工具）
    url: https://squoosh.app/
    type: tool
    difficulty: 1
    note: 浏览器里直观对比 WebP/AVIF 压缩效果——本篇格式实验用它。
---

> 一句话定义：资源优化三板斧——**图片**（现代格式+响应式尺寸+懒加载，通常占页面体积一半以上）、**字体**（防阻塞+swap 策略）、**优先级**（preload 关键资源、prefetch 未来资源）——三板斧全落在 LCP 的「发现」与「下载」两段。

## 概念讲解

**图片：页面体积的头号大户**。典型页面图片占字节数 40%~60%，优化收益最大、手段最标准：

```html
<!-- 1. 现代格式 + 兜底链：浏览器选第一个支持的 -->
<picture>
  <source type="image/avif" srcset="hero.avif">      <!-- AVIF：压缩率最高，新浏览器 -->
  <source type="image/webp" srcset="hero.webp">      <!-- WebP：次优，兼容面广 -->
  <img src="hero.jpg" alt="产品主图">                 <!-- 兜底 -->
</picture>

<!-- 2. 响应式尺寸：小屏不加载大图（按视口选文件） -->
<img src="hero-800.webp"
     srcset="hero-400.webp 400w, hero-800.webp 800w, hero-1600.webp 1600w"
     sizes="(max-width: 600px) 100vw, 50vw"          <!-- 告诉浏览器图会显示多宽 -->
     width="800" height="450"                        <!-- 尺寸声明：CLS 的防线！ -->
     alt="产品主图">

<!-- 3. 首屏外的图全部懒加载 -->
<img src="gallery-1.webp" loading="lazy" decoding="async" alt="画廊图 1">
```

三招的分工要分清：**格式**降字节（AVIF 比 JPEG 小 30~50%）、**响应式**降字节数量级（小屏不用 1600w 大图）、**懒加载**降首屏请求数。`width/height` 属性是 CLS 防线——浏览器据此预留空间，图片加载完不把下面的内容推下去（测量篇的 CLS 来源十有八九是它）。

别忘原图纪律：**上传时服务端/构建期就生成多尺寸+现代格式**，而不是指望浏览器拉原图再缩放——1MB 的原图缩成 50KB 显示，浪费的 950KB 依然是用户流量。

**字体：隐形的大杀器**。字体文件不小（中文动辄 MB 级），且默认「下载完才显示文字」——网络慢时文字闪没（FOIT）：

```css
@font-face {
  font-family: 'BrandFont';
  src: url('/fonts/brand.woff2') format('woff2');   /* 只用 woff2（压缩率最高的格式） */
  font-display: swap;                                /* 关键：先显示系统字体，字体到了再换 */
}
/* unicode-range 子集化：中文大字库按需切片 */
@font-face {
  font-family: 'CJK';
  src: url('/fonts/cjk-slice1.woff2') format('woff2');
  unicode-range: U+4E00-4FFF;   /* 只覆盖这段汉字——用到才下载对应切片 */
}
```

两个策略：**font-display: swap** 保证文字永远立即可见（牺牲几秒的字体一致性换取 LCP——LCP 元素若是文本，它直接受益）；**子集化/切片** 解决中文字库大的根本问题（全量中文 woff2 数 MB，切片后按需只拉几十 KB）。英文字体选子集工具（如 fontmin/pyftsubset）预生成。

**优先级提示：让浏览器「先干要紧事」**。浏览器默认按自己的启发式排队，但关键资源的提示能重排队列：

```html
<!-- preload：本页马上就要的资源——提前到解析早期就请求 -->
<link rel="preload" as="image" href="/hero.avif" fetchpriority="high">
<link rel="preload" as="font" href="/fonts/brand.woff2" type="font/woff2" crossorigin>

<!-- prefetch：下一页可能要的资源——空闲时偷偷下载 -->
<link rel="prefetch" href="/next-page-data.json">

<!-- 关键 CSS 内联 + 非关键 CSS 延迟 -->
<style>/* 首屏关键样式，几十行内联进 HTML */</style>
<link rel="stylesheet" href="/rest.css" media="print" onload="this.media='all'">
```

三个提示词的分工：**preload** = 本页必须（LCP 图、首屏字体——注意不要过度 preload，抢带宽反而拖慢一切）；**prefetch** = 预判下一页；**fetchpriority** = 同类资源的权重微调。判断标准一句话：**LCP 元素的资源，值得 preload + high**；其余照浏览器默认走。

**JS 的加载策略**。脚本加载方式影响阻塞与执行时机（渲染篇继续讲长任务，这里管「加载」）：

```html
<script src="app.js" defer></script>       <!-- 下载不阻塞解析，DOM 完成后按序执行 -->
<script src="analytics.js" async></script> <!-- 下载不阻塞，下载完立刻执行（顺序不保证）——第三方统计类 -->
<script type="module" src="app.mjs"></script>   <!-- module 默认 defer 语义 -->
```

`defer` 是大多数业务脚本的正解（保序且不阻塞）；`async` 适合与主流程无关的第三方脚本。**渲染阻塞的 <script src>（无属性）在现代开发里应该绝迹**——遇到就是遗留问题。

## 跟做主线：把「慢站体检」的资源项全部修掉

延续测量篇的 slow-page，这次专修资源段：

```html
<!-- 修复后的 fast-page.html -->
<!doctype html><html lang="zh-CN"><head>
  <link rel="preload" as="image" href="hero.avif" fetchpriority="high">
  <link rel="preload" as="font" href="/fonts/brand-slice.woff2" type="font/woff2" crossorigin>
  <style>h1{margin:0} img{display:block}</style>          <!-- 关键 CSS 内联 -->
  <link rel="stylesheet" href="rest.css" media="print" onload="this.media='all'">
  <script src="heavy.js" defer></script>                   <!-- 阻塞脚本 → defer -->
</head><body>
  <h1>修复版</h1>
  <picture>
    <source type="image/avif" srcset="hero.avif">
    <img src="hero.webp" srcset="hero-800.webp 800w, hero-1600.webp 1600w"
         sizes="(max-width: 600px) 100vw, 50vw"
         width="800" height="450" alt="产品主图" fetchpriority="high">
  </picture>
  <img src="gallery-1.webp" loading="lazy" width="400" height="300" alt="画廊图">
  <button onclick="requestIdleCallback(()=>heavyWork())">重计算按钮</button>
</body></html>
```

```text
验证清单（Performance + Network 面板逐项确认）：
□ hero.avif 出现在 Network 最早队列且 Priority=High（preload 生效）
□ LCP 时间对比修复前下降 ___%（四段归因里「下载/发现」段缩短）
□ CLS 降到 0 附近（width/height 预留生效）
□ heavy.js 不再阻塞首屏渲染（defer 后主线程首段空闲）
□ 画廊图在滚动到时才发起请求（lazy 生效）
□ Lighthouse 移动端三指标全部进入「好」区间
```

每项都对应一个修复动作——**优化动作与测量证据一一对应**，这是与「玄学调优」的本质区别。

**格式选择速查表**。三招里的「格式」一招展开成一张选型表（2026 年浏览器生态）：

```text
AVIF    压缩率最高（比 WebP 再省 20%）  编码慢（首图慎用） 支持面 ~95%+   首选
WebP    压缩率优于 JPEG 25~35%          全格式支持          支持面 ~98%    兜底主力
JPEG    老牌通用                        无透明通道          100%          最后兜底
SVG     矢量图标/插图                   无缩放模糊          100%          图标场景唯一解
PNG     需要无损/透明且 SVG 不适用时     文件大              100%          截图/带透明位图
选择顺序：矢量内容 → SVG；位图 → AVIF → WebP → JPEG 兜底链（picture 三段）
```

**图片 CDN 与动态缩放：把三招交给基础设施**。手工生成多尺寸多格式不可持续（每次上传新图都要跑脚本）——图片 CDN（阿里云 OSS 图片处理、Cloudflare Images、七牛等）把转换变成 URL 参数：

```html
<!-- 原图 URL + 处理参数 = 按需缩放/转格式（各厂商参数语法不同，思路一致） -->
<img src="https://cdn.example.com/hero.jpg?x-oss-process=image/resize,w_800/format,webp"
     srcset="https://cdn.example.com/hero.jpg?x-oss-process=image/resize,w_400 400w,
             https://cdn.example.com/hero.jpg?x-oss-process=image/resize,w_800 800w"
     sizes="(max-width: 600px) 100vw, 50vw"
     width="800" height="450" alt="产品主图">
```

```text
接入图片 CDN 后的收益链：
  上传侧只存原图 → 尺寸/格式全部按 URL 参数实时生成（带 CDN 缓存）
  新格式（AVIF）支持 = 厂商升级，零维护
  配合 CDN 缓存键（参数在 URL 里）天然 immutable——与缓存篇的矩阵直接对接
接入手册三问：支持哪些格式转换？尺寸参数的缓存策略？流量成本 vs 自建脚本？
```

**请求合并的边界：什么时候不要合并**。HTTP/2 时代「合并文件」的老经验要重新审视：

```text
HTTP/1.1 时代：请求是瓶颈 → 精灵图/合并 CSS/JS 是标准优化
HTTP/2 之后：多路复用让并行请求近乎免费 → 过度合并反而浪费
  （合并成 1MB 大包 → 缓存粒度变粗：改一行 CSS 用户重新下全量）

现代的合并边界：
  ✓ 按路由合并（分包粒度）——访问同路径的代码一包
  ✗ 跨路由大杂烩包——缓存失效粒度与加载灵活性双输
  ✓ 图片精灵只保留「大量小图标」场景（几十个 16px 图标）；单一图标用 SVG 内联
```

判断框架一句话：**合并的收益来自「减少请求数」，代价是「缓存粒度变粗」**——请求不再是瓶颈的今天，除非请求数到了几十上百的量级，优先保缓存粒度。

## 常见坑

1. **坑 1：preload 滥用**。什么都 preload 等于什么都不 preload——带宽被抢、关键资源反而排队。只 preload LCP 元素资源与首屏字体，每页 ≤3 个。
2. **坑 2：懒加载用在首屏图上**。`loading="lazy"` 加给 LCP 元素 = 主动拖慢 LCP（浏览器反而要等你）。规则：**首屏 eager + high，视口外 lazy**。
3. **坑 3：width/height 只写了 CSS 尺寸没写 HTML 属性**。浏览器在 HTML 解析期就要预计算宽高比——属性缺失时 CSS 无论如何都防不了 CLS。
4. **坑 4：中文字体全量引入**。数 MB 字体拖垮移动端——子集化（unicode-range 切片）或干脆接受系统字体栈。
5. **坑 5：AVIF/ WebP 转换只做了一次**。上传新内容后兜底图还在服务旧格式——格式转换必须进构建/上传管线（脚本自动化），不能靠一次性手工。
6. **坑 6：关键 CSS 内联了整个样式表**。内联本身不缓存（HTML 变则全变），50KB 的「关键 CSS」是新的性能债——内联严格限制在首屏必需的几十行。
7. **坑 7：图片 CDN 参数与缓存键打架**。URL 参数参与缓存键——同一张图用不同参数会缓存多份，参数组合要收敛成有限枚举（尺寸档位固定几个），避免缓存表爆炸。

## 小练习

1. 跑通修复主线，填写验证清单的空格数据；用 Squoosh 对比同一张图 JPEG/WebP/AVIF 的体积与肉眼画质。
2. 给图片写「三段归因」实验：分别只删 preload、只删 srcset、只删 width/height，观察三指标各自的变化——用数据确认每个修复的独立贡献。
3. 字体实验：引入一个 2MB 中文字体（无子集）测 LCP，然后用 unicode-range 切成 5 片再测，记录两版的首屏字节与 LCP 差异。
4. 用 Network 面板的 Priority 列观察「defer/async/preload/fetchpriority」四种加载方式的优先级差异，画一张优先级对照表。
5. 思考题：preload 与 HTTP 缓存（下一篇讲）的关系是什么？preload 的资源命中缓存时还值得 preload 吗？从「发现时间」与「下载时间」两段分别分析。
6. 图片 CDN 实验：给你的站点接入图片处理参数（或用 Squoosh 模拟），对比「原图直出」与「动态 800w + webp」的传输字节与 LCP——把数据记进优化笔记。
7. 合并边界实验：把项目的精灵图/合并 CSS 清单逐项过一遍，用「合并收益 vs 缓存粒度」框架给出每项「保留/拆开」的判断，输出一页审计结论。
