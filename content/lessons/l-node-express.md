---
id: l-node-express
slug: node-express
title: Express 实战：路由、中间件与 REST API
difficulty: 2
estMinutes: 85
tags: [Node.js, Express, REST]
summary: 用 Express 搭一个待办事项 REST API：路由参数、请求体解析、中间件链的执行顺序、统一错误处理——后端入门课的 REST 概念在 Node 上落地。
updated: 2026-11-29
resources:
  - id: r-express-docs
    title: Express 官方文档（中文）
    url: https://expressjs.com/zh-cn/
    type: doc
    difficulty: 1
    note: 「入门指南 + API 参考」覆盖本篇全部内容。
  - id: r-httpbin
    title: REST 概念复习：《后端入门》REST 篇
    url: https://restfulapi.net/
    type: doc
    difficulty: 2
    note: 资源/动词/状态码的英文速查；概念细节以前端平台《后端入门》课程的 REST 篇为准。
---

> 一句话定义：Express = 路由分发 + 中间件流水线——请求进来沿着中间件链依次流过（解析、鉴权、业务、错误兜底），每个中间件「处理完就 next」，整条链就是你的请求生命周期。

## 概念讲解

**从裸 http 到 Express**：上一章裸写的痛点（路由 if 拼、请求体手工收流、没有统一错误出口）Express 全部给出结构化答案。装上并写第一个服务：

```bash
npm install express
```

```js
// app.mjs
import express from 'express';

const app = express();
app.use(express.json());                    // 内置中间件：解析 JSON 请求体 → req.body

app.get('/hello', (req, res) => {
  res.json({ message: '你好，Express' });   // res.json 自动设置 Content-Type 与序列化
});

app.listen(3000, () => console.log('http://localhost:3000'));
```

```bash
curl http://localhost:3000/hello
curl -X POST http://localhost:3000/hello -H "Content-Type: application/json" -d '{"name":"张三"}'
```

**中间件：Express 的一切**。中间件就是一个 `(req, res, next) => {}` 函数，按注册顺序依次执行；`next()` 表示「处理完了，交给下一个」：

```js
// 日志中间件：进站先记账
app.use((req, res, next) => {
  const start = Date.now();
  res.on('finish', () => {                          // 响应发送完成事件
    console.log(`${req.method} ${req.url} → ${res.statusCode} (${Date.now() - start}ms)`);
  });
  next();                                            // 不调用 next 请求就挂起！
});

// 鉴权中间件（示意）：塞进 req 供后续使用
function requireToken(req, res, next) {
  const token = req.headers.authorization?.replace('Bearer ', '');
  if (token !== 'secret123') {
    return res.status(401).json({ error: '未授权' });   // 中断：不调 next，直接响应
  }
  req.user = { name: '张三' };                        // 挂载信息，后续中间件可见
  next();
}

// 只挂到特定路由：requireToken 作为路由的第二、三个参数
app.get('/admin', requireToken, (req, res) => {
  res.json({ hello: req.user.name });
});
```

执行顺序图（脑内要有这张图）：

```text
请求 → [express.json] → [日志] → [路由匹配 requireToken] → [业务处理] → 响应
                        └────→ 遇到错误 → [错误中间件] → 响应
```

**REST 路由全家桶：待办 API**。后端入门课讲过 REST 三件套（资源、动词、状态码），这里在 Node 上落地。路由参数 `:id` 自动进 `req.params`：

```js
// 内存版数据（下一章换数据库）
let todos = [
  { id: 1, title: '学 Express', done: false },
  { id: 2, title: '写周报', done: true },
];
let nextId = 3;

// GET /api/todos          列表（支持 ?done=false 过滤）
app.get('/api/todos', (req, res) => {
  const { done } = req.query;                       // req.query：?done=false 解析成对象
  const result = done === undefined ? todos : todos.filter(t => String(t.done) === done);
  res.json(result);
});

// GET /api/todos/:id      详情（404 或 200）
app.get('/api/todos/:id', (req, res) => {
  const todo = todos.find(t => t.id === Number(req.params.id));   // :id 是字符串，记得转型
  if (!todo) return res.status(404).json({ error: `id ${req.params.id} 不存在` });
  res.json(todo);
});

// POST /api/todos         创建（201 + Location 惯例）
app.post('/api/todos', (req, res) => {
  const { title } = req.body ?? {};
  if (!title || !title.trim()) {
    return res.status(400).json({ error: 'title 必填' });
  }
  const todo = { id: nextId++, title: title.trim(), done: false };
  todos.push(todo);
  res.status(201).json(todo);                       // 201 Created
});

// PATCH /api/todos/:id    切换完成状态
app.patch('/api/todos/:id', (req, res) => {
  const todo = todos.find(t => t.id === Number(req.params.id));
  if (!todo) return res.status(404).json({ error: 'not found' });
  todo.done = !todo.done;
  res.json(todo);
});

// DELETE /api/todos/:id   删除（204 无内容）
app.delete('/api/todos/:id', (req, res) => {
  const before = todos.length;
  todos = todos.filter(t => t.id !== Number(req.params.id));
  if (todos.length === before) return res.status(404).json({ error: 'not found' });
  res.status(204).end();
});
```

