---
id: l-mongo-agg
slug: mongo-agg
title: 聚合管道：用 $group 与 $lookup 做报表
difficulty: 3
estMinutes: 85
tags: [MongoDB, 聚合, 数据分析]
summary: 聚合管道 = 数据流过一节节加工车间（$match → $group → $sort）；本篇用「博客统计报表」把 $match/$group/$sort/$lookup/$unwind 五节车间串成完整流水线。
updated: 2026-11-29
resources:
  - id: r-mongo-agg
    title: MongoDB 官方 · Aggregation Pipeline
    url: https://www.mongodb.com/docs/manual/aggregation/
    type: doc
    difficulty: 3
    note: 全部管道阶段的权威参考；本篇覆盖最常用的六个。
  - id: r-mongo-studio
    title: MongoDB Compass（官方 GUI）
    url: https://www.mongodb.com/products/tools/compass
    type: tool
    difficulty: 1
    note: 可视化聚合构建器——拖拽阶段就能生成语法，学写管道的好帮手。
---

> 一句话定义：聚合管道把「一次查询」变成「数据流水线」——文档依次流过 $match（筛）、$group（聚合）、$sort（排）等阶段，每阶段的输出是下一阶段的输入；复杂报表不再拉到应用层算。

## 概念讲解

**先建立管道直觉**。SQL 的 `SELECT author, COUNT(*) FROM posts GROUP BY author`，管道版本长这样——注意数据怎么一节节流：

```javascript
db.posts.aggregate([
  { $match: { deleted: false } },                    // 车间 1：筛（对应 WHERE）
  { $group: { _id: '$author', total: { $sum: 1 } } },// 车间 2：按作者分组计数（GROUP BY + COUNT）
  { $sort: { total: -1 } },                          // 车间 3：倒序
  { $limit: 10 },                                    // 车间 4：前 10 名
])
// 结果：[{ _id: '张三', total: 42 }, { _id: '李四', total: 18 }, ...]
```

```text
文档流：[100 篇文章] ──$match──→ [80 篇] ──$group──→ [6 组] ──$sort──→ [排序] ──$limit──→ [10 组]
```

三条工程纪律：**$match 尽量放最前**（先筛后算，数据量最小化，还能吃索引）；**每阶段只做一件事**（可读、可插拔）；**在 mongosh 里逐段调试**（把管道砍到只剩第一段，逐步往后加）。

**$group 的完整语法**：`_id` 是分组键（`'$字段名'` 取值，复合键用对象），累加器算指标：

```javascript
{ $group: {
    _id: '$author',                                   // 分组键：作者
    total:   { $sum: 1 },                             // 计数
    avgView: { $avg: '$views' },                      // 平均
    maxView: { $max: '$views' },                      // 最大
    titles:  { $push: '$title' },                     // 收集成数组（组内明细）
    firstAt: { $min: '$createdAt' },                  // 最早发文时间
} }
// 复合分组：按「作者+月份」分组 → _id: { author: '$author', month: { $substr: [{ $toString: '$createdAt' }, 0, 7] } }
```

**$lookup：管道里的 JOIN**。跨集合关联——引用建模（上一章的建模 B）靠它读回子数据：

```javascript
// posts（引用建模）关联 comments
db.posts.aggregate([
  { $match: { deleted: false } },
  { $lookup: {
      from: 'comments',          // 关联的集合
      localField: '_id',         // 本集合的连接键
      foreignField: 'postId',    // 对面集合的连接键
      as: 'comments',            // 结果挂到这个新字段（数组）
  } },
  { $addFields: { commentCount: { $size: '$comments' } } },   // 顺手加个派生字段
  { $sort: { commentCount: -1 } },
  { $project: { title: 1, author: 1, commentCount: 1 } },     // 收窄输出（对应 SELECT 列）
])
```

$lookup 对「一对多」自动产出数组——想展开成一行一条用 `$unwind`：

```javascript
db.posts.aggregate([
  { $unwind: '$comments' },        // 数组展平：一条评论一行（数组为空的文章会消失，可加 preserveNullAndEmptyArrays）
  { $group: { _id: '$comments.user', gaveComments: { $sum: 1 } } },   // 谁评论最多
  { $sort: { gaveComments: -1 } },
])
```

**其余常用六站：管道字典**。主力站之外，这几个阶段覆盖了剩余 90% 的日常需求——用法各一行，混搭无穷：

