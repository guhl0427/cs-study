---
id: l-node-runtime
slug: node-runtime
title: Node.js 运行时：事件循环与模块系统
difficulty: 2
estMinutes: 75
tags: [Node.js, 后端]
summary: 「让 JS 跑在服务器上」到底意味着什么——事件循环的单线程模型、npm 与 package.json、CommonJS 与 ESM 双模块体系，再用原生 http 模块起一个最小服务。
updated: 2026-11-29
resources:
  - id: r-node-docs
    title: Node.js 官方中文文档
    url: https://nodejs.org/zh-cn/docs
    type: doc
    difficulty: 1
    note: 内置模块的权威参考，本篇用到的 http/fs/path 都在这。
  - id: r-node-eventloop
    title: The Node.js Event Loop（官方讲解）
    url: https://nodejs.org/en/learn/asynchronous-work/event-loop-timers-and-nexttick
    type: doc
    difficulty: 3
    note: 事件循环的官方正篇，读完本篇想深挖再去看。
---

> 一句话定义：Node.js = Chrome 的 V8 引擎 + 事件循环（libuv）——用你最熟悉的 JavaScript 写服务端；它靠「单线程 + 非阻塞 I/O」扛并发，靠 npm 生态获得世界上最大的软件包仓库。

## 概念讲解

**Node 到底是什么？** 浏览器里的 JS 能操作 DOM、能发 fetch，是因为浏览器提供了这些 API。Node 是同一套 V8 引擎换了个宿主环境：没有 DOM，但多了操作系统级的能力——

```text
浏览器 JS 的能力：DOM、window、fetch、Canvas……
Node JS 的能力：  fs（文件）、http（网络）、process（进程）、os（系统）、Buffer（二进制）……
共同点：           同一门语言语法、异步模型（回调/Promise/async）、setTimeout 等全局 API
```

所以学 Node 不是学一门新语言，而是学「一套新的标准库 + 服务器的心智模型」。

**事件循环：为什么单线程能扛住并发**。传统服务器（如 Java Tomcat）一个请求一个线程，1 万并发 = 1 万线程的内存与切换开销。Node 的思路完全不同：

```text
        ┌────────────────────────────────────────┐
请求 ──→│  事件循环（单线程）：只做「分发」与执行 JS   │
        │   1. 收到请求 → 丢给回调队列               │
        │   2. 碰到 I/O（读文件/查库）→ 非阻塞委托出去 │
        │   3. I/O 完成的事件 → 回到队列等着           │
        │   4. 依次执行队列里的回调                   │
        └────────────────────────────────────────┘
                 │ 委托
                 ▼
        底层线程池/操作系统：真正干 I/O 慢活的地方
```

关键在「非阻塞」：读数据库时 JS 线程**不等**，注册一个回调就继续处理下一个请求——慢活由底层完成，完了再通知。类比：餐厅服务员（事件循环）不需要站在厨房等每道菜，接单下厨后继续接待下一桌，菜好了端上去。代价是：**任何一段 CPU 密集的 JS 会堵住整个事件循环**（服务员自己被一件事卡住，所有桌都没人接待）——这是 Node 适用边界的根源（I/O 密集型如 Web API/网关很合适；视频转码这类 CPU 密集不适合）。

自己验证一下「非阻塞」：

```js
console.log('start');
setTimeout(() => console.log('timeout 0ms'), 0);
Promise.resolve().then(() => console.log('promise'));
console.log('end');
// 输出顺序：start → end → promise → timeout 0ms
// 同步代码先跑完 → 微任务（Promise）→ 宏任务（setTimeout）
```

**npm 与 package.json：和前端同一套纪律**。如果你做过 cs-study 的前端课程，这里零学习成本：

```bash
mkdir todo-api && cd todo-api
npm init -y          # 生成 package.json
npm install express  # dependencies：生产依赖
npm install -D nodemon  # devDependencies：开发工具（类似 vite/eslint）
```

- `package.json` 是依赖清单，`package-lock.json` 锁定精确版本（提交进仓库，对应 Rust 的 Cargo.lock）。
- `scripts` 字段放项目命令：`"dev": "node --watch app.js"`。
- `node_modules/` 不进 git（.gitignore），装包用 `npm install` 按 lock 文件还原——与 pnpm 生态完全同构。

