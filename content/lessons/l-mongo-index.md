---
id: l-mongo-index
slug: mongo-index
title: 索引、explain 与副本集：让查询快起来
difficulty: 3
estMinutes: 80
tags: [MongoDB, 索引, 高可用]
summary: explain 三种模式看清「扫了全表还是走了索引」、复合索引的 ESR 顺序、唯一索引与 TTL 索引的妙用——末尾补齐副本集与事务的最小认知。
updated: 2026-11-29
resources:
  - id: r-mongo-index
    title: MongoDB 官方 · Indexes
    url: https://www.mongodb.com/docs/manual/indexes/
    type: doc
    difficulty: 3
    note: 索引类型与 ESR 原则的权威出处。
  - id: r-mongo-explain
    title: MongoDB 官方 · explain 结果解读
    url: https://www.mongodb.com/docs/manual/reference/explain-results/
    type: doc
    difficulty: 3
    note: 本篇 explain 部分的延伸阅读，生产排障时回来查。
---

> 一句话定义：索引 = 额外维护的有序查找结构（B 树），把「全集合扫描」换成「树定位」；explain 的 COLLSCAN/IXSCAN 两个字段名就是性能体检报告——**先 explain、再建索引、再用 ESR 设计复合索引**。

## 概念讲解

**为什么没索引就慢**。`db.posts.find({ author: '张三' })` 在百万集合上没有索引 = 逐篇文档检查（COLLSCAN）；有索引 = 从有序结构直接定位（IXSCAN）。与 MySQL 索引同宗同源——**索引是查询性能的第一杠杆，也是写性能的税**（每建一个索引，写入都要多维护一份）。

```javascript
// 建索引
db.posts.createIndex({ author: 1 })            // 单字段升序（-1 降序）
db.posts.createIndex({ author: 1, createdAt: -1 })   // 复合索引
db.users.createIndex({ username: 1 }, { unique: true })    // 唯一索引（业务约束！）
db.sessions.createIndex({ createdAt: 1 }, { expireAfterSeconds: 86400 })   // TTL 索引：自动清理
db.posts.createIndex({ title: 'text' })        // 全文索引（简单搜索场景）

// 看现有索引与大小
db.posts.getIndexes()
db.posts.totalIndexSize()
```

TTL 索引是 Redis 课「过期数据」的 MongoDB 版——会话、临时令牌、日志文档按时间自动删除，一行配置替代定时清理脚本。

**explain：先体检，再吃药**。任何慢查询的第一步动作都是 explain：

```javascript
db.posts.find({ author: '张三' }).explain('executionStats')
// 三个关键读法：
// winPlan / stage: 'COLLSCAN'   → 全集合扫描（没索引，要建）
// stage: 'IXSCAN' + indexName   → 走了哪个索引
// executionStats.totalDocsExamined vs nReturned   → 检查了多少、返回了多少——比值越接近 1 越健康
```

```text
体检报告解读：
COLLSCAN + examined=1,000,000, nReturned=5     → 扫百万回五条：病了，建索引
IXSCAN + examined=5, nReturned=5               → 查五条检五条：健康
IXSCAN + examined=50,000, nReturned=5          → 走了索引还是扫五万：索引选择性问题/复合键序不对
```

三种 explain 模式：`queryPlanner`（只看计划）、`executionStats`（真执行给数据，日常用）、`allPlansExecution`（对比所有候选计划，疑难杂症用）。

**复合索引的 ESR 顺序**。等值过滤（Equality）、排序（Sort）、范围（Range）——复合索引字段按 **E → S → R** 排：

```javascript
// 查询：author = '张三'（等值），按 createdAt 排序，views > 100（范围）
db.posts.createIndex({ author: 1, createdAt: -1, views: 1 })   // E S R ✓
// 排错示范：{ views: 1, author: 1 } —— R 在 E 前，排序无法利用索引（内存排序 SORT 阶段出现）
```

验证方式：explain 输出里出现 `SORT` 阶段 = 排序没吃到索引（内存排序，数据多就慢）；IXSCAN 后直接顺序读 = 排序免费。**索引设计是「为查询模式设计」**：列出发热的查询，逐条配索引，用 explain 验证——而不是「可能有用就建一堆」。

**索引设计工作流：从查询清单到索引清单**。真实项目的索引不是「想到一个建一个」，而是把全站查询列成清单再统一设计——这节走一遍完整流程：