```javascript
// $addFields：不筛不排，只「加派生字段」（原样保留全部文档）
{ $addFields: { isHot: { $gt: ['$views', 1000] } } }

// $project：收窄/重命名/隐藏——对应 SQL 的 SELECT 列
{ $project: { title: 1, views: 1, _id: 0, postTitle: '$title' } }   // _id 默认 1，显式关掉

// $count：管道结果计数（等价 $group: {_id: null, n: {$sum: 1}} 的语法糖）
{ $count: 'total' }

// $sortByCount：分组+按组内数量倒排，一步到位
{ $sortByCount: '$author' }        // ≈ $group + $sort({count:-1}) 的复合快捷站

// $bucket：连续值分段统计（价格直方图）
{ $bucket: { groupBy: '$price', boundaries: [0, 50, 100, 200],
             default: '200+', output: { n: { $sum: 1 } } } }

// $replaceRoot：把嵌套文档提到顶层（配合 $lookup 的展开）
{ $replaceRoot: { newRoot: { $mergeObjects: ['$$_$root', '$$nested'] } } }
```

速记口诀：**addFields 加、project 收、count 数、sortByCount 排、bucket 分段、replaceRoot 换底**。写长管道时先想「数据形状要怎么变」，再从这六个里选对应变换——90% 的报表需求不需要超出这个字典。

**$facet：一次跑多个维度**。同一个输入并行流出多个分支——仪表盘接口的标配：

```javascript
db.posts.aggregate([
  { $facet: {
      byAuthor: [ { $group: { _id: '$author', n: { $sum: 1 } } }, { $sort: { n: -1 } }, { $limit: 5 } ],
      totalViews: [ { $group: { _id: null, sum: { $sum: '$views' } } } ],
      recent: [ { $sort: { createdAt: -1 } }, { $limit: 10 }, { $project: { title: 1 } } ],
  } },
])
// 一次往返返回三个报表块——省掉三次独立查询
```

**性能边界认知**：$lookup 与 $group 是管道里最贵的两站——$lookup 展开大集合、$group 全量聚合都吃内存（默认单管道阶段 100MB 上限，`allowDiskUse: true` 才允许溢出磁盘）。**报表级聚合可以接受，热路径（每次请求都跑）慎用**——高频查询的关联数据在写入时就维护好（冗余字段），这是文档库「用空间换读性能」的惯用法。

**管道与分页/计数的组合细节**。聚合管道的输出常要做分页接口，两个位置纪律值得单独记：

```javascript
// 分页：$sort 必须在 $skip/$limit 之前——顺序反了页内顺序不稳定
db.posts.aggregate([
  { $match: { deleted: false } },
  { $sort: { createdAt: -1 } },          // ① 先排定全局顺序
  { $skip: (page - 1) * size },          // ② 再跳页
  { $limit: size },                      // ③ 最后截断
])

// 总数与当页数据一次拿全（避免两次全量扫描）——$facet 双分支
db.posts.aggregate([
  { $match: { deleted: false } },
  { $facet: {
      total: [{ $count: 'n' }],                              // 分支 1：总数
      page:  [{ $sort: { createdAt: -1 } }, { $skip: 20 }, { $limit: 10 }],
  } },
])
// 一个往返返回 { total: [{n: 834}], page: [...] }——列表页接口的标准形态
```

**可吃索引的管道阶段**：开头的 $match 与 $sort 可以直接利用索引（与 find 同规则），一旦进入 $group/$lookup/$unwind 就无法再吃索引——所以「能靠索引解决的过滤绝不放进管道后半段」。

**可吃索引的管道阶段**：开头的 $match 与 $sort 可以直接利用索引（与 find 同规则），一旦进入 $group/$lookup/$unwind 就无法再吃索引——所以「能靠索引解决的过滤绝不放进管道后半段」。聚合管道是只读的，不参与事务。

## 跟做主线：博客统计报表三连

用同一份博客数据（posts + comments 两个集合）产出三个真实报表：