**模块系统：CommonJS 与 ESM 双轨**。Node 有两套模块语法，你会在老项目里同时见到，必须都会读：

```js
// CommonJS（CJS）：Node 的历史默认。node_modules 生态里大量老包仍是 CJS
const fs = require('node:fs');            // node: 前缀表示内置模块（推荐的显式写法）
const path = require('path');
module.exports = { readFile };

// ESM（ECMAScript Modules）：语言标准，现代项目首选
import fs from 'node:fs';
import { readFile } from './lib/file.js';   // ESM 相对路径必须带 .js 扩展名！
export function formatDate(d) { ... }
export default router;
```

切换到 ESM 的方法：`package.json` 里加 `"type": "module"`（或文件后缀用 `.mjs`）。**新项目一律 ESM**，与浏览器/前端生态一致；CJS 只需要会读，遇到老包时知道 `require` 在干什么就行。

两个 ESM 易错点提前打预防针：相对导入**必须写全扩展名**（`./util.js`，省略会报 ERR_MODULE_NOT_FOUND）；`__dirname` 在 ESM 里不存在，替代写法：

```js
import { fileURLToPath } from 'node:url';
import path from 'node:path';
const __dirname = path.dirname(fileURLToPath(import.meta.url));
```

**原生 http 模块：框架之前先看裸的**。Express 之前先体验一次没有框架的世界，才知道框架帮你省了什么：

```js
// server.mjs —— 最小 HTTP 服务
import http from 'node:http';

const server = http.createServer((req, res) => {
  // req：请求（方法、路径、头、体）；res：响应（你负责写回状态与内容）
  console.log(req.method, req.url);          // GET /api/users?limit=10

  if (req.url === '/') {
    res.writeHead(200, { 'Content-Type': 'text/html; charset=utf-8' });
    res.end('<h1>你好，Node</h1>');
  } else {
    res.writeHead(404, { 'Content-Type': 'application/json; charset=utf-8' });
    res.end(JSON.stringify({ error: 'not found' }));
  }
});

server.listen(3000, () => console.log('http://localhost:3000'));
```

```bash
node --watch server.mjs    # --watch：文件改动自动重启（nodemon 的内置平替）
curl http://localhost:3000
```

裸写的痛点已经可见：路由靠 if 拼、没有中间件、读请求体要自己收流、错误没有统一出口——下一章的 Express 就是解决这些的。但理解这一层让你知道框架的每个功能「原本需要自己做什么」。

**process 全局对象**：后端常用的环境信息入口——`process.env.PORT` 读环境变量（部署时端口由平台注入）、`process.argv` 命令行参数、`process.exit(1)` 非零退出。与 CLI 课程讲的「stdout/stderr/退出码契约」一脉相承。

**npm scripts：项目命令的入口**。与前端项目同款纪律——所有日常命令写进 package.json，而不是口口相传：

```json
{
  "scripts": {
    "dev": "node --watch server.mjs",        // 开发：自动重启
    "start": "node server.mjs",              // 生产启动（npm start 是平台约定名）
    "test": "node --test",                   // Node 内置测试运行器（18+ 免装依赖）
    "migrate": "npx prisma migrate dev"      // 一次性工具用 npx
  }
}
```

```bash
npm run dev            # 运行任意 script
npm start              # start/test 是保留名，可省 run
npm test
# 约定价值：新人看 scripts 就知道项目怎么跑；CI 与部署脚本只调 npm 命令，与本地一致
```

Node 生态高频包先混个脸熟（后续课程逐个深入）：`express`（Web 框架）、`zod`/`pydantic` 的 JS 对应（运行时校验）、`pino`（结构化日志）、`jest`/`vitest`（测试）——**读 package.json 的 dependencies 就是读项目的技术栈自述**。

**适用场景矩阵：什么时候选 Node**。学完事件循环，把「该不该用 Node」变成一张可查的表：

