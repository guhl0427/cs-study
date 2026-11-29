---
id: l-mongo-crud
slug: mongo-crud
title: CRUD 与查询操作符：把 find 玩明白
difficulty: 2
estMinutes: 80
tags: [MongoDB, 查询]
summary: find 的操作符体系（比较/逻辑/数组/嵌套）、更新修饰符（$set/$inc/$push）、投影与排序分页——MongoDB 查询的所有日常词汇一次集齐。
updated: 2026-11-29
resources:
  - id: r-mongo-crud
    title: MongoDB 官方 · Query and Projection Operators
    url: https://www.mongodb.com/docs/manual/reference/operator/query/
    type: doc
    difficulty: 2
    note: 全部操作符的字典页；本篇只覆盖使用频率最高的 20%。
  - id: r-mongosh
    title: mongosh 使用文档
    url: https://www.mongodb.com/docs/mongodb-shell/
    type: doc
    difficulty: 1
    note: 官方 shell（mongosh）入门，本篇所有命令都在它里执行。
---

> 一句话定义：MongoDB 的查询语言 = 「JSON 形状描述你要什么」——条件是操作符对象、更新是修饰符对象；语法怪但体系一致，二十个操作符覆盖 90% 日常查询。

## 概念讲解

**查询即文档**。SQL 用 WHERE 子句，MongoDB 用一个 JSON 对象描述条件——第一眼最别扭、用久了最顺手的就是这个设计：

```javascript
// SQL：SELECT * FROM posts WHERE author = '张三' AND views >= 100
db.posts.find({ author: '张三', views: { $gte: 100 } })
// 同一对象里多个字段默认 AND 连接
```

**比较操作符全家福**（`$` 开头的操作符写在字段值的位置）：

```javascript
{ age: { $gte: 18, $lt: 30 } }        // 区间：18 ≤ age < 30（$gte $gt $lte $lt $eq $ne）
{ city: { $in: ['北京', '上海'] } }    // 在集合内（$nin 取反）
{ title: /mongodb/i }                  // 正则（注意性能：前缀/索引可加速，全表正则慎用）
{ $or: [ { city: '北京' }, { age: { $gte: 30 } } ] }   // 显式 OR
{ age: { $not: { $gte: 18 } } }        // NOT
{ deleted: { $ne: true } }             // 软删除过滤——最常用的隐形条件
```

**嵌套与数组：文档库查询的真正威力**。字段可以是对象/数组，条件照样直接写：

```javascript
// 文档：{ name: '张三', address: { city: '北京', zip: '100000' } }
db.users.find({ 'address.city': '北京' })        // 点路径直达嵌套字段——不用 JOIN

// 文档：{ title: '学 Mongo', tags: ['database', 'nosql'] }
db.posts.find({ tags: 'database' })               // 数组「包含」该值即命中
db.posts.find({ tags: { $all: ['database', 'nosql'] } })   // 同时包含全部（AND）
db.posts.find({ tags: { $size: 2 } })             // 数组长度
db.posts.find({ comments: { $elemMatch: { user: '李四', likes: { $gte: 5 } } } })
// $elemMatch：数组内对象同时满足多个条件——评论文档数组查询的标配
```

**更新修饰符**：update 的第二个参数不是「替换文档」，而是「修改指令集」——分清 `$set`（改字段）与裸对象（整个替换，危险）是安全线：

```javascript
db.posts.updateOne(
  { _id: ObjectId('...') },                        // 过滤条件
  { $set: { title: '新标题' }, $inc: { views: 1 } } // $set 改字段；$inc 原子自增
)

// 常用修饰符速查
{ $inc: { views: 1 } }                             // 自增/自减（计数器）
{ $push: { tags: 'redis' } }                       // 数组追加
{ $addToSet: { tags: 'redis' } }                   // 数组追加但去重（Set 语义）
{ $pull: { tags: 'redis' } }                       // 按值移除数组元素
{ $set: { 'comments.0.text': '改好了' } }          // 点路径改嵌套元素
{ $unset: { nickname: '' } }                       // 删除字段

// upsert：不存在则创建——「确保存在」场景的原子姿势
db.views.updateOne({ page: '/home' }, { $inc: { count: 1 } }, { upsert: true })
// 首次访问自动创建 {page:'/home', count:1}，之后每次自增——计数器惯用法
```

**投影、排序、分页**：find 的第二参数与链式方法：

