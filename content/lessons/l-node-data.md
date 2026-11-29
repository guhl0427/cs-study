---
id: l-node-data
slug: node-data
title: 数据持久化：用 Prisma 把待办存进数据库
difficulty: 3
estMinutes: 90
tags: [Node.js, Prisma, SQLite]
summary: 内存数组重启就丢——用 Prisma ORM 接 SQLite：schema 定义、迁移、异步 CRUD 改造，把 Express API 升级为真正能存数据的服务。
updated: 2026-11-29
resources:
  - id: r-prisma-docs
    title: Prisma 官方文档
    url: https://www.prisma.io/docs
    type: doc
    difficulty: 2
    note: Getting Started 的 Node + SQLite 路线与本篇一致，出错时对照官方步骤。
  - id: r-sql-basics
    title: 平台《SQL 入门》课程
    url: https://github.com/guhl0427/cs-study
    type: doc
    difficulty: 1
    note: Prisma 只是「用 JS 写 SQL」的翻译层——查询概念（WHERE/ORDER BY/索引）不懂时先补 SQL 课。
---

> 一句话定义：Prisma 用「schema 文件定义表 → 自动生成类型安全的客户端 → JS 方法翻译成 SQL」三步把数据库接进 Node——你写 `prisma.todo.findMany()`，它写 SQL。

## 概念讲解

**为什么内存版不行？** 上一章的 `let todos = [...]` 存在进程内存里：重启全丢、无法多进程共享、数据量受内存限制。真实服务的数据要落到磁盘数据库。本篇选 SQLite（单文件、零安装，`npm install` 就能用），学到的 Prisma 概念对 MySQL/PostgreSQL 完全通用——换个连接串而已。

**ORM 是什么？什么时候用它？** ORM（对象关系映射）在「JS 对象」和「SQL 行」之间翻译：

```text
不用 ORM：手写 SQL 字符串 → 拼接参数有注入风险、结果列要手工映射、无类型检查
用 ORM：  JS 方法调用     → 自动参数化、结果直接是对象、schema 单一来源、类型安全
代价：    复杂查询（多表 join + 窗口函数）时 ORM 表达力不如裸 SQL，需要逃生舱 queryRaw
```

纪律：**ORM 不是「不用学 SQL」的借口**——它只是减少样板代码；SQL 课程里的索引、事务、EXPLAIN 知识在这里全部适用。

**三步接入 Prisma**：

```bash
npm install prisma --save-dev      # CLI（开发期）
npm install @prisma/client         # 运行时客户端
npx prisma init --datasource-provider sqlite
```

`init` 做了两件事：生成 `prisma/schema.prisma`（表的单一来源）与 `.env`（连接串）。schema 是本篇的核心语言：

```prisma
// prisma/schema.prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "sqlite"
  url      = env("DATABASE_URL")     // .env 里：DATABASE_URL="file:./dev.db"
}

model Todo {
  id        Int      @id @default(autoincrement())   // 自增主键
  title     String
  done      Boolean  @default(false)
  createdAt DateTime @default(now()) @map("created_at")   // 列名映射 snake_case
  @@map("todos")                                     // 表名映射（Prisma 默认表名同模型名）
}
```

定义好模型后「迁移」落地成表——迁移不是「建表命令」，而是**带版本的建表脚本**，每个 schema 变更生成一个可审查、可回放的迁移文件：

```bash
npx prisma migrate dev --name init-todo
# prisma/migrations/20261129000000_init_todo/migration.sql ← 生成的 SQL 可以打开看
npx prisma studio   # 浏览器打开数据库可视界面（localhost:5555）
```

打开 migration.sql 看一眼——`CREATE TABLE "todos" ("id" INTEGER PRIMARY KEY AUTOINCREMENT, ...)`。**schema 变更永远走 migrate，不要手改数据库**，这是团队协作里数据库版本的单一真相。

**客户端 CRUD：上一章的每个路由翻译过来**：

```js
// db.mjs —— 单例客户端：整个应用共用一个连接池
import { PrismaClient } from '@prisma/client';
export const prisma = new PrismaClient();

// 五个最常用操作（对照 SQL 语义读注释）
const todo = await prisma.todo.create({ data: { title: '学 Prisma' } });
// INSERT INTO todos (title, done) VALUES ('学 Prisma', false)

const list = await prisma.todo.findMany({
  where: { done: false },                        // WHERE done = false
  orderBy: { createdAt: 'desc' },                // ORDER BY created_at DESC
  take: 10,                                      // LIMIT 10
});

const one = await prisma.todo.findUnique({ where: { id: 1 } });   // WHERE id = 1，无则 null

const updated = await prisma.todo.update({
  where: { id: 1 },
  data: { done: true },                          // UPDATE ... SET done = true WHERE id = 1
});

await prisma.todo.delete({ where: { id: 1 } });  // DELETE FROM todos WHERE id = 1

// 计数与存在性判断（替代 findUnique + null 检查）
const n = await prisma.todo.count({ where: { done: true } });
```

注意 `findUnique` 返回 `null` 而不是抛错——配合 `?? {}` 或显式 404 分支处理，比裸 SQL 的「静默空结果」更显式。

