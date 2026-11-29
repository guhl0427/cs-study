---
id: l-redis-patterns
slug: redis-patterns
title: 实战模式：分布式锁、限流与会话共享
difficulty: 3
estMinutes: 85
tags: [Redis, 分布式锁, 限流]
summary: SET NX EX 实现分布式锁的完整注意清单、INCR + TTL 做接口限流、多实例会话共享——三个「后端面试高频」模式在 Express 里的落地实现。
updated: 2026-11-29
resources:
  - id: r-redis-distlock
    title: Redis 官方 · 分布式锁（Distributed Locks）
    url: https://redis.io/docs/latest/develop/use/patterns/distributed-locks/
    type: doc
    difficulty: 3
    note: SET NX EX + 随机值防误删的官方正篇；RedLock 争议也在这一页。
  - id: r-redis-lua
    title: Redis Lua 脚本
    url: https://redis.io/docs/latest/develop/interact/programmability/lua-api/
    type: doc
    difficulty: 3
    note: 「多条命令原子执行」的进阶工具，本篇限流进阶段用到概念。
---

> 一句话定义：单线程 + 原子命令让 Redis 天然适合做「多进程/多机器之间的协调者」——分布式锁（SET NX EX + 随机值）、限流（INCR + EXPIRE）、共享会话（Session 集中存储），三个模式全部建立在「原子性」这一根柱子上。

## 概念讲解

**为什么需要分布式锁？** 一个实例时用代码里的互斥就够（Node 单线程内不会竞态）；部署 3 个实例后，「只允许一个进程做的事」（定时任务、防止重复处理消息）需要跨机器协调。数据库唯一索引、ZooKeeper 都能做锁，但 **Redis 的 `SET NX EX` 是成本最低的方案**：

```js
// 分布式锁的标准姿势：一条命令解决「加锁 + 防死锁 + 防误删」三个问题
const RELEASE_LUA = `if redis.call("get", KEYS[1]) == ARGV[1]
  then return redis.call("del", KEYS[1]) else return 0 end`;

async function acquireLock(redis, key, ttlMs) {
  const token = crypto.randomUUID();                 // 随机令牌：标识「这是我的锁」
  // NX：不存在才设置（抢锁）；PX：过期毫秒（防死锁——持有者崩溃锁也会自动释放）
  const ok = await redis.set(`lock:${key}`, token, 'PX', ttlMs, 'NX');
  return ok ? token : null;
}

async function releaseLock(redis, key, token) {
  // Lua 原子执行「值相等才删」：防止删掉别人的锁
  // （不用 Lua 的反例：GET 判断相等、再 DEL——两步之间锁恰好过期被别人抢走，DEL 误删）
  await redis.eval(RELEASE_LUA, 1, `lock:${key}`, token);
}

// 用法骨架
const token = await acquireLock(redis, 'nightly-report', 30000);
if (!token) return res.status(423).json({ error: '任务正在执行中' });   // 423 Locked
try {
  await runNightlyReport();
} finally {
  await releaseLock(redis, 'nightly-report', token);                 // finally 放锁！
}
```

三个设计点逐个说透：

1. **PX 过期时间防死锁**：持有者进程崩溃，锁自动过期释放——不然其他实例永远等不到锁。
2. **随机 token 防误删**：A 拿到锁但执行超长（超过 TTL），锁过期被 B 抢走；A 完成后直接 DEL 会把 B 的锁删掉。token 比对 + Lua 原子化封死这条缝。
3. **诚实边界**：这把锁「大概率正确」但不是绝对正确（超时误判、时钟漂移都是理论缝隙）——用 Redis 锁的场景应是「防重复执行」这类幂等友好任务；真正的资金级互斥要数据库唯一约束兜底（两层防线）。

**限流：INCR + EXPIRE 的固定窗口**。防刷接口的最低成本实现：

```js
// 固定窗口限流：每 IP 每分钟最多 30 次
async function rateLimit(redis, ip, limit = 30, windowSec = 60) {
  const key = `ratelimit:${ip}:${Math.floor(Date.now() / 1000 / windowSec)}`;
  const n = await redis.incr(key);                   // 原子 +1，返回当前计数
  if (n === 1) await redis.expire(key, windowSec);   // 第一个请求补 TTL
  return { allowed: n <= limit, remaining: Math.max(0, limit - n) };
}

// 挂成 Express 中间件
app.use('/api/', async (req, res, next) => {
  const { allowed, remaining } = await rateLimit(redis, req.ip);
  res.set('X-RateLimit-Remaining', String(remaining));
  if (!allowed) return res.status(429).json({ error: '请求过于频繁，稍后再试' });
  next();
});
```