```javascript
db.posts.find(
  { views: { $gte: 100 } },
  { title: 1, author: 1 }            // 投影：只要这些字段（_id 默认带）
).sort({ views: -1 })                // 按浏览量倒序
 .skip(20).limit(10)                 // 第 3 页（每页 10 条）
 .count()                            // 计数（配合条件用 countDocuments 更准）

db.posts.countDocuments({ views: { $gte: 100 } })   // 精确计数
db.posts.distinct('author')                          // 去重取值：所有不重复的作者
```

**查询家族速查**。find 之外还有一组「场景化查询方法」——各自对应一个精确需求，用法一行，语义要分清：

```javascript
db.posts.findOne(filter)               // 单条（无则 null）——详情页
db.posts.find(filter).limit(1)         // 与 findOne 等价，但保留游标可继续操作
db.posts.countDocuments(filter)        // 精确计数（走索引扫）——分页总数
db.posts.estimatedDocumentCount()      // 估算计数（元数据）——几乎瞬时，不要条件
db.posts.distinct('author', filter)    // 去重取值——「都有哪些作者」
db.posts.findOneAndUpdate(f, u, {returnDocument: 'after'})   // 原子「改并取回」
db.posts.findAndModify(...)            // findOneAndUpdate 的旧名（了解即可）
db.posts.find({ $text: { $search: '关键词' } })   // 全文索引搜索（需先建 text 索引）
```

选型直觉：计数用 countDocuments（有条件）或 estimatedDocumentCount（无条件大表）；「改完立刻拿新值」用 findOneAndUpdate 省一次往返——这组方法把 find 单独做不到的事各补了一块。

**删与安全纪律**：

```javascript
db.posts.deleteOne({ _id: ObjectId('...') })   // 删一个
db.posts.deleteMany({ deleted: true })          // 批量删——条件写错就是生产事故
// 三条保命纪律：
// 1. deleteMany/updateMany 前先用同条件 find() 看要影响哪些文档
// 2. 测试库先演一遍；生产执行时把条件贴出来 review
// 3. 没条件的 deleteMany({}) 清空集合——永远别在生产敲
```

**从 shell 到驱动**：mongosh 里的命令与 Node 驱动几乎同构，迁移成本极低：

```js
import { MongoClient } from 'mongodb';
const client = new MongoClient('mongodb://localhost:27017');
await client.connect();
const db = client.db('demo');
const posts = db.collection('posts');

await posts.insertOne({ title: 'hi', views: 0, tags: ['x'] });
const hot = await posts.find({ views: { $gte: 100 } }, { projection: { title: 1 } })
  .sort({ views: -1 }).limit(10).toArray();        // 驱动要 .toArray() 收尾
await posts.updateOne({ title: 'hi' }, { $inc: { views: 1 } });
```

## 跟做主线：博客数据 12 连查

准备数据后按场景逐个击破（每题先自己写，再对照答案）：

```javascript
db.posts.insertMany([
  { title: '学 Redis',    author: '张三', views: 300, tags: ['cache', 'backend'],  deleted: false,
    comments: [{ user: '李四', likes: 12 }, { user: '王五', likes: 3 }] },
  { title: '学 MongoDB',  author: '李四', views: 150, tags: ['database', 'nosql'], deleted: false, comments: [] },
  { title: '旧文归档',     author: '张三', views: 20,  tags: ['life'],              deleted: true,  comments: [] },
])

// 1. 张三未删除的文章，按浏览量倒序
db.posts.find({ author: '张三', deleted: false }).sort({ views: -1 })
// 2. 浏览量 100~500 且带 database 标签
db.posts.find({ views: { $gte: 100, $lte: 500 }, tags: 'database' })
// 3. 李四或王五的文章（作者在集合内）
db.posts.find({ author: { $in: ['李四', '王五'] } })
// 4. 存在点赞 ≥ 10 的评论的文章
db.posts.find({ comments: { $elemMatch: { likes: { $gte: 10 } } } })
// 5. 给「学 Redis」加一条评论并返回新文档
db.posts.findOneAndUpdate({ title: '学 Redis' },
  { $push: { comments: { user: '赵六', likes: 0 } } }, { returnDocument: 'after' })
// 6. 文章浏览量 +1 且只返回浏览量字段
db.posts.findOneAndUpdate({ title: '学 Redis' }, { $inc: { views: 1 } },
  { projection: { views: 1 }, returnDocument: 'after' })
// 7. 全站文章浏览量总和的预备动作：先 distinct 作者
db.posts.distinct('author', { deleted: false })
// 8. 去掉某个标签
db.posts.updateOne({ title: '学 Redis' }, { $pull: { tags: 'cache' } })
// 9. 标签去重追加
db.posts.updateOne({ title: '学 MongoDB' }, { $addToSet: { tags: 'database' } })
// 10. 第 2 页每页 1 条（跳过第 1 条）
db.posts.find({ deleted: false }).skip(1).limit(1).sort({ views: -1 })
// 11. 未删除文章总数
db.posts.countDocuments({ deleted: false })
// 12. 找出没有任何评论的文章
db.posts.find({ comments: { $size: 0 } })
```

