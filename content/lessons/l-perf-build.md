---
id: l-perf-build
slug: perf-build
title: 构建产物与缓存：Tree-shaking、分包与 HTTP 缓存
difficulty: 3
estMinutes: 85
tags: [前端, 性能, 构建, 缓存]
summary: bundle 体积从哪来（重复依赖/无用代码）、Vite 的产物分析与分包策略、HTTP 缓存三件套（强缓/协商缓/Service Worker）、CDN 的角色——发出去的每一字节都该有理由。
updated: 2026-11-29
resources:
  - id: r-vite-docs
    title: Vite 官方文档（构建优化章节）
    url: https://cn.vite.dev/guide/build.html
    type: doc
    difficulty: 2
    note: rollupOptions.manualChunks 与产物分析的官方说明。
  - id: r-http-caching
    title: web.dev · HTTP caching
    url: https://web.dev/articles/http-caching?hl=zh-cn
    type: doc
    difficulty: 2
    note: Cache-Control 各指令的权威讲解，本篇缓存矩阵的出处。
---

> 一句话定义：发出的字节 = 构建产物优化（tree-shaking 砍无用代码、分包控首屏）+ 缓存策略（强缓让「回头客」零下载、协商缓保证「更新能到」）+ CDN 把字节搬到用户门口——三层各管一段，组合起来才是完整的「传输效率」。

## 概念讲解

**Bundle 体积从哪来**。先诊断再开药——Vite 项目的体积三来源：

```bash
# 1. 产物分析：看到每个包的构成
pnpm add rollup-plugin-visualizer -D
# vite.config.ts 加 visualizer({ open: true }) → 构建后自动开可视化报告
# 报告里通常揪出：moment 全量 locale（300KB）、lodash 全量、重复图标库

# 2. 逐条验证「无用代码」怀疑
# lodash 全量 import → 按需
import _ from 'lodash'              // 打包整个 lodash（~70KB gz）
import debounce from 'lodash/debounce'   // 只打包这一个函数
// 日期库同理：dayjs（2KB）替代 moment（70KB+）是现代项目的默认选型

# 3. 查重复依赖（多个版本共存）
pnpm why <包名>                     # 谁引入的、被谁依赖——去重或换统一版本
```

**Tree-shaking 的前提条件**要心里有数：它靠 ESM 静态分析删除未引用导出——**有副作用的代码删不得**（polyfill、CSS-in-JS 全局样式）、CJS 包（module.exports）分析不动。看到「tree-shaking 失效」先查包的导出形态与 package.json 的 `sideEffects` 字段。

**分包：首屏只加载首屏要的**。单包（all-in-one）的问题是首屏背着全站代码；分包策略让「用到的才来」：

```js
// vite.config.ts —— 路由级分包（Vite/React/Vue 通用思路）
export default defineConfig({
  build: {
    rollupOptions: {
      output: {
        manualChunks: {
          vendor: ['vue', 'vue-router'],          // 框架层（缓存稳定，业务改动不动它）
          editor: ['monaco-editor'],              // 重型组件：进首页前的路由才加载
        },
      },
    },
  },
})
```

配合路由懒加载（框架路由的 lazy import），效果对照：

```text
单包：index.js 1.2MB → 首屏加载全部（即使只用到首页）
分包+懒加载：vendor.js 180KB + Home.js 30KB（首屏） + Admin.js 500KB（进后台才拉）
        —— 首屏字节从 1.2MB → 210KB，gzip 后 ~70KB
```

分包的判断标准：**按「访问路径」分而不是按「类型」分**——用户一次会话用到的合在一包（一次请求搞定），不同路径的重型代码各自成包（懒加载）。过度细分（几百个小 chunk）反而因请求开销变慢。

**HTTP 缓存：回头客的零下载**。缓存策略是传输效率的另一半——用对了，第二次访问几乎零流量：