两点工程注意：`INCR` 与 `EXPIRE` 是两步（第一步 incr 后进程崩溃会让 key 变成永久计数）——严格原子版用 Lua 合并两步或用 SET key 1 EX 60 NX + INCR 的组合；窗口边界问题（第 59 秒 30 次 + 第 61 秒 30 次 = 2 秒 60 次）用滑动窗口变体（ZSet 记时间戳）解决——**先固定窗口够不够，别一上来就上重武器**。

```bash
# 压测验证：同一 IP 连打 40 次，第 31 次应 429
for i in $(seq 1 40); do curl -s -o /dev/null -w "%{http_code} " localhost:3000/api/courses; done
# 200 200 ... 429 429
```

**会话共享：多实例下的登录态**。上一门课的 JWT 是无状态方案；传统 Session 方案在多实例部署下有新问题——Session 存在实例 A 的内存里，下次请求被负载均衡打到 B 就「没登录过」。解法：Session 集中存 Redis，实例间共享：

```js
// connect-redis：把 Express session 底仓换掉即可，业务代码零改动
import session from 'express-session';
import RedisStore from 'connect-redis';
import { Redis } from 'ioredis';

app.use(session({
  store: new RedisStore({ client: new Redis() }),    // ← 唯一的差异点
  secret: process.env.SESSION_SECRET,
  resave: false,
  saveUninitialized: false,
  cookie: { maxAge: 1000 * 60 * 60 * 24 },           // 会话 TTL 同步进 Redis（24h）
}));
```

Redis 存 Session 的额外红利：**主动踢人**——`DEL sess:用户id` 即可让指定用户立即下线（JWT 做不到的事），管理后台封禁账号、密码泄露应急都靠它。两种方案的选型判断在鉴权课对比过，这里补上「运维视角」的决策因子：多实例部署 + 需要主动作废 → Session+Redis；纯 API、扩容频繁 → JWT。

**模式通用心法**。回头看这三个模式，全是同一个套路的变体：

```text
需要「唯一执行权」 → SET NX EX（锁）
需要「次数上限」   → INCR + EXPIRE（限流/防重）
需要「跨进程共享状态」 → 集中存储（会话/配置缓存）

凡是「多实例协调」问题，先想 Redis 的原子命令能不能做——
单线程模型 = 天然的并发裁判。
```

## 幂等键：写操作的防重保险

限流防的是「次数超限」，还有一类高频问题是**重复提交**——用户双击下单按钮、网络重试、消息队列重复投递，都会让同一笔写操作被执行多次。Redis 的 SET NX 是防重的天然武器：

```python
async def create_order_with_idempotency(redis, user_id, idem_key, order_data):
    """idem_key：客户端为每次业务操作生成的唯一键（UUID），随请求携带"""
    lock_key = f"idem:order:{idem_key}"
    # SET NX EX：同一 idem_key 只有一个请求能抢到执行权
    acquired = await redis.set(lock_key, "processing", nx=True, ex=60)
    if not acquired:
        # 抢不到 = 重复请求：看是「正在处理」还是「已完成」
        prior = await redis.get(f"idem:done:{idem_key}")
        if prior:
            return json.loads(prior)          # 直接返回上次的结果（幂等响应）
        raise BusyError("订单正在创建中，请勿重复提交")

    try:
        order = await do_create_order(order_data)          # 真正的业务写库
        await redis.set(f"idem:done:{idem_key}",        # 结果缓存 24h：
                        json.dumps({"orderId": order.id}), ex=86400)
        return order
    finally:
        await redis.delete(lock_key)                    # 放锁（保留 done 记录）
```

```text
幂等键模式的三个要点：
1. key 的生成责任在客户端（UUID），同一操作重试时带同一个 key——后端才能识别「这是同一次」
2. 「进行中」与「已完成」两个状态分开记：进行中返回 409（busy），已完成直接重放结果
3. done 记录带 TTL（过期自动清理）——防重记录不是永久数据
```

这个模式与分布式锁共用 SET NX 原子性，但语义不同：**锁保护「并发互斥」（同一时刻一个执行者），幂等键保护「唯一执行」（整个生命周期一次）**——购物下单、支付回调、MQ 消费三类场景都需要它，面试里的「消息不重复消费」答案就是这里。

**排行榜的两个工程细节**。ZSet 基础命令之外，真实排行榜还有两个必答题：

