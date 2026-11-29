---
id: l-redis-cache
slug: redis-cache
title: 缓存三大模式与三大故障
difficulty: 3
estMinutes: 85
tags: [Redis, 缓存, 高可用]
summary: Cache-Aside 怎么写才不出竞态、缓存穿透/击穿/雪崩各自怎么防——用 Node + Express 把缓存层真的加上，故障注入逐个复现。
updated: 2026-11-29
resources:
  - id: r-redis-caching
    title: Redis 官方 · Cache Aside Pattern
    url: https://redis.io/docs/latest/develop/use/client-side-caching/
    type: doc
    difficulty: 3
    note: 官方缓存模式文档；本篇的流程图与它对齐。
  - id: r-node-ioredis
    title: ioredis（Node 生态主流 Redis 客户端）
    url: https://github.com/redis/ioredis
    type: doc
    difficulty: 2
    note: Node 里连 Redis 的事实标准客户端，本篇代码用它。
---

> 一句话定义：缓存的正确姿势是 Cache-Aside（应用自己维护读写两路），三大故障各有一招——穿透堵源头（空值/布隆）、击穿插旗（互斥重建）、雪崩错峰（TTL 加随机）；先复现故障再修，记忆才扎实。

## 概念讲解

**Cache-Aside：应用层缓存的标准读写流程**。Redis 不自动同步数据库——「什么时候读库、什么时候写缓存」由你的应用代码决定：

```text
读路径：
  应用 → 查缓存 ──命中──→ 直接返回（99% 的请求到这就结束了）
            │未命中
            ▼
         查数据库 → 写回缓存（带 TTL）→ 返回

写路径：
  应用 → 更新数据库 → 删除缓存（不是更新缓存！）
```

为什么写路径是「删缓存」而不是「更新缓存」？两个理由：更新缓存可能在数据多次变更中做无用功（写十次没人读，缓存更新十次）；并发下「更新缓存」的时序问题更复杂。**删除让缓存下次读时按需重建**——简单且天然一致。

读路径的代码骨架（Node + ioredis 接在上一门课的 Express API 上）：

```js
import Redis from 'ioredis';
const redis = new Redis();                     // 默认 127.0.0.1:6379

const TTL = 600;                               // 缓存 10 分钟
const keyOf = (id) => `cache:course:${id}`;

app.get('/api/courses/:id', async (req, res, next) => {
  try {
    const key = keyOf(req.params.id);
    // 1. 先查缓存：命中的请求根本不碰数据库
    const cached = await redis.get(key);
    if (cached) return res.json(JSON.parse(cached));

    // 2. 未命中 → 查数据库 → 写回缓存
    const course = await prisma.course.findUnique({ where: { id: Number(req.params.id) } });
    if (!course) return res.status(404).json({ error: 'not found' });
    await redis.set(key, JSON.stringify(course), 'EX', TTL);
    res.json(course);
  } catch (e) { next(e); }
});

// 写接口：更新数据库后删缓存
app.patch('/api/courses/:id', async (req, res, next) => {
  try {
    const course = await prisma.course.update({
      where: { id: Number(req.params.id) },
      data: req.body,
    });
    await redis.del(keyOf(req.params.id));     // ← 写路径的灵魂这一行
    res.json(course);
  } catch (e) { next(e); }
});
```

先记住这个骨架，再看它防不住什么——**三大故障都是这个骨架的裂缝**。

**故障一：缓存穿透——查「根本不存在的数据」**。请求 id=-1（攻击者伪造），缓存永远没有、数据库永远空查，缓存层形同虚设——每次恶意请求都直穿数据库。两种防线：

```js
// 防线 1：空值缓存——「不存在」也缓存一下（短 TTL）
const NULL_TTL = 30;
let course = await prisma.course.findUnique({ where: { id } });
if (!course) {
  await redis.set(key, JSON.stringify(null), 'EX', NULL_TTL);   // 30 秒内重复攻击被缓存挡住
  return res.status(404).json({ error: 'not found' });
}

// 防线 2：入口参数校验——id 必须是正整数，-1 直接 400
if (!Number.isInteger(id) || id <= 0) return res.status(400).json({ error: 'bad id' });
// 大规模场景再加布隆过滤器（快速判断「这个 id 大概率不存在」直接拒绝）——概念了解即可
```