```text
第 1 步：盘点发热查询（从路由层/慢日志收集）
  Q1: 商品列表页  { category, status: 'on' }   sort: createdAt -1   每 request 都跑
  Q2: 商品详情    { _id }                                          每 request 都跑
  Q3: 用户订单    { userId, status }            sort: createdAt -1
  Q4: 搜索        { title: /前缀/ }             （正则锚定开头）
  Q5: 后台统计    { createdAt: 范围 }           每天一次，低频

第 2 步：逐条配索引（ESR）
  Q1 → { category: 1, status: 1, createdAt: -1 }        E E S
  Q2 → _id 自带
  Q3 → { userId: 1, status: 1, createdAt: -1 }          E E S
  Q4 → { title: 1 }                                     前缀锚定正则可吃索引
  Q5 → 复用 Q1 的索引？不行（前导键不同）——低频查询可接受 COLLSCAN 或单独建

第 3 步：验证与合并
  每条建完跑 explain：确认 IXSCAN + 无 SORT + examined/nReturned 接近 1:1
  合并检查：Q1 与 Q3 的索引前导键不同不能合并；status 的等值过滤在不同位置
  ——ESR 里 status 是 E（等值）所以放在排序前；若它是范围过滤就得挪到 S 后

第 4 步：上线后持续审计
  $indexStats 看每个索引的实际命中次数——从未命中的索引（写放大白付）删掉
```

```javascript
// 审计命令：找「零命中索引」
db.products.aggregate([{ $indexStats: {} }, { $match: { 'accesses.ops': { $lt: 10 } } }])
// 返回几乎没被用过的索引——删除候选（写多读少的集合尤其要定期做）
```

这套流程把「索引设计」从玄学变成清单作业：**查询清单 → ESR 映射 → explain 验证 → 命中审计**，四步每步都有可执行的产出物。

**索引的写代价：不是免费的午餐**。每个索引都是一棵要随写入同步维护的 B 树——写入时每建一个索引就多一份 B 树插入，索引还占内存（工作集的一部分被挤出去）：

```text
经验法则：
  读多写少的集合（商品/配置/内容）→ 索引放开建（收益 >> 代价）
  写多读少的集合（日志/流水/埋点）→ 索引能省则省（每多一个都是写放大）
  大字段建索引要节制（索引键也占空间，超长字符串/大数组慎用）

监控写放大：db.posts.stats() 看 indexSizes；写入延迟突增先查「最近是不是加了索引」
```

这条代价认知反过来也解释了为什么 $indexStats 审计（上节流程第 4 步）值得做——僵尸索引白吃写放大与内存。

**事务：4.0+ 的多文档一致性**。单文档更新天然原子（一条 updateOne 改多个字段不会半途状态）；跨文档要原子时用事务：

```javascript
const session = client.startSession();
try {
  await session.withTransaction(async () => {
    await db.accounts.updateOne({ _id: a }, { $inc: { balance: -100 } }, { session });
    await db.accounts.updateOne({ _id: b }, { $inc: { balance: 100 } }, { session });
  });
} finally {
  await session.endSession();
}
```

但记住上一章的结论：**事务是昂贵逃生舱**——转账类跨文档场景用事务；能用单文档表达的一致性（嵌入建模）优先用单文档。

**副本集：高可用与读写分离的最小认知**。生产部署 MongoDB 默认形态是副本集（一主两从）：

```text
Primary（主）：接收全部写入，写操作记 oplog（操作日志）
Secondary（从）：实时回放 oplog 保持同步；主挂了自动选举新主（几秒内）
读策略：primary（默认，强一致）→ secondaryPreferred（从库读，报表/备份分流）
```

认知三件事即可：**写入要到主库**（从库读可能读到几毫秒前的旧数据，读己之写要小心）；**自动故障转移是它最大的价值**（单节点挂掉服务不中断）；**oplog 就是副本集的事务日志**（同步延迟看 oplog 积压）。分片（Sharding，海量数据水平拆分）属于进阶，先知道它解决「单机容量/吞吐上限」问题即可。

## 跟做主线：索引实验三连

