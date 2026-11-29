---
id: l-redis-structures
slug: redis-structures
title: Redis 数据结构：五大类型与选型直觉
difficulty: 2
estMinutes: 80
tags: [Redis, 缓存]
summary: Redis 不只是「key 存字符串」——string/list/hash/set/zset 各自适配哪类业务、命令怎么读输出、过期时间怎么配，用 redis-cli 逐个跑一遍建立手感。
updated: 2026-11-29
resources:
  - id: r-redis-docs
    title: Redis 官方文档
    url: https://redis.io/docs/latest/
    type: doc
    difficulty: 2
    note: 命令权威参考；本篇五个类型的核心命令页值得收藏。
  - id: r-redis-try
    title: Redis 在线试用（redis.io 终端）
    url: https://redis.io/try-free/
    type: tool
    difficulty: 1
    note: 不装本地环境也能跑完本篇全部命令。
---

> 一句话定义：Redis 是「内存中的多结构键值库」——value 不止字符串，还有列表、哈希、集合、有序集合五种形态；**选对结构 = 选对算法**，90% 的「Redis 怎么设计」问题都是「该用哪个结构」的问题。

## 概念讲解

**为什么需要 Redis？** 数据库的数据在磁盘上，每次查询都有 I/O 与索引查找成本；高频读取（热搜榜、会话、验证码）把数据库打爆是常见故障。Redis 把数据放内存，单机轻松十万级 QPS——它不是「替代数据库」，而是**挡在数据库前面的高速层**。代价：内存贵（存热数据，不是全量数据）+ 默认重启可能丢部分数据（下一篇讲持久化怎么控制）。

**装上就玩**：本地 `docker run -d -p 6379:6379 redis:7`（Docker 课会细讲），或用在线试用终端。进入 `redis-cli` 后五大类型逐个跑：

**1. String：不只是字符串——最常用的原子计数器**：

```bash
SET user:1001:name "张三"           # SET key value
GET user:1001:name                  # "张三"
SET captcha:13900000000 "8364" EX 300   # EX 300：300 秒后自动过期（TTL）
TTL captcha:13900000000             # 剩余秒数；-2 已过期，-1 永不过期
INCR article:42:views               # 原子自增并返回新值（读改写一步完成，并发安全）
INCRBY article:42:views 10
DECR stock:iphone                   # 扣库存的骨架
```

`INCR` 的原子性值得停下理解：多个客户端同时 INCR，Redis 单线程逐条执行，**不存在「两个请求都读到 41 然后都写 42」的竞态**——这就是为什么计数、限流、分布式锁都爱用它。

**2. List：两端操作的队列——最新消息、简单队列**：

```bash
LPUSH msg:queue "任务A"             # 左端进
RPUSH msg:queue "任务B"             # 右端进
LRANGE msg:queue 0 -1               # 全量查看（0 -1 表示头到尾）
LLEN msg:queue                      # 长度
LPOP msg:queue                      # 左端出（消费）
BRPOP msg:queue 5                   # 右端阻塞式出：空了等最多 5 秒——消费者模式
LTRIM msg:queue 0 99                # 只留前 100 条：最新动态的固定窗口
```

**3. Hash：对象字段存取——不用序列化整个对象**：

```bash
HSET user:1001 name "张三" age 20 city "北京"
HGET user:1001 name                 # "张三"——只取一个字段
HGETALL user:1001                   # 全部字段
HINCRBY user:1001 age 1             # 对字段做原子自增
HDEL user:1001 city
```

对比 String 存 JSON：Hash 能改单字段（不用读-改-写整个 JSON）、但取「整个对象」要 HGETALL（大 Hash 慢）。**对象字段经常单独读写选 Hash；整体读写、结构嵌套复杂选 String+JSON**。

**4. Set：无序去重集合——共同关注、抽奖、黑白名单**：

```bash
SADD follow:1001 2001 2002 2003     # 用户 1001 关注的人
SADD follow:2001 1001 2002
SINTER follow:1001 follow:2001      # 交集：共同关注！
SISMEMBER follow:1001 2002          # 是否关注（O(1) 判断，黑白名单）
SPOP lottery:pool                   # 随机弹出一个（抽奖）
SCARD follow:1001                   # 集合大小
```

SINTER 一条命令算交集是数据库做不了的（要 group/join 后内存去重）——「关系计算」场景直接想到 Set。

**5. ZSet：带分数的有序集合——排行榜的本命结构**：