```text
强缓存（不发请求，本地直接用）：
  Cache-Control: max-age=31536000, immutable     # 一年且永不变——给「内容指纹化」的资源
  产物名带 hash（app.a3f9c2.js）→ 内容变名字变 → 可以放心强缓一年

协商缓存（问一下服务器「变了吗」）：
  ETag: "abc123"                                 # 资源指纹
  请求带 If-None-Match → 未变回 304（不带 body）→ 已变回 200 + 新内容

缓存矩阵（生产标准配置）：
  index.html          no-cache                    # 每次协商：HTML 是入口，必须新鲜
  静态资源（带hash）   max-age=31536000, immutable # 一年强缓
  API 响应            no-store 或按业务 max-age   # 数据新鲜度看业务
```

理解这套机制的关键在「hash 文件名」：**内容不变名字不变（强缓命中）、内容变名字变（自动失效）**——构建工具的 hash 把「缓存多久」从人工决策变成数学保证。`no-cache` 不是「不缓存」，而是「缓存但每次协商」；`no-store` 才是真不存——三个词的语义边界要分清。

**CDN：字节的搬运工**。最后一段优化在「距离」：

```text
无 CDN：用户 →（3000km）→ 源站。每个字节跨越大半个地球。
有 CDN：源站 → 各地边缘节点（回源一次）→ 用户从最近的节点拿（几十 km）。
        静态资源（JS/CSS/图片/字体）是 CDN 的主战场——它们 immutable 可无限缓存。
配置要点：回源策略、缓存 TTL 与 Cache-Control 协同（CDN 遵守或覆盖）、
        版本发布后清缓存（purge）或靠 hash 名字自然失效。
```

**发版方案闭环**：hash 文件名 + immutable + index.html no-cache + CDN——用户回访零下载、发版秒级生效、CDN 无需手工清缓存。这一套是「构建产物与缓存」的终局答案，也解释了为什么构建工具都要给产物加 hash。

## 跟做主线：给 cs-study 做一次传输体检

用本项目（前端仓库）练手最有真实感：

```bash
# 1. 产物分析
pnpm build && pnpm exec vite preview     # 构建并预览
# vite.config.ts 临时挂 visualizer 看报告 → 记录 Top5 大块与占比

# 2. Network 面板体检（预览站点）
# Disble cache 勾/不勾各测一次：记录首次访问 vs 回访的总传输量
# 检查 Response Headers：gen/lessons 分片是否走协商缓存（304）

# 3. 缓存验证实验
# 刷新（F5）→ 观察 304 协商；Ctrl+F5 强刷 → 全量 200
# 把某 chunk 手工改名模拟发版 → html 协商到新引用 → 旧 chunk 缓存作废，新 chunk 全新下载

# 4. 优化清单落地（按体检结果执行 1~2 条）
# □ 按需引入某个全量 import 的库 → 记录 bundle 体积变化
# □ manualChunks 调整某个重型依赖的归属 → 记录首屏字节变化
```

体检结论写进你的项目 README 或优化笔记：**优化动作 → 测量证据 → 数据变化**三列对齐——再次强调这套记录习惯，它是性能工程师区别于「调参侠」的地方。

**依赖体积审计的日常化**。产物分析不是一次性的——依赖是会悄悄膨胀的（装新库/升级大版本），把审计变成定期动作：

```bash
# 每季度一次的「体积预算审计」：
pnpm build && ls -lS dist/assets/*.js | head -5     # 最大的 5 个 chunk
npx vite-bundle-visualizer                          # 或挂 visualizer 插件看构成
pnpm why <可疑包>                                   # 谁把它带进来的
# 依赖替代速查（常见「以小换大」）：
#   moment → dayjs（70KB → 2KB）        lodash 全量 → lodash-es 按需 / es-toolkit
#   axios → fetch 封装（视项目）         moment/locale → dayjs 按需 locale
```

**构建期的一次性优化项**。下面这些配置一次配好长期受益（改 vite.config.ts）：

```js
build: {
  target: 'es2020',                    // 放弃 ES5 兼容：语法降级产物更小
  cssCodeSplit: true,                  // CSS 按路由切分
  reportCompressedSize: false,         // 关闭 gzip 报告（加快构建，压缩率由 size-limit 把关）
}
resolve: {
  dedupe: ['vue', 'react'],            // 强制去重：多个版本共存时统一（重复依赖是体积黑洞）
}
optimizeDeps: {
  include: ['lodash-es', 'axios'],     // 预打包：开发期冷启动提速
}
```

