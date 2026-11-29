---
id: l-node-quality
slug: node-quality
title: 工程化收尾：分层、日志与环境配置
difficulty: 3
estMinutes: 80
tags: [Node.js, 工程化, 部署]
summary: 把「能跑的 demo」变成「能维护的服务」：路由-服务-数据三层目录、结构化日志、环境配置矩阵、优雅关闭——交付前的最后一层打磨。
updated: 2026-11-29
resources:
  - id: r-pino
    title: pino（Node 高性能日志库）
    url: https://getpino.io/
    type: doc
    difficulty: 2
    note: 本篇用原生 console 为主、讲清结构化思想即可；pino 是生产环境的主流升级方向。
  - id: r-twelve-factor
    title: The Twelve-Factor App（中文）
    url: https://12factor.net/zh_cn/
    type: book
    difficulty: 3
    note: 云时代服务端配置的经典十二条，本篇「配置外置」原则的出处。
---

> 一句话定义：可维护的后端 = 路由薄、服务层厚、数据层单一来源；配置从环境变量注入（开发/测试/生产一套代码）；日志结构化可检索——这三件事让半年后的你（和运维同事）还能看懂这个服务。

## 概念讲解

**分层目录：路由不是业务逻辑的家**。上一章的代码把「解析请求」和「查数据库」写在同一个函数里——小项目无伤大雅，路由多了以后每个文件都是一锅粥。标准解法是三层：

```text
todo-api/
├── app.mjs              # 应用装配：中间件注册、路由挂载（不含业务）
├── db.mjs               # Prisma 单例（数据层入口）
├── routes/              # 路由层：解析请求 → 调服务层 → 格式化响应（薄）
│   ├── auth.mjs
│   └── todos.mjs
├── services/            # 服务层：业务规则 + 校验 + 错误决策（厚）
│   └── todo.service.mjs
├── middleware/          # 横切关注点：鉴权、日志、错误处理
│   └── auth.mjs
├── prisma/              # schema 与迁移
├── .env                 # 本机配置（gitignore！）
└── .env.example         # 配置模板（提交，同事照抄改名）
```

路由层与服务层的分工用代码说明最直白：

```js
// services/todo.service.mjs —— 业务规则都在这，不 import express
import { prisma } from '../db.mjs';

export class ValidationError extends Error {
  constructor(msg) { super(msg); this.status = 400; }
}

export async function listTodos(userId, { done, search }) {
  const where = { userId };
  if (done !== undefined) where.done = done;
  if (search) where.title = { contains: search };
  return prisma.todo.findMany({ where, orderBy: { id: 'asc' } });
}

export async function createTodo(userId, input) {
  const title = input?.title?.trim();
  if (!title) throw new ValidationError('title 必填');
  if (title.length > 50) throw new ValidationError('title 不能超过 50 字');
  // 业务校验抛「带状态码的错误」——路由层统一翻译
  return prisma.todo.create({ data: { title, userId } });
}

// routes/todos.mjs —— 路由层只做「翻译」
router.post('/', async (req, res, next) => {
  try {
    const todo = await createTodo(req.user.id, req.body);
    res.status(201).json(todo);
  } catch (e) {
    next(e);                     // 全部交给错误中间件统一分流
  }
});

// middleware/errors.mjs —— 统一错误分流：认识「带状态码的错误」
app.use((err, req, res, next) => {
  if (err.status) return res.status(err.status).json({ error: err.message });  // 业务校验类
  console.error(err.stack);                                                    // 未知错误
  res.status(500).json({ error: '服务器内部错误' });
});
```

价值在哪？**服务层函数不认识 HTTP**——可以直接被 CLI 脚本、定时任务、单元测试调用；换个 Web 框架（Express → Fastify）业务层一行不动。这就是「逻辑与 I/O 分离」在服务端的形态，与 Rust 项目的 lib.rs/main.rs 拆分同一思想。

**结构化日志：console.log 之外**。开发期 `console.log` 够用；但生产排障要的是**可检索、带上下文**的日志：

```js
// middleware/logger.mjs —— 结构化访问日志（不引库的最小实现）
export function requestLogger(req, res, next) {
  const start = Date.now();
  const { method } = req;
  const url = req.originalUrl;
  res.on('finish', () => {
    const line = JSON.stringify({
      time: new Date().toISOString(),
      level: res.statusCode >= 500 ? 'error' : 'info',
      msg: 'request',
      method, url,
      status: res.statusCode,
      ms: Date.now() - start,
      userId: req.user?.id ?? null,
    });
    (res.statusCode >= 500 ? console.error : console.log)(line);
  });
  next();
}
```

```json
{"time":"2026-11-29T08:00:00.000Z","level":"info","msg":"request","method":"POST","url":"/api/todos","status":201,"ms":42,"userId":7}
```

一行 JSON 的好处：grep 精确过滤（`| grep '"status":500'`）、日志平台直接按字段聚合（多少请求超 200ms、哪个用户触发最多 500）。**日志是输出不是垃圾场**——规则与输出纪律在本机工作规范里同源：结构化、有等级、别把 console.log 当调试器常驻代码。

排障视角走一遍（呼应「接口调试」课程的方法论）：线上报「接口慢/500」时，日志让你在 30 秒内回答「哪些请求、多慢、谁触发的」；没有结构化日志就只能靠猜和重启。