**改造 Express 路由：async/await + 404 纪律**。Prisma 客户端全异步，路由函数加 async；「查不到返回 404」从手工 filter 变成 null 判断：

```js
import { prisma } from './db.mjs';

app.get('/api/todos', async (req, res) => {
  const { done } = req.query;
  const where = done === undefined ? {} : { done: done === 'true' };
  const todos = await prisma.todo.findMany({ where, orderBy: { id: 'asc' } });
  res.json(todos);
});

app.get('/api/todos/:id', async (req, res) => {
  const id = Number(req.params.id);
  if (!Number.isInteger(id)) return res.status(400).json({ error: 'id 必须是整数' });
  const todo = await prisma.todo.findUnique({ where: { id } });
  if (!todo) return res.status(404).json({ error: 'not found' });
  res.json(todo);
});

app.post('/api/todos', async (req, res) => {
  const { title } = req.body ?? {};
  if (!title?.trim()) return res.status(400).json({ error: 'title 必填' });
  const todo = await prisma.todo.create({ data: { title: title.trim() } });
  res.status(201).json(todo);
});

app.delete('/api/todos/:id', async (req, res) => {
  try {
    await prisma.todo.delete({ where: { id: Number(req.params.id) } });
    res.status(204).end();
  } catch (e) {
    if (e.code === 'P2025') return res.status(404).json({ error: 'not found' });
    // P2025：目标记录不存在——Prisma 的错误码体系，按 code 分支处理
    throw e;   // 其他错误继续流向错误中间件
  }
});
```

删除路由展示了错误处理的分层：**可预期错误（不存在）按错误码捕获转 404，未知错误 throw 给错误中间件**——和 Rust 课程「错误类型讲哪里坏、策略讲怎么办」的分层是同一个思想。

## 跟做主线：从内存版迁移到数据库

1. 按上文装包、init、写 schema、`migrate dev --name init-todo`。
2. 建 `db.mjs` 导出单例 prisma，改写四个路由（上文代码）。
3. `node --watch app.mjs` 后 curl 全链路：POST 两条 → 重启进程 → GET 列表还在——**这就是持久化**。
4. `npx prisma studio` 打开可视界面核对数据；删掉 `prisma/dev.db` 再 `migrate dev` 体会「迁移重建整个数据库」。

然后思考一个工程问题：**schema 再加一个 `Todo` 的关联表**（比如标签）长什么样：

```prisma
model Tag {
  id    Int    @id @default(autoincrement())
  name  String @unique
  todos Todo[]                // 多对多：Prisma 自动生成中间表
}
model Todo {
  id    Int   @id @default(autoincrement())
  title String
  tags  Tag[]                 // ← 加这两行，重新 migrate dev 即可
}
```

```js
// 关联查询与嵌套写入：ORM 真正省力的地方
const todo = await prisma.todo.create({
  data: { title: '买咖啡', tags: { connect: [{ name: '生活' }] } },
});
const withTags = await prisma.todo.findMany({ include: { tags: true } });
// 等价 SQL 是一条 JOIN——手写要小心列名冲突，ORM 帮你拼好
```

## 常见坑

1. **坑 1：改了 schema 忘了 migrate**。代码里引用新字段报「Unknown arg」——schema 只是声明，`prisma migrate dev` 才落地。客户端类型由生成物提供，migrate 后还有一次 generate（migrate dev 自动做了）。
2. **坑 2：把 prisma/client 装成 devDependencies**。运行时依赖（生产环境要跑）进 dependencies，CLI 工具进 devDependencies——`@prisma/client` 是前者。
3. **坑 3：并发请求下每次 new PrismaClient()**。每实例一个连接池，请求一多连接数爆炸。单例导出（db.mjs 模式），全应用共享。
4. **坑 4：`.env` 提交进仓库**。连接串可能带密码——`.env` 进 .gitignore、提供 `.env.example` 模板（呼应 Git 课「秘密挡在门外」）。本篇 SQLite 无密码，但纪律从现在养成。
5. **坑 5：delete 不存在记录的坑**。Prisma delete 目标不存在抛 P2025 而不是静默成功——REST 层要么先查再删（两步），要么 catch P2025 转 404（一步，主线做法）。
6. **坑 6：把业务逻辑塞进 schema**。schema 是数据结构，不是校验规则仓库——title 非空、长度上限这类业务校验放路由/服务层，数据库层只做约束（@unique、非空）。

## 小练习

1. 跑通主线：迁移、四个路由改写、重启验证持久化、prisma studio 核对。
2. 加 `GET /api/todos?search=关键词`：用 Prisma 的 `contains` 模糊匹配 title（提示：`where: { title: { contains: q } }`），并用 studio 里预置的中文数据验证。
3. 给 Todo 加 `priority Int @default(0)` 字段：完整走一遍「改 schema → migrate dev --name add-priority → 路由支持 ?priority=2 过滤」的迁移闭环。
4. 写一个独立脚本 `seed.mjs`：批量插入 10 条测试数据（`createMany`），用 `node seed.mjs` 跑——体会「迁移管结构、seed 管初始数据」的分工。
5. 思考题：`prisma.todo.findMany({ where, orderBy, take })` 与手写 SQL 相比，丢失了什么、得到了什么？举一个你认为「必须逃生到 queryRaw」的查询场景。