12 题做完，回看一遍：条件是「对象描述」、更新是「修饰符指令」、投影排序分页是链式收尾——整个查询语言的骨架就这三句话。

## 常见坑

1. **坑 1：update 裸对象当 $set 用**。`updateOne(filter, { title: 'x' })` 是**整个替换**文档（其他字段全没了）——永远是 `$set/$inc` 修饰符，除非真要替换。
2. **坑 2：updateMany 没先 find 验证条件**。条件错一个字段就是批量事故。保命流程：同条件 find() 看影响面 → review → 再执行。
3. **坑 3：嵌套字段忘了点路径引号**。`{ address.city: '北京' }` 会报语法错（点在 JS 对象键里不合法），要写 `{ 'address.city': '北京' }`。
4. **坑 4：$size 当比较用**。`$size: 2` 是精确等长不是「≥2」——范围判断要 $expr 或应用层判断。
5. **坑 5：分页用 skip 深翻**。`skip(100000)` 要扫过前十万条才返回——深分页性能悬崖。改用「记住上一页最后 _id，下次 `{ _id: { $lt: lastId } }`」的游标分页。
6. **坑 6：正则查询无锚点**。`/mongodb/` 全量扫描，`/^mongodb/`（前缀锚定）可用索引——大集合上模糊查询必须考虑这个差别。
7. **坑 7：findOne 找不到与「找到但字段为 null」混淆**。findOne 返回 null 是「没有这条文档」，返回文档但字段缺失是「文档存在但该字段没写」——两种情况的处理分支完全不同（404 vs 默认值），新手常合并成一个 if。
8. **坑 8：数组字段当对象字段查**。`{ comments.user: '李四' }` 对数组字段是「数组内任一元素匹配」的语义，写 `{ comments: { user: ... } }` 则是精确匹配整个数组——两种写法差之毫厘，结果谬以千里。
9. **坑 9：投影里投影**。嵌套数组想只返回匹配元素时，find 的 projection 做不到——要用 $elemMatch 投影或聚合管道的 $filter，硬用 projection 会返回整个数组。
10. **坑 10：忘记 upsert 的「新建文档只有过滤条件」**。updateOne(filter, {$inc...}, {upsert:true}) 首次创建的新文档只带 filter 字段——需要完整初始形状时用 $setOnInsert。

## 小练习

1. 跑通 12 连查，每题先手写再对照；把第 5、6 题的 findOneAndUpdate 换成 updateOne + find 两步，比较原子性差异。
2. 实现游标分页：用「上一页最后 _id」方案替换 skip/limit 翻页，验证 10 条数据翻页结果一致；写出两者在大数据量下的性能差异分析。
3. 给「文章点赞」实现防重复点赞：点赞记录数组用 $addToSet 存 userId，判断「已赞」用 $elemMatch 查询——完整写一遍「点赞/取消/判断」三操作。
4. 用 upsert 实现页面访问计数器（page 为键、count 自增），两个终端并发执行 100 次后核对总数——体会「update 原子性」。
5. 思考题：MongoDB 的 find 条件对象与 SQL 的 WHERE 相比，牺牲了什么、换来了什么？（提示：复杂 JOIN 不支持 vs 与代码语言的数据形状零转换。）
6. 操作符造句：只用 $gte/$in/$or/$elemMatch/$size 五个操作符，为「博客数据」各写一个真实业务查询（写出业务场景描述），并说明每个为什么选这个操作符而不是等价写法。
7. 原子性实验：两个终端同时执行「点赞 upsert + $inc」各 50 次，核对总数是否恰好 100——对照「先 find 再 update+1」的竞态版本，写出两者差异数据。