**环境配置矩阵：一套代码，三个环境**。十二要素应用第 3 条：**配置与代码严格分离**——

```text
.env（本地开发）         PORT=3000  DATABASE_URL="file:./dev.db"  JWT_SECRET=dev-secret
CI/测试环境             CI 注入变量  DATABASE_URL="file:./test.db"
生产环境（云平台面板）    PORT 由平台注入  生产数据库连接串  生产密钥
```

```js
// config.mjs —— 启动即校验，缺配置直接失败（fail fast）
const required = ['DATABASE_URL', 'JWT_SECRET'];
for (const key of required) {
  if (!process.env[key]) {
    console.error(`缺少环境变量 ${key}——参照 .env.example 配置`);
    process.exit(1);
  }
}
export const config = {
  port: Number(process.env.PORT ?? 3000),
  databaseUrl: process.env.DATABASE_URL,
  jwtSecret: process.env.JWT_SECRET,
  isProd: process.env.NODE_ENV === 'production',
};
```

纪律三条：`.env` 永远 gitignore（Git 课讲过秘密红线）；`.env.example` 提交并保持同步；**代码里不出现任何环境分支 if (env === 'prod') 的业务逻辑**——差异只该存在于配置值，不该存在于代码路径。

**可观测性的最低配**。日志之外，生产服务还需要两个「数值化」的观测点——最低配的监控三件套：

```js
// 1. 健康检查（已在 /healthz）——负载均衡与部署探活的契约
// 2. 进程级指标端点：内存/事件循环延迟（Prometheus 格式的极简版）
app.get('/metrics', (req, res) => {
  const mem = process.memoryUsage();
  res.json({
    rss: Math.round(mem.rss / 1048576),            // 物理内存 MB
    heapUsed: Math.round(mem.heapUsed / 1048576),  // 堆使用——持续增长=泄漏嫌疑
    uptime: Math.round(process.uptime()),
  });
});
// 3. 请求耗时分布：logger 里已有 ms 字段——聚合出 P50/P95/P99 才是真实的「用户体验延迟」
//    （平均值掩盖长尾——与性能课「分位数」的思想完全同源）
```

监控的入门判断：RSS/heap 只升不降 = 内存泄漏，重启暂时缓解但根因在代码；P95 突增 = 新版本引入慢路径，对照部署时间线定位（呼应 Linux 课「变更诱发」的第一直觉）。

**生产前的最后三件事**：

```js
// 1. 优雅关闭：收到终止信号先把在途请求处理完、断开数据库连接再退出
process.on('SIGTERM', async () => {
  server.close(() => { prisma.$disconnect().then(() => process.exit(0)); });
});

// 2. 未捕获兜底：宁可崩溃重启（让编排系统拉起），不要带着坏状态僵着
process.on('unhandledRejection', (e) => { console.error('unhandledRejection:', e); process.exit(1); });

// 3. 健康检查端点：负载均衡/监控探活的标准接口（必须无鉴权、无业务依赖）
app.get('/healthz', (req, res) => res.json({ ok: true }));
```

```bash
# 部署最小命令（下一门课的 Docker 会把这一步容器化）
npm ci --omit=dev        # 按 lock 精确安装生产依赖
node app.mjs             # 由进程管理器（pm2）或平台托管，绝不裸跑在你的终端里
```

## 常见坑

1. **坑 1：路由层直接写 prisma 调用**。业务散在路由里 → 无法测试、无法复用、换框架重写。原则：路由只「翻译」HTTP，业务在服务层。
2. **坑 2：日志只有字符串没有上下文**。`console.log('出错了')` 排障毫无价值——带上时间/方法/路径/用户/耗时，JSON 结构化输出。
3. **坑 3：把 console.log 留在提交里当调试器**。调试完必删，真要留的观察点升级成结构化日志——日志是输出契约，不是代码草稿（本机工作规范的日志纪律同源）。
4. **坑 4：用 NODE_ENV 写业务分支**。`if (isProd) 用假数据` 之类会让「测的」和「跑的」不是同一份代码。环境差异放配置值；逻辑差异用明确的 feature flag 变量并写清用途。
5. **坑 5：缺配置启动到一半才崩**。连接串错了第一个请求才报错。config.mjs 启动即校验全部必填项，缺一项立即退出——故障前移到部署时刻。
6. **坑 6：不处理 SIGTERM 直接被杀**。部署滚动更新时在途请求被掐断、用户拿到半途 502。优雅关闭是服务端的基本礼貌，也是零停机发布的前提。

## 小练习

1. 按目录结构重组上一章代码：抽 services/todo.service.mjs 与 middleware/errors.mjs，跑通全部 curl 用例确认行为不变（重构前后行为一致是硬指标）。
2. 给服务层写脱离 HTTP 的测试：node 脚本直接调 `createTodo(null, {})` 断言抛 ValidationError——体会「服务层不认识 HTTP」带来的可测性。
3. 接入 requestLogger，用 curl 制造 200/400/500 各一条，grep 过滤出 500 的日志行；再统计 `ms` 字段的最大值（grep + sort 的组合）。
4. 完成 config.mjs 启动校验：故意删掉 .env 里的 JWT_SECRET 启动，观察 fail fast 的退出码与提示；然后补全 .env.example。
5. 思考题：「路由薄、服务厚」与前端「组件薄、hooks 厚」是不是同一个原则的不同表现？分别写出两处的「薄」该保留什么、「厚」该承载什么。