```text
Node 甜区（I/O 密集 + 高并发连接）：
  ✓ REST/RPC API 服务（请求转发/聚合，CPU 占用极低）
  ✓ BFF（Backend For Frontend：聚合多个下游服务给前端用）
  ✓ 实时应用：WebSocket 聊天室、协作编辑、消息推送（长连接挂靠事件循环）
  ✓ CLI 工具与构建脚本（前端生态本身就是这么建的）

Node 弱区（CPU 密集）：
  ✗ 视频转码/图像处理（ Worker Threads 可解但复杂度上升）
  ✗ 大数据量同步计算（报表聚合百万行 → 交给数据库/离线任务）
  ✗ 强多线程计算需求 → Go/Rust/Java 更对口

技术栈选型的三个问（呼应后端入门课）：
  1. 任务是 I/O 密集还是 CPU 密集？
  2. 团队已有的技术栈是什么（学习成本也是成本）？
  3. 生态里有没有现成的成熟方案（npm 生态的厚度是真实优势）？
```

**调试：console.log 之外**。服务端代码「跑起来」之后总会有需要「看进去」的时刻——Node 内置调试三件套：

```bash
node --inspect server.mjs        # 开启调试协议（默认 9229 端口）
# Chrome 打开 chrome://inspect → 附加 → 断点/单步/变量面板，体验与前端调试一致
node --inspect-brk server.mjs    # 首行暂停——排查启动阶段问题

node server.mjs                  # 没接调试器时的快速排查姿势：
node -p "process.version"        # -p 直接求值打印表达式（REPL 单行版）
node                             # 交互式 REPL：快速验证一小段代码（Ctrl+C 两次退出）
```

调试习惯与浏览器开发完全同构——断点比 console.log 高效（能看调用栈与作用域全貌）；但生产排障靠的还是日志与结构化观测（工程化收尾篇展开）。

## 常见坑

1. **坑 1：ESM 相对导入不写扩展名**。`import { x } from './util'` 在 Node ESM 下直接报错——浏览器 import 无扩展名靠打包器兜底，Node 运行时不兜底。永远写 `./util.js`。
2. **坑 2：在事件循环里写重计算**。百万次循环、大 JSON 同步解析、图片同步压缩都会阻塞所有请求。CPU 密集操作挪到 Worker Threads 或拆分异步化。
3. **坑 3：混淆 require 与 import 的混用**。ESM 文件里用 `require` 报 `require is not defined`。同一文件只能一种语法；需要引 CJS 包时多数有 ESM 版本或用 `createRequire` 过渡。
4. **坑 4：忘了 `--watch` 用手改手重启**。改一行重启一次很快磨掉耐心。开发期 `node --watch` 或 `nodemon`，省下的注意力留给逻辑。
5. **坑 5：端口写死 3000**。部署平台只注入 `process.env.PORT`——`const port = process.env.PORT ?? 3000` 才能本地与云上都跑。
6. **坑 6：Node 版本随意**。内置 API 与语法支持随版本演进，用 nvm/volta 固定项目版本并在 package.json 写 `"engines"`，团队与部署环境才一致。

## 小练习

1. 跑通主线：建项目、写裸 http 服务、`node --watch` 运行，用 curl 分别请求 `/` 与不存在的路径，观察状态码差异；再用浏览器 DevTools 的 Network 面板看响应头。
2. 写「输出顺序实验」：构造同步日志、setTimeout 0、Promise.then、setTimeout 1000 四行，预测输出顺序再运行验证——用事件循环解释你的预测。
3. 用 `node:fs` 写一个 `count-lines.mjs <文件路径>` 命令行工具：读文件统计行数输出（提示：`fs.readFileSync(path, 'utf8').split('\n')`），并用 `process.argv` 取参数——练内置模块与 CLI 参数。
4. 把第 3 题改造成 ESM 双文件结构：`lib/counter.js` 导出 `countLines(text)` 函数（+单元断言），`main.mjs` 负责 I/O——体验逻辑/IO 分层。
5. 思考题：为什么说「Node 适合 I/O 密集、不适合 CPU 密集」？结合事件循环单线程模型与餐厅服务员的类比，写出你判断一个业务该不该用 Node 的两个标准。
6. 用「适用场景矩阵」给你了解的三家公司业务（或三个你想做的项目）逐个判断技术栈选型，每项写出三问的答案（I/O 还是 CPU / 团队栈 / 生态成熟度）。
7. 调试体验：给 server.mjs 的路由处理函数里故意写一个类型错误（对 undefined 取属性），分别用 console.log 插桩与 --inspect 断点两种方式定位——记录两种方式的定位耗时，写出你的调试习惯结论。