```javascript
// 报表 1：作者排行（发文数、总浏览、平均浏览）
db.posts.aggregate([
  { $match: { deleted: false } },
  { $group: { _id: '$author', posts: { $sum: 1 }, views: { $sum: '$views' },
              avg: { $avg: '$views' } } },
  { $sort: { views: -1 } },
])

// 报表 2：每篇文章的评论热度（$lookup + $size，不展开）
db.posts.aggregate([
  { $lookup: { from: 'comments', localField: '_id', foreignField: 'postId', as: 'cs' } },
  { $addFields: { heat: { $size: '$cs' } } },
  { $match: { heat: { $gt: 0 } } },
  { $sort: { heat: -1 } },
  { $limit: 10 },
  { $project: { title: 1, heat: 1 } },
])

// 报表 3：评论者活跃榜（$unwind 展开后分组）——针对引用建模的 comments 集合
db.comments.aggregate([
  { $group: { _id: '$user', n: { $sum: 1 }, lastAt: { $max: '$at' } } },
  { $sort: { n: -1 } },
])
```

```javascript
// 进阶挑战：热评率——把「文章浏览量」与「评论数」关联后算比值
db.posts.aggregate([
  { $lookup: { from: 'comments', localField: '_id', foreignField: 'postId', as: 'cs' } },
  { $addFields: { heat: { $size: '$cs' } } },
  { $match: { views: { $gt: 0 } } },
  { $addFields: { rate: { $divide: ['$heat', '$views'] } } },
  { $sort: { rate: -1 } },
  { $limit: 5 },
  { $project: { title: 1, views: 1, heat: 1, rate: 1 } },
])
```

写完三个报表再对照检查一遍纪律：$match 是否尽量靠前？每阶段是否单一职责？$project 是否收窄了输出？——这三问是聚合管道的 code review 清单。

## 常见坑

1. **坑 1：$group 忘了 $match 前置**。全量数据进分组，慢且吃内存。先筛后聚是性能铁律（还能命中索引）。
2. **坑 2：_id 分组键忘写 $**。`_id: 'author'` 是字符串字面量（全部分进一组），`_id: '$author'` 才是取字段值——新手第一名坑。
3. **坑 3：$unwind 掉空数组数据**。无评论的文章被 $unwind 静默丢掉，报表总数对不上——需要保留空档时加 `preserveNullAndEmptyArrays: true`。
4. **坑 4：热路径上跑重型管道**。每次列表请求都 $lookup + $group，延迟与 CPU 双爆。高频数据写入时冗余维护（存 commentCount 字段），报表级聚合留给后台/低频接口。
5. **坑 5：超 100MB 内存限制报错才想起 allowDiskUse**。先优化管道（提前 $match/$project 减数据量），真超了再 allowDiskUse——它是逃生舱不是默认配置。
6. **坑 6：管道太长不看中间产物**。六段管道出错了不知道哪段错——调试时逐段执行看输出形状（文档数量、字段名），从出错的那段开始修。
7. **坑 7：$project 里包含与排除混用**。`{ title: 1, views: 0 }` 直接报错（除 _id 外不能混用 1/0）——要么全列保留，要么全列排除，规则要先想清楚。
8. **坑 8：日期分组直接用原始字段**。createdAt 是 ISODate，直接 `$_id: '$createdAt'` 会按毫秒分组——用 $dateToString 格式化到「天/月」粒度才是报表语义。

## 小练习

1. 跑通三个报表；把报表 2 的 $lookup 结果用 $unwind 展开重写一遍，对比两种写法的输出形状与适用场景。
2. 实现报表 4：「按月份统计发文数与浏览量」（提示：分组键用日期表达式 $dateToString 格式化 createdAt）。
3. 用 $facet 把三个报表合成一个仪表盘接口的响应，记录一次请求的总耗时并与「三次独立查询」对比。
4. 故意制造性能问题：10000 条文档、$lookup 放 $match 前后各跑一次，用 explain（executionTimeMillis）对比耗时——用数据验证「先筛后算」纪律。
5. 思考题：「写入时冗余维护 commentCount」与「读取时 $lookup 实时算」是一对权衡——从一致性风险、读性能、写复杂度三个维度列出各自代价，给出你的选型规则。
6. 用管道字典六站各写一个真实需求（$addFields 派生标签、$project 重命名、$bucket 价格分段……），组成一条 5 站以上的长管道，逐段打印中间产物验证。
7. 性能对照实验：同一份 10000 条数据，「先 $match 再 $group」与「先 $group 再 $match」各计时一次，用 explain 的 executionTimeMillis 落实数据——把差距写在你的算法/优化笔记本里。