```bash
ZADD rank:math 92 "张三" 85 "李四" 97 "王五"    # score member
ZINCRBY rank:math 8 "李四"                     # 李四 85→93
ZRANGE rank:math 0 2 REV                       # 分数前三名（REV 逆序=从高到低）
ZREVRANK rank:math "李四"                      # 李四的名次（0-based 从高往低数）
ZSCORE rank:math "张三"                        # 查分数
```

排行榜的三个经典需求（前 N 名、查某人名次、更新分数后名次自动变）全部 O(log N) 原生支持——换 MySQL 要 ORDER BY + 全表扫描 + 排序字段同步，ZSet 是降维打击。

**选型决策表**（贴在脑子里）：

| 业务场景 | 结构 | 关键命令 |
|---|---|---|
| 缓存对象/JSON、计数器、验证码 | String | SET/GET/INCR + EX |
| 最新动态、简单任务队列 | List | LPUSH/BRPOP/LTRIM |
| 对象的单字段读写 | Hash | HSET/HGET/HINCRBY |
| 去重、共同关系、存在性判断 | Set | SADD/SINTER/SISMEMBER |
| 排行榜、延迟队列、范围排名 | ZSet | ZADD/ZREVRANGE/ZINCRBY |

**扩展结构三兄弟：知道有这回事**。五大结构之外，三个「专项特化」结构在面试与特定场景出现——先用一句话记结论，用得上再深挖：

```text
Bitmap（位图）：一个 key 当 10 亿个 bit 用——签到/在线状态的天级打点
  SETBIT u:1001:202611 29 1        # 第 29 位记 1（签到）
  BITCOUNT u:1001:202611           # 本月签到天数
  一亿用户一年的签到数据 ≈ 几十 MB——位级压缩的代价是只能存 0/1

HyperLogLog（HLL）：基数估算（去重计数）——「今日 UV」
  PFADD uv:2026-11-29 "user:1001" "user:1002"
  PFCOUNT uv:2026-11-29            # ~1 亿个不同用户只占 12KB，误差 ~0.8%
  不精确但便宜——报表级 UV 用 HLL，资金级计数用 INCR

GEO：地理坐标与附近查询——「附近的人/门店」
  GEOADD stores 116.48 39.99 "store:1"
  GEOSEARCH stores FROMLONLAT 116.48 39.99 BYRADIUS 5 km ASC
  底层是 ZSet（score 编码经纬度）——附近检索 O(log n)
```

选型直觉：**特化结构 = 「该场景下的极致压缩/极速查询」**——通用五大结构能做（Set 去重计数、ZSet 存坐标），但代价高一个数量级；数据量大到成本敏感时才切特化结构。

**key 命名与扫描纪律**。命名用冒号分层（`业务:对象:字段`，如 `user:1001:profile`），一眼可读且工具可解析。禁用 `KEYS *`——生产环境它是全量扫描，千万 key 时阻塞整个 Redis（事件循环同款问题）；替代品：

```bash
SCAN 0 MATCH user:* COUNT 100      # 游标分批扫描，不阻塞——生产遍历唯一正解
DEL user:1001:profile              # 删 key；大集合删除用 UNLINK（异步回收内存）
DBSIZE                             # key 总数（O(1) 计数器，不扫描）
```

**TTL 的批量视角**。五类结构的过期时间是「整个 key」粒度——Hash 里单个字段无法独立过期（HSET 不接受 EX）：

```text
需求：用户会话的每个字段独立过期 → Hash 做不到
解法：按「过期粒度」拆 key（user:1001:profile / user:1001:token 各自 SET EX）
或字段值里存过期时间戳，读时判断（软过期）
```

这是「选结构时先想过期粒度」的原因：需要字段级 TTL 的设计在 Hash 上是死路。

**Pipeline：批量命令的网络优化**。逐条命令 = 逐次网络往返（RTT），千条命令的初始化就是千次往返——Pipeline 把一批命令打包一次发送：

```python
# 逐条：1000 次网络往返（本地 0.1ms×1000，跨机房 5ms×1000 = 5 秒！）
for i in range(1000):
    r.set(f'key:{i}', i)

# Pipeline：1 次往返
pipe = r.pipeline()
for i in range(1000):
    pipe.set(f'key:{i}', i)
pipe.execute()                       # 打包发送、批量收结果
```

适用边界：**批量初始化/批量回填/批量校验**这类「大量小命令」场景收益巨大；但单条超大 value 的场景瓶颈在带宽不在 RTT，Pipeline 帮不了。它与事务（MULTI/EXEC）不同：Pipeline 只省网络不保证原子性——需要原子批量时才是 MULTI。

## 跟做主线：用五种结构搭「点赞 + 排行 + 计数」小系统