```bash
# 细节 1：并列名次（同分同名次）
# ZREVRANK 给的是「位置序」（0,1,2,3...），同分用户名次应该相同。
# 通用解法：score 存「业务分 × 缩放 + 时间微调」——同分者先达到者排前
ZINCRBY rank:week 1 "user:1001"          # 业务分 +1
# 需要严格并列名次时：应用层读取整段分数相同的区间再归并名次
ZRANGE rank:week 0 -1 REV WITHSCORES     # 拉出后按分数分组编号（小榜可行，大榜分段算）

# 细节 2：分页与大榜裁剪
ZRANGE rank:week 100 109 REV             # 第 11 页（每页 10 条）——ZSet 范围分页原生支持
ZREMRANGEBYRANK rank:week 1000 -1        # 只保留前 1000 名——周榜清尾防无限增长
# 超出榜单范围的「我的名次」：小榜单 ZREVRANK 直接查；千万级用户改用
# 「分数分桶 + 桶内计数」的估算方案（进阶）
```

排行榜是 ZSet 的主场，但「并列语义、分页裁剪、清榜周期」这些工程细节决定它能不能真上线——**清榜定时器（每周一 ZREMRANGE 全清或换新 key）** 就是 timer 篇 timer 单元的经典用武之地。

## 常见坑

1. **坑 1：锁不设过期时间**。持有者一崩，锁永挂——所有实例永久等待。PX 必须设，且设为「正常执行时长的 2~3 倍」。
2. **坑 2：释放锁用 GET+DEL 两步**。窗口期误删他人的锁，互斥被击穿。释放必须 Lua 原子化（值相等才删）。
3. **坑 3：限流 INCR 后忘了 EXPIRE**。第一次请求后进程崩溃，计数 key 永久存在，IP 永久被限。Lua 合并或 `SET ... NX EX` 组合保证原子。
4. **坑 4：把 Redis 锁当绝对正确**。TTL 到期误释放、时钟漂移都是理论缝隙——资金级场景必须数据库唯一约束/乐观锁兜底，Redis 锁只是第一道闸。
5. **坑 5：429 不给 Retry-After**。限流响应不带恢复时间，客户端只能盲重试加重拥塞。带上 `Retry-After: 30` 与剩余额度头是基本礼仪。
6. **坑 6：Session 数据塞 Redis 忘了容量**。会话对象越存越大（塞购物车全量），百万用户的内存账单吓人。Session 只存标识与少量状态，业务数据回数据库。
7. **坑 7：幂等键由服务端生成**。服务端自己生成 key 等于没有防重——每次请求都是新 key。key 必须由客户端在同一业务操作的多次重试间保持不变。
8. **坑 8：限流只按 IP**。NAT/公司出口下大量用户共享一个 IP → 误伤；换成按 userId/接口组合的维度（多 key 取最严）更公平——限流维度是业务决策不是技术默认。
9. **坑 9：分布式锁的重入假设**。SET NX 锁不支持重入（同线程二次 acquire 会失败）——需要重入时换 RedLock/带 owner 计数的 Lua 实现，或者重构代码消除重入需求。
10. **坑 10：锁的 token 用时间戳**。两个进程同时启动拿到同一毫秒的时间戳 → 互删——token 必须是全局唯一值（UUID），时间戳有碰撞概率。

## 小练习

1. 实现分布式锁：两个终端同时 curl 一个「持锁 sleep 10 秒」的定时任务接口，第二个请求应得到 423；执行完成后锁释放。
2. 制造「超长执行」场景（sleep 超过 TTL），观察锁过期被其他实例获取后，原持有者 finally 释放时用 Lua 防误删——把误删路径的代码注释掉重跑一次，理解差异。
3. 跑通限流中间件压测实验，然后把窗口边界攻击做出来（用延时脚本踩 59 秒/61 秒），再实现 ZSet 滑动窗口版本对比。
4. 给上一门课的 Node 项目加 connect-redis 会话，启动两个不同端口实例验证登录态共享；再写一个 DELETE /api/sessions/:userId 演示「踢人」。
5. 思考题：锁、限流、会话三个模式都依赖「Redis 单线程原子性」——如果 Redis 集群化（数据分片到多节点），哪类模式会受影响？为什么？
6. 排行榜实战：实现「周榜自动清榜」——每周一 0 点把 rank:week 换新 key（RENAME/切版本）并 ZREMRANGEBYRANK 裁剪到前 1000，用定时任务脚本跑通，验证旧榜数据可回溯。
7. 幂等演练：给下单接口接入幂等键模式，用两个终端同时携带同一 idem_key 并发提交，验证「一个成功、一个拿到重放结果」
8. 综合：把锁/限流/幂等/会话四个模式接入同一个项目（如 Node 课的 todo-api），绘制一张「Redis 承担了哪些职责」的架构图——每个 key 的结构、TTL、淘汰容忍度标注清楚
