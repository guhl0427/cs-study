---
id: l-node-auth
slug: node-auth
title: 用户与 JWT 鉴权：登录态是怎么实现的
difficulty: 3
estMinutes: 85
tags: [Node.js, 鉴权, JWT]
summary: 从「谁在发请求」出发：bcrypt 存密码、登录接口签发 JWT、中间件验证令牌——把后端入门课的 Session/JWT 概念在 Express 里完整实现一遍。
updated: 2026-11-29
resources:
  - id: r-jwt-io
    title: jwt.io（JWT 可视化解码）
    url: https://jwt.io/
    type: tool
    difficulty: 1
    note: 把本篇签发的 token 粘进去解码，亲眼看到三段式结构——理解 JWT 第一步。
  - id: r-node-auth-review
    title: 平台《后端入门》· Session 与 JWT 篇
    url: https://github.com/guhl0427/cs-study
    type: doc
    difficulty: 2
    note: 两种方案的原理对比、适用场景在那一篇；本篇专注「JWT 路线」的工程实现。
  - id: r-websec-password
    title: 平台《Web 安全入门》· 密码存储篇
    url: https://github.com/guhl0427/cs-study
    type: doc
    difficulty: 2
    note: 为什么必须 bcrypt 而不能 md5——安全红线的原理在安全课，这里直接采用结论。
---

> 一句话定义：鉴权 = 「证明你是谁」（登录签发凭证）+ 「每次请求核对凭证」（中间件验证 JWT）——密码用 bcrypt 哈希存储，令牌用 HMAC 签名防篡改，HTTP 本身是无状态的，状态由客户端每次携带的凭证补齐。

## 概念讲解

**问题：HTTP 是无状态的**。每个请求独立，服务器不记得「刚才登录过的那个浏览器」。两种主流补法（后端入门课对比过原理，本篇给工程实现）：

```text
Session：服务器存一张「会话表」，发个 sessionId 让浏览器存 Cookie
         → 有状态（重启/扩容要处理会话共享），但可以随时踢人下线
JWT：    签一个自包含的令牌发给客户端，客户端每次请求在 Header 里带上
         → 无状态（服务器不存表，扩容无痛），但签发后难以主动作废
```

本篇实现 JWT 路线（API 服务的主流选择）；两种方案的取舍判断去读原理篇。

**JWT 的三段结构**。先看清楚再谈实现——一个 token 长这样：

```text
eyJhbGciOiJIUzI1NiJ9 . eyJzdWIiOiI0MiJ9 . SflKxwRJSmeKKf2flw
        │                    │                    │
   Header（算法）        Payload（载荷）        Signature（签名）
   {"alg":"HS256"}     {"sub":"42","exp":...}  HMAC-SHA256(前两段, secret)

规则：三段都是 Base64URL 编码（可解码！不是加密）；签名保证「没被改过」。
推论：任何机密信息都不能放 payload——它是明文的。
```

打开 jwt.io 把本篇后面签发的 token 粘进去解码一遍，payload 里的字段肉眼可见——这一眼胜过十句解释。

**第一步：密码绝不明文——bcrypt**。注册接口的第一责任是把密码哈希掉：

```bash
npm install bcrypt jsonwebtoken
```

```js
import bcrypt from 'bcrypt';

const ROUNDS = 10;                                   // 盐轮数：每 +1 耗时翻倍，10 是常规值
const hash = await bcrypt.hash('明文密码', ROUNDS);   // 自带随机盐 → 同一密码每次哈希结果都不同
const ok = await bcrypt.compare('提交的密码', hash);  // 验证：不是「解密哈希」，是重算再比对
```

三个要点：**自带随机盐**（同一密码哈希值不同，彩虹表失效）；**慢是特性**（故意慢，暴力破解成本暴涨；compare 在你的登录接口里增加几十毫秒是正常代价）；**不可逆**（数据库泄露也拿不回明文——但用户仍要换密码，因为哈希可被离线爆破）。原理细节见安全课密码篇。

**第二步：User 表 + 注册/登录接口**。schema 加模型：

```prisma
model User {
  id           Int      @id @default(autoincrement())
  username     String   @unique
  passwordHash String   @map("password_hash")     // 存哈希，不存密码！
  createdAt    DateTime @default(now()) @map("created_at")
  @@map("users")
}
```

```bash
npx prisma migrate dev --name add-user
```

```js
// routes/auth.mjs
import { Router } from 'express';
import bcrypt from 'bcrypt';
import jwt from 'jsonwebtoken';
import { prisma } from '../db.mjs';

const router = Router();
const JWT_SECRET = process.env.JWT_SECRET;            // 从环境变量读，绝不写死进代码！
if (!JWT_SECRET) throw new Error('缺 JWT_SECRET 环境变量');

// POST /api/auth/register
router.post('/register', async (req, res) => {
  const { username, password } = req.body ?? {};
  if (!username?.trim() || !password || password.length < 6) {
    return res.status(400).json({ error: '用户名必填，密码至少 6 位' });
  }
  try {
    const user = await prisma.user.create({
      data: { username: username.trim(), passwordHash: await bcrypt.hash(password, 10) },
    });
    res.status(201).json({ id: user.id, username: user.username });   // 绝不回传 hash
  } catch (e) {
    if (e.code === 'P2002') return res.status(409).json({ error: '用户名已被占用' });
    throw e;
  }
});

// POST /api/auth/login —— 验证通过 → 签发 token
router.post('/login', async (req, res) => {
  const { username, password } = req.body ?? {};
  const user = await prisma.user.findUnique({ where: { username: username ?? '' } });

  // 用户不存在与密码错误返回同一句话——不给攻击者「枚举用户名」的线索
  const invalid = { error: '用户名或密码错误' };
  if (!user) return res.status(401).json(invalid);
  const ok = await bcrypt.compare(password ?? '', user.passwordHash);
  if (!ok) return res.status(401).json(invalid);

  const token = jwt.sign(
    { sub: String(user.id), username: user.username },   // payload：只放非机密标识
    JWT_SECRET,
    { expiresIn: '2h' },                                 // 短有效期是自我保护
  );
  res.json({ token });
});

export default router;
```