假设你做一个学习平台的后端（就当是 cs-study 的后端演练），Redis 该放哪些数据：

```bash
# 1. 课程访问计数（String 原子计数）
INCR course:dsa-basics:views
# 2. 课程详情缓存（String 存 JSON + 过期）
SET cache:course:dsa-basics '{"title":"数据结构与算法入门","lessonCount":9}' EX 600
# 3. 用户学习记录（Hash）
HSET progress:user:1001 "l-dsa-big-o" "done" "l-dsa-array-list" "done"
HLEN progress:user:1001                     # 该用户已完成篇数
# 4. 每日活跃用户（Set 去重统计）
SADD active:2026-11-29 "user:1001" "user:1002"
SCARD active:2026-11-29                     # 今日活跃数
# 5. 学习时长排行榜（ZSet）
ZINCRBY rank:week 45 "user:1001"            # 本周累计 45 分钟
ZREVRANGE rank:week 0 2 WITHSCORES          # 周榜前三（带分数）
ZREVRANK rank:week "user:1001"              # 我排第几
```

每条命令都在回答同一个问题：**这个数据长什么形状、会被怎么读写**——计数取原子性、关系取集合运算、排名取有序性。反过来看一个反例：用 String 存排行榜（`SET rank "user1:100,user2:90"`）→ 每次更新要读全量、解析、排序、写回——把 ZSet 的 O(log N) 工作自己用 O(N) 重做一遍还引入竞态。**结构选错，后面全是补丁**。

## 常见坑

1. **坑 1：KEYS * 上生产**。阻塞整个实例（百万 key 秒级卡死）。遍历一律 SCAN 游标分批；删除大 key 用 UNLINK。
2. **坑 2：缓存不设 TTL**。`SET` 忘 `EX` → 缓存永不更新，改了数据客户端一直拿旧值。缓存 key 必带过期时间（几十秒到几小时按业务定），过期重算就是缓存的刷新机制。
3. **坑 3：验证码/会话存了不设过期**。Redis 变成无限增长的垃圾场直到 OOM。临时数据（验证码、防重放 nonce）必须 EX + 合理 TTL。
4. **坑 4：把 Redis 当主存储**。缓存数据丢了要能从数据库重建；只有 Redis 有、数据库没有的数据（如纯计数）要考虑持久化策略（下一篇）。**Redis 的默认角色是「加速层」**。
5. **坑 5：大 Hash/Set/ZSet 无节制增长**。单个 key 存百万成员后 HGETALL/SMEMBERS 一次拉全量就是阻塞事故。大集合按业务拆 key（按月/按分片），读操作永远用范围命令（ZRANGE）而不是全量拉。
6. **坑 6：value 塞超大字符串**。单个 value 几 MB 后网络与内存都难受——对象大就拆字段（Hash）或只缓存必要子集。缓存「够用的一小片」，不是「整个世界的快照」。
7. **坑 7：把特化结构当精确工具用**。HLL 有 0.8% 误差、GEO 的距离是估算——资金、法律级场景不能用「估算型」结构，先用 Set/DB 精确算。
8. **坑 8：TYPE/OBJECT 命令不用**。接手陌生 Redis 时 `SCAN + TYPE` 摸清 key 分布（string 多还是 zset 多）是体检第一步——盲猜类型是排障大忌。

## 小练习

1. 用 docker 起一个 Redis（或用在线试用），把本篇五类结构的命令全部跑一遍，记录每条输出。
2. 跟做主线六组命令，然后故意「答错一次」：用 String 实现点赞计数（GET-1-SET 三步），两个终端同时执行观察最终值与 INCR 版本的差异——用数据理解原子性。
3. 设计「文章阅读量 + 点赞用户 + 热文周榜」三个数据，写出 key 命名、结构选择与读写命令，说明每处为什么选这个结构。
4. 用 SCAN 遍历你建的所有 key 并批量加 TTL（提示：SCAN + 逐条 EXPIRE），对比 KEYS 的输出；再故意在千万级场景思考两者的行为差异。
5. 思考题：「对象字段经常单独读写选 Hash、整体读写选 String+JSON」——除了读写模式，还要考虑什么因素（字段数、序列化成本、TTL 粒度）？给出你的完整决策清单。
6. Pipeline 实验：分别用逐条与 Pipeline 写入 1000 条测试数据，记录两种方式的耗时差（本地/远程各测一次）——量化「网络往返税」。
7. 特化结构体验：用 BITMAP 实现一个「月度签到表」（SETBIT/BITCOUNT），再用 HLL 统计一周 UV——各跑通后写一段「何时该用特化结构」的判断。