**体积预算：给构建加一道硬门**。优化后的体积要防回弹——CI 里加预算检查，超标即失败：

```jsonc
// package.json 的 bundlesize 类工具（如 size-limit）配置示例
"size-limit": [
  { "path": "dist/assets/index-*.js", "limit": "200 KB", "gzip": true },
  { "path": "dist/assets/**", "limit": "1 MB", "gzip": true }
]
// CI 步骤：pnpm size-limit —— 超预算构建红灯，性能劣化在合并前被拦
```

体积预算与 CI 质量门（Docker 课）的思想完全一致：**任何「会随时间劣化的质量属性」都需要自动化的守门人**——性能、安全、体积都是。

**Sourcemap：生产调试与信息泄露的平衡**。压缩后的产物报错无法读——sourcemap 让生产报错还原回源码行号，但 map 文件本身会泄露源码结构：

```text
方案 A：sourcemap 不出站——构建生成但不上传 CDN，报错上报到 Sentry 后在内部还原（主流）
方案 B：权限隔离——map 文件放在鉴权后的内网路径
方案 C：接受泄露——开源产物/内网系统无所谓
检查：curl -I https://site.com/assets/index-xxx.js.map —— 200 就是公开了，确认是否预期
```

**部署前的最终检查清单**（产物与缓存篇的收尾动作）：

```text
□ 构建产物带 content hash（文件名抽查）
□ index.html 的响应头 no-cache，静态资源 immutable（curl -I 实测）
□ 首屏 chunk 体积在预算内（size-limit 绿灯）
□ 视口外路由全部懒加载（Network 面板确认按需拉取）
□ 关键请求 preload 生效（Priority 列 High）
□ sourcemap 只对内可用（生产不暴露或权限隔离）
```

## 常见坑

1. **坑 1：index.html 也强缓**。HTML 是入口，强缓一年 = 发版后用户一年看不到新页面。入口文件 no-cache，带 hash 的资源才 immutable。
2. **坑 2：产物不带 hash 或手工改版本号**。手工版本号必然漏改——构建工具的 content hash 是唯一可靠机制。
3. **坑 3：分包按「文件类型」切**。vendor/util/components 各一包看着整齐，但一次访问要拉全部——按路由/访问路径分包才是首屏友好的粒度。
4. **坑 4：CDN 缓存与源站 Cache-Control 打架**。CDN 层的 TTL 要与源站策略对齐（通常让 CDN 尊重源站头），否则「改了代码 CDN 还是旧的」。
5. **坑 5：API 响应误用 immutable**。数据接口用了长期强缓 = 用户永远看到旧数据。API 默认 no-store，真需要缓存（如字典数据）显式按业务给短 max-age。
6. **坑 6：只优化体积不看「是否阻塞」**。50KB 的阻塞 CSS 比 500KB 的 defer JS 更伤首屏——体积与加载时机是两个维度，优化目标永远是「首屏 LCP」而非「总字节数」。

## 小练习

1. 跑通 cs-study 传输体检主线，完成产物分析报告与缓存验证实验，记录「首次/回访」的字节对比。
2. 实现一个「发版模拟」：改一行组件代码 → build → 对比构建前后 chunk 名与用户需要重新下载的字节数——验证 hash+immutable 方案。
3. 缓存矩阵配置题：为「SPA 站点 + 图片 CDN + REST API」写一套完整 Cache-Control 头配置，并解释每一行的失效场景。
4. 用 `pnpm why` 查一个体积可疑的依赖，给出「按需引入/替换/去重」三种方案的收益估算，选一个落地并记录 bundle 变化。
5. 思考题：CDN 的「回源」与 Redis 的「缓存回源」在概念上是不是同一件事？对照缓存篇的「穿透/击穿/雪崩」，CDN 场景下三者各对应什么现象、怎么防？
6. 体积预算落地：给本项目接 size-limit（或等价工具），设首屏 chunk 预算，故意装一个大依赖触发红灯——把「性能回归被 CI 拦截」的流程跑通一次。