**故障二：缓存击穿——某个热点 key 过期瞬间**。百万 QPS 打着同一个热 key，它 TTL 到期的瞬间，成千上万个请求同时未命中、同时查库、同时写缓存——数据库瞬间被打爆（缓存没挡住，雪崩式回源）。经典解法：**互斥重建（加锁）**——只让一个请求去查库重建，其他请求短暂等待或返回旧值：

```js
async function getWithLock(key, ttl, loader) {
  let val = await redis.get(key);
  if (val) return JSON.parse(val);

  const lockKey = `lock:${key}`;
  // SET NX：只有一个请求能设置成功（单线程原子性）
  const locked = await redis.set(lockKey, '1', 'EX', 10, 'NX');
  if (!locked) {
    // 没抢到锁：稍等重试（生产可换返回旧值/降级策略）
    await new Promise(r => setTimeout(r, 50));
    return getWithLock(key, ttl, loader);          // 重试：大概率这时缓存已被第一个请求重建好
  }
  try {
    val = await loader();                          // 抢到锁的这一个人查库重建
    await redis.set(key, JSON.stringify(val), 'EX', ttl);
    return val;
  } finally {
    await redis.del(lockKey);                      // 用完必须放锁
  }
}
// 热点数据再加「逻辑过期」变体：value 里自带过期时间，过期后异步重建、期间返回旧值——零等待
```

`SET NX`（NX = Not eXists）是分布式锁的地基，Redis 课的实战模式篇会把它展开成完整分布式锁。

**故障三：缓存雪崩——大批 key 同时过期**。凌晨零点批量导入的缓存都设了 EX 3600，7 点整集体过期，所有请求同一秒回源——数据库被「同一时刻」的洪峰淹没。解法出人意料地简单：**TTL 加随机抖动，错峰过期**：

```js
const TTL = 3600 + Math.floor(Math.random() * 600);   // 3600~4200 秒：过期点被打散
```

配套手段：热点数据预热（上线前主动把热 key 灌进缓存）；缓存层挂了别把流量裸奔放过去（限流兜底，响应 Redis 课实战篇）。

**一致性：删缓存也有竞态窗口**。严格说 Cache-Aside 不是强一致：「更新库 → 删缓存」两步之间若有读请求进来（读到旧缓存、即将写回），可能把旧值写回。概率低但存在；要求更高的场景用延迟双删（写后延迟几百毫秒再删一次）或订阅数据库 binlog 异步删（Canal 类方案）。**先建立直觉：缓存一致性的目标是「最终一致 + 尽量短的窗口」，不是分布式事务级别的强一致**——为极端场景上重武器之前，先问业务能不能容忍秒级旧数据。

## 跟做主线：故障注入三连

给上一门课的 Express API 加缓存层后，逐个复现故障（前提：写一个返回随机课程、模拟慢查询的路由 `await sleep(500)`）：

```bash
# 复现穿透：恶意 id 打 50 次，观察数据库慢查询日志 50 条
for i in $(seq 1 50); do curl -s localhost:3000/api/courses/-1 > /dev/null; done
# 加空值缓存 + 参数校验后重打：数据库慢查询日志 0~1 条

# 复现击穿：把热 key TTL 手动清掉，同时并发 100 请求观察数据库连接峰值
redis-cli DEL cache:course:1
for i in $(seq 1 100); do curl -s localhost:3000/api/courses/1 > /dev/null & done
# 加互斥锁后重打：数据库查询 1 次

# 复现雪崩：灌 100 个 key 同一 TTL，等过期瞬间并发打全量
# 加 TTL 抖动后：回源曲线从「一根针」变成平缓直线
```

三个实验做下来，故障名称不再是背书——你亲手制造过、亲眼修好过。