**第三步：验证中间件——把「谁在请求」挂进 req**。登录是换取身份，后续受保护路由都要核对凭证：

```js
// middleware/auth.mjs
import jwt from 'jsonwebtoken';

export function requireAuth(req, res, next) {
  const header = req.headers.authorization ?? '';        // "Bearer xxx.yyy.zzz"
  const token = header.startsWith('Bearer ') ? header.slice(7) : null;
  if (!token) return res.status(401).json({ error: '缺少凭证' });

  try {
    const payload = jwt.verify(token, process.env.JWT_SECRET);   // 验签名 + 验过期
    req.user = { id: Number(payload.sub), username: payload.username };  // 挂进 req
    next();
  } catch {
    // TokenExpiredError / JsonWebTokenError 都流到这里
    return res.status(401).json({ error: '凭证无效或已过期' });
  }
}

// app.mjs 挂载：auth 路由公开，todos 路由整体受保护
import authRouter from './routes/auth.mjs';
import { requireAuth } from './middleware/auth.mjs';
app.use('/api/auth', authRouter);
app.use('/api/todos', requireAuth, todosRouter);       // 挂在路由前的中间件对组内全部生效
```

**受保护路由拿到身份**：中间件挂进 `req.user` 后，业务路由直接用——「我的待办」从全局数据变成按用户过滤：

```js
// routes/todos.mjs 里所有查询带上用户过滤
app.get('/', async (req, res) => {
  const todos = await prisma.todo.findMany({
    where: { userId: req.user.id },          // schema 里 Todo 加 userId 关联后
    orderBy: { id: 'asc' },
  });
  res.json(todos);
});

// 写操作同理：create 时 data: { title, userId: req.user.id }
// update/delete 的 where 条件加 userId——防止「改/删别人的数据」（水平越权，安全课的靶点）
```

**curl 全链路验证**：

```bash
curl -X POST localhost:3000/api/auth/register -H "Content-Type: application/json" \
     -d '{"username":"zhang","password":"123456"}'
curl -X POST localhost:3000/api/auth/login -H "Content-Type: application/json" \
     -d '{"username":"zhang","password":"123456"}'          # → {"token":"eyJhbGci..."}
TOKEN=eyJhbGci...                                           # 存下来
curl localhost:3000/api/todos -H "Authorization: Bearer $TOKEN"
curl localhost:3000/api/todos                               # 不带 token → 401
curl -i localhost:3000/api/todos -H "Authorization: Bearer 篡改过的token"   # → 401（签名校验拦截）
```

## 常见坑

1. **坑 1：JWT_SECRET 写死在代码或提交进仓库**。密钥入库 = 任何人可签发任意身份的 token，鉴权形同虚设。放环境变量，泄露后换密钥即可使全部旧 token 失效。
2. **坑 2：往 payload 塞机密信息**。JWT 三段可解码、仅防篡改不加密——密码、手机号放 payload 等于明文公开（jwt.io 解码亲眼看一遍）。
3. **坑 3：401 与 403 混用**。401 =「没登录/凭证无效」（请先登录），403 =「登录了但没权限」（这是管理员接口）。语义分清，前端才能正确引导。
4. **坑 4：登录失败提示太贴心**。「用户不存在」和「密码错误」分开说，等于帮攻击者先扫出有效用户名再集中爆破密码——统一为「用户名或密码错误」。
5. **坑 5：只验证 token 不验证归属**。改/删操作 where 条件只按 id，不带 userId 过滤——登录用户 A 用 B 的资源 id 就能越权操作。所有写操作的查询条件必须带身份过滤。
6. **坑 6：token 有效期给一年**。长期 token 泄露后长期有效且 JWT 难作废——API 场景 2~24h 常规，刷新续期（refresh token 机制）进阶再学。

## 小练习

1. 跑通主线：注册 → 登录拿 token → 带与不带 token 访问 /api/todos 各一次 → 篡改 token 的一位字符再试（签名校验为什么能发现？）。
2. 把签发的 token 粘到 jwt.io 解码，记录 header/payload 内容；再等 token 过期后请求一次，观察 catch 分支返回。
3. 给 Todo 加 `userId` 关联（schema + migrate），实现「每个用户只看到/操作自己的待办」；注册两个用户互相验证隔离。
4. 用 Node 脚本实测 bcrypt 成本：分别用 rounds=10/12/14 各 hash 一次，`console.time` 记录耗时——用数据理解「慢是特性」，并写出你选轮数的判断依据。
5. 思考题：JWT「无状态可扩容」与 Session「可随时踢人」各牺牲了什么？如果你的 API 出现「泄露的 token 必须立即作废」需求，写出至少一种补救方案（提示：服务端维护黑名单/版本号字段）。