**统一错误处理：错误中间件**。四个参数的中间件是 Express 的错误捕获器——前面任何中间件抛出的异常都会流到这里：

```js
// 业务代码可以直接 throw，不用层层 try
app.post('/api/boom', (req, res) => {
  throw new Error('模拟事故');                      // 会被错误中间件接住
});

// 错误中间件：必须放在所有路由之后，必须四个参数
app.use((err, req, res, next) => {
  console.error(err.stack);                         // 记录现场（stderr）
  res.status(500).json({ error: '服务器内部错误' });  // 对外只给通用话术，不泄堆栈
});
```

注意两条纪律：**对内记细节、对外给话术**——错误堆栈返回给客户端等于把源码结构泄露出去；**错误中间件必须最后注册**，注册早了后面的路由异常它接不到。

**路由模块化**：路由多了以后按资源拆文件，Express 的 Router 就是「可挂载的迷你 app」：

```js
// routes/todos.mjs
import { Router } from 'express';
const router = Router();
router.get('/', (req, res) => res.json(todos));    // 挂载后相对路径
export default router;

// app.mjs
import todosRouter from './routes/todos.mjs';
app.use('/api/todos', todosRouter);                // 前缀挂载，路由里只写 '/' 与 '/:id'
```

## 跟做主线：curl 全链路验证

把上面的代码组装成完整 `app.mjs` 后，用 curl 走一遍 CRUD 生命周期：

```bash
curl http://localhost:3000/api/todos                        # 列表
curl -X POST http://localhost:3000/api/todos \
     -H "Content-Type: application/json" \
     -d '{"title":"学中间件"}'                                # 创建 → 201
curl -X PATCH http://localhost:3000/api/todos/1              # 切换状态
curl "http://localhost:3000/api/todos?done=false"            # 过滤（URL 带 & 一定要引号！）
curl -X DELETE http://localhost:3000/api/todos/2 -i          # -i 看响应头：HTTP/1.1 204
curl http://localhost:3000/api/todos/999                     # 404 + JSON 错误体
curl -X POST http://localhost:3000/api/todos -d '{}' \
     -H "Content-Type: application/json"                     # 400 title 必填
```

验证清单：每一步的状态码是否符合 REST 惯例（200/201/204/400/404/500）？日志中间件输出的耗时是多少？POST 缺 Content-Type 头时 req.body 是什么（undefined，因为解析中间件没认出来）？——这三个问题答上来，中间件流水线就真正理解了。

## 常见坑

1. **坑 1：忘记 `app.use(express.json())`**。POST 的 req.body 永远 undefined——请求体解析靠中间件，不装不解析。JSON 之外还有 `express.urlencoded`（表单格式）。
2. **坑 2：中间件注册顺序错误**。`app.use` 按注册顺序执行：错误中间件放前面接不到后面的异常；404 兜底放路由前面会拦截一切请求。顺序 = 生命周期。
3. **坑 3：忘调 next() 请求挂起**。自定义中间件既不响应也不 next，客户端就一直等。要么 `next()`、要么发响应，二选一。
4. **坑 4：req.params.id 直接当数字比**。`:id` 是字符串，`t.id === req.params.id` 永远 false → 404 假阳性。`Number(req.params.id)` 或 `parseInt` 先转型。
5. **坑 5：500 错误把 err.message 返回给客户端**。内部异常细节（含 SQL、文件路径）不该出站——对外统一话术，对内 console.error 留现场。
6. **坑 6：DELETE 之后还返回 200 + body**。REST 惯例：删除成功用 204 No Content（`res.status(204).end()`），前端 fetch 对 204 的 res.json() 会抛错——语义精确让协作顺畅。

## 小练习

1. 跑通主线全链路 curl 验证，记录每步状态码；故意删掉 express.json() 观察 POST 现象并解释原因。
2. 写一个「请求计数」中间件：按路径统计请求次数，GET /api/stats 返回统计（提示：模块级对象存计数，中间件里累加）——练习中间件共享状态。
3. 把 GET /api/todos/:id、PATCH、DELETE 提取到 routes/todos.mjs 的 Router 里，app.mjs 只留挂载与全局中间件——练习路由模块化。
4. 给 POST 加更强的校验：title 长度 1~50、重复 title 返回 409 Conflict（提示：先 filter 查重）；用 curl 构造越界用例各验证一次。
5. 思考题：中间件流水线和「洋葱模型」（Koa）的差异是什么？Express 的 next() 是「一路到底」，Koa 的 await next() 是「进去再回来」——各自适合写什么类型的中间件（前置逻辑/收尾逻辑）？