**缓存键设计：命名规范与失效策略**。缓存键是「缓存的 API」——命名混乱的缓存体系三个月后没人敢动：

```text
命名规范（与数据结构篇的 key 纪律一致）：
  cache:{业务}:{实体}:{id}     cache:course:123
  多维度查询分开记             cache:courses:page:1:size:20:sort:hot
  版本位预留                   cache:v2:course:123（结构变更时切版本，旧键自然过期）

失效策略的两层搭配：
  TTL：兜底刷新（防「永远旧数据」，也是雪崩抖动的载体）
  主动 DEL：写操作后立即可见（Cache-Aside 的写路径）
  两层缺一：只有 DEL 没有 TTL → 写路径遗漏处旧数据永存；
           只有 TTL 没有 DEL → 更新后最长要等一个 TTL 才可见
```

```python
# 一个工程化的缓存键生成器（防手拼 key 出错）
def cache_key(*parts: str) -> str:
    return 'cache:' + ':'.join(str(p) for p in parts)
# cache_key('course', 123)        → cache:course:123
# cache_key('courses', 'page', 1) → cache:courses:page:1
# 集中生成的好处：命名规范只有一处实现、重构时全局可搜
```

键设计里还有一条反直觉经验：**缓存键不要包含「会频繁变化的排序参数」**（如时间戳、随机种子）——命中率会暴跌到没有意义；排序类变化要么不缓存要么归并到有限的枚举值（sort: hot/new/price 三种）。

## 常见坑

1. **坑 1：写路径「更新缓存」**。并发下新旧值覆盖顺序不可控，且冷数据白白多写。标准动作：更新库后 DEL，读时按需重建。
2. **坑 2：缓存 JSON.stringify 之后存的还是对象**。`redis.set(key, course)` 传对象会被隐式转 "[object Object]"——存之前必须序列化、读之后必须 parse。
3. **坑 3：TTL 一刀切**。所有 key 同 TTL = 等着雪崩。基础 TTL + 随机抖动是默认习惯；热点数据单独更长 TTL + 主动刷新。
4. **坑 4：只有穿透想到布隆过滤器**。先用成本最低的两招（参数校验、空值缓存）解决 90% 的穿透；布隆过滤器引入复杂度（误判率、重建），量级不到不着急上。
5. **坑 5：锁忘了 finally 释放**。重建过程抛异常，锁 key 10 秒后才自动过期（EX 必须设！）——期间所有请求都在等。锁一定要有过期时间 + finally 删除。
6. **坑 6：把缓存一致性当强一致做**。为「删缓存后 100ms 内可能读到旧值」上分布式事务，复杂度爆炸。先确认业务容忍度，绝大多数场景「删缓存 + 合理 TTL」就是终点。
7. **坑 7：多级缓存（本地+Redis）一致性想当然**。本地缓存让失效更复杂——Redis DEL 后各实例的本地缓存仍是旧值，需要广播失效（pub/sub 或版本号校验），上多级缓存前先确认真的需要那 1ms。

## 小练习

1. 给 API 接入 ioredis 缓存层，curl 验证：首次请求（未命中）→ 二次请求（命中，观察耗时骤降）→ PATCH 更新 → 再 GET（新值）。
2. 跑通三大故障注入实验，每项记录「修复前/修复后」的数据库请求数对比（开 Prisma 日志或加一个计数中间件统计）。
3. 实现互斥锁版本 getWithLock，故意在 loader 里抛异常，观察锁是否被 finally 释放、后续请求是否恢复正常。
4. 给本课的「课程列表」接口加缓存，思考与「课程详情」缓存的一致性联动：更新课程后两者都要失效——写出你的失效策略。
5. 思考题：Cache-Aside「先更新库再删缓存」与「先删缓存再更新库」两种顺序各自的竞态窗口是什么？为什么业界默认选前者？（提示：考虑哪种顺序下旧值更容易被写回、概率各多大。）
6. 缓存键改造：把项目里手拼的缓存键全部换成 cache_key() 生成器，然后用 SCAN 盘点改动后的 key 命名分布——验收「规范命名可被工具解析」