```javascript
// 准备 10 万条数据
for (let i = 0; i < 100000; i++) {
  db.posts.insertOne({ author: 'user' + (i % 100), createdAt: new Date(),
                       views: Math.floor(Math.random() * 1000), title: 'post' + i });
}

// 实验 1：无索引 vs 有索引
db.posts.find({ author: 'user5' }).explain('executionStats')
// 记录：stage COLLSCAN，totalDocsExamined=100000，ms≈几十
db.posts.createIndex({ author: 1 })
db.posts.find({ author: 'user5' }).explain('executionStats')
// 记录：stage IXSCAN，totalDocsExamined=1000，ms≈个位数——快一个数量级

// 实验 2：排序吃没吃索引
db.posts.find({ author: 'user5' }).sort({ createdAt: -1 }).explain('executionStats')
// 现有索引 {author:1} 排序方向不符 → 输出里有 SORT 阶段（内存排序）
db.posts.dropIndex('author_1')
db.posts.createIndex({ author: 1, createdAt: -1 })             // E S 顺序
db.posts.find({ author: 'user5' }).sort({ createdAt: -1 }).explain('executionStats')
// SORT 阶段消失——排序免费了

// 实验 3：唯一索引作为业务约束
db.users.createIndex({ username: 1 }, { unique: true })
db.users.insertOne({ username: 'zhang' })
db.users.insertOne({ username: 'zhang' })    // E11000 duplicate key error——数据库层兜底防重
```

三个实验跑完建立肌肉记忆：**慢查询三步走**——explain 看状态（COLLSCAN？SORT？examined/nReturned 比值？）→ 按查询模式建复合索引（ESR）→ 再 explain 验证。

## 常见坑

1. **坑 1：explain 只看有没有走索引**。走了索引但 examined/nReturned 比值巨大（选择性差）同样慢——比值才是健康指标。
2. **坑 2：索引按字段「堆」不按查询「配」**。十个单字段索引不如一条按 ESR 排好的复合索引；每个索引都是写放大，用不到的索引要删。
3. **坑 3：忘了 unique 索引是约束手段**。防重复靠数据库唯一索引兜底，不是应用层先查再插（并发窗口仍会重）——注册用户名、订单号这类字段标配。
4. **坑 4：TTL 索引配了过期秒数但字段不是日期类型**。TTL 依赖 BSON Date 字段，存字符串时间戳不会过期——静默失效，定期检查。
5. **坑 5：从库读到旧数据造成「读己之写」bug**。用户改完资料刷新页面看到旧值——这类操作读 primary；报表/爬虫分流到从库。
6. **坑 6：单文档天然原子被误解为「整个集合操作原子」**。updateMany 改 100 条文档，中途出错可能部分成功——批量操作要么幂等（可重跑），要么事务包住。
7. **坑 7：索引当「保险」乱建**。十个字段建十个单字段索引 = 十份写放大换一份查询收益——按 ESR 配复合索引，配合 $indexStats 审计删除僵尸索引。
8. **坑 8：正则查询未锚定**。`/xx/` 全表扫、`/^xx/` 走索引——搜索类接口上线前必须确认前缀锚定（或改用全文索引/专用搜索引擎）。
9. **坑 9：复合索引方向想当然**。单字段索引方向（1/-1）无所谓（B 树双向可扫），但复合索引的方向必须匹配排序组合——{a:1,b:-1} 无法服务 sort({a:1,b:1})。
10. **坑 10：explain 用 queryPlanner 就下结论**。它只给计划不执行——要看 totalDocsExamined/nReturned/ms 必须用 executionStats 模式，二者数字天差地别。

## 小练习

1. 跑通三个索引实验，记录每次 explain 的 stage/examined/nReturned/ms 四项指标变化。
2. 设计「订单列表页」索引：查询条件 userId 等值 + 按下单时间倒序 + 状态在集合内（提示：E=userId，S=createdAt，状态过滤评估放 E 还是单独）——写出索引定义并用 explain 验证 SORT 消失。
3. 给上一章的聚合报表加 explain 观察 $group 的代价（stage 列表里找 GROUP），并对比「先 $match 后 $group」与反序的耗时。
4. 实现 TTL 自动清理实验：sessions 集合插 10 条带 createdAt 的文档，建 expireAfterSeconds=60 的 TTL 索引，观察一分钟后文档消失。
5. 思考题：「为查询模式配索引」与 MySQL 课「先设计查询再设计表」是不是同一思想？在 MongoDB 里，嵌入建模（文档形状）与索引设计如何相互影响？
