---
id: l-redis-persist
slug: redis-persist
title: 持久化、过期与内存淘汰：Redis 的容错账本
difficulty: 3
estMinutes: 80
tags: [Redis, 持久化, 内存管理]
summary: RDB 快照与 AOF 日志怎么选、过期 key 什么时候真正消失、内存满了淘汰谁——三个机制决定「重启丢多少」和「满了删什么」，用实验亲手验证。
updated: 2026-11-29
resources:
  - id: r-redis-persistence
    title: Redis 官方 · Persistence
    url: https://redis.io/docs/latest/operate/management/persistence/
    type: doc
    difficulty: 3
    note: RDB/AOF 权威正篇，含每项配置的精确语义。
  - id: r-redis-book
    title: 《Redis 设计与实现》
    url: http://redisbook.com/
    type: book
    difficulty: 3
    note: 过期删除与内存淘汰的底层实现讲得最透，进阶阅读。
---

> 一句话定义：RDB 是「定期给内存拍快照」（恢复快、可能丢最后几分钟），AOF 是「把每条写命令记成日志」（丢得少、文件大恢复慢）——两者可以并用；而过期 key 靠「惰性 + 定期」删除，内存满靠淘汰策略腾地方。

## 概念讲解

**Redis 会丢数据吗？** 内存数据库的默认命运：断电全丢。持久化机制就是用来回答「最多丢多少」的——这是架构决策，不是配置细节：**缓存数据丢一点无所谓（可重建），计数/锁/会话数据丢一点可能出事故**。所以先搞清两个机制的账本：

**RDB：快照账本**。按配置定期把整个内存数据集二进制落盘：

```text
# redis.conf 的三种触发方式
save 900 1        # 900 秒内至少 1 次写 → 拍快照
save 300 10       # 300 秒内至少 10 次写 → 拍
save 60 10000     # 60 秒内至少 10000 次写 → 拍（写越多拍越勤）

BGSAVE  # 手动触发：fork 子进程做快照，主进程继续服务（不阻塞）
```

快照的执行靠 fork：子进程复制父进程内存视图（写时复制，真正拷贝发生在有写入时），独立落盘。**优点：恢复快**（载入一个紧凑文件）**、文件小**。**缺点：两次快照之间的数据宕机即丢**——上面配置下最坏丢近 5 分钟写入。

**AOF：流水账本**。每条写命令追加到日志文件，恢复时从头重放：

```text
appendonly yes          # 开启 AOF
appendfsync always      # 每条命令都刷盘：几乎不丢，性能最差（一般不用）
appendfsync everysec    # 每秒刷盘：最多丢 1 秒 ——默认推荐
appendfsync no          # 交给操作系统：最快，丢的由 OS 决定（不可控）

# AOF 重写（auto-aof-rewrite-percentage 100 / auto-aof-rewrite-min-size 64mb）：
# 对同一 key 的一百次 INCR 合并成一条 SET——日志瘦身，恢复提速
```

**怎么选？两者并用是常态**：`appendonly yes` + RDB 兜底。宕机时优先用 AOF（丢 1 秒）；RDB 作为快车道与异地备份。纯缓存场景可以两个都关（丢了重建就是）——**持久化强度跟着数据的重要性走，不是越高越好**（每秒刷盘也是性能税）。

**过期 key：什么时候真正消失**。`SET key value EX 60` 的 60 秒到了，key 就没了？不——**过期是「惰性 + 定期」混合删除**：

```text
惰性删除：有人来 GET 这个过期 key 时才发现过期 → 立即删（对 CPU 友好）
定期删除：每 100ms 随机抽一批带 TTL 的 key 检查 → 过期的删（防止惰性漏网堆积）

推论 1：不访问的过期 key 不会立刻消失，靠定期删除兜底——内存占用有滞后
推论 2：TTL 用 EXPIRE 动态调整是常用手法：会话续期、缓存续命
```

```bash
SET session:1001 "data" EX 3600
EXPIRE session:1001 7200        # 改成 2 小时（续期）
PERSIST session:1001            # 取消过期：变永久 key（小心！）
TTL session:1001                # 查剩余秒数
```

**内存满了：maxmemory 与淘汰策略**。Redis 没配 maxmemory 时内存涨到机器极限被 OS OOM 杀掉；配置后，写入超限触发**淘汰**：

```text
# redis.conf
maxmemory 256mb
maxmemory-policy allkeys-lru    # 淘汰策略（8 种）

noeviction     默认：满了拒绝写入（返回错误）——安全但不优雅
allkeys-lru    全部 key 里淘汰「最久没用」的 ——缓存场景的标准答案
volatile-lru   只在「设了 TTL」的 key 里淘汰——业务 key 不许动时用
allkeys-lfu    淘汰「访问频率最低」的（4.0+，热点更稳）
volatile-ttl   优先淘汰快过期的
allkeys-random / volatile-random   随机淘汰（基本不用）
```

缓存场景的选型推理：缓存的意义是「热的留下」——LRU（最近最少使用）与 LFU（最不经常使用）都是为这个目标服务；`noeviction` 适合把 Redis 当主存储（不许随便丢 key）的场景。**策略选错的症状**：allkeys-lru 下你的「不能丢的业务 key」被悄悄挤掉；noeviction 下缓存满了写入全报错。想清楚每个 key 的可丢性再选。

**故障演练清单**（每季度跑一次，跑过才敢信）：

```text
□ 宕机恢复演练：kill 主实例 → 重启 → 数据完整性核对（RDB/AOF 各一次）
□ 淘汰演练：写满 maxmemory → 观察 evicted_keys 增长与业务响应（确认淘汰的是「该丢的 key」）
□ 主从切换演练：手动 promote 从库 → 应用切连接 → 核对写入是否落新主
□ 磁盘满演练：填满 /data → 观察 AOF 写失败的表现 → 清理与告警流程走通
每次演练记录：发现的问题 → 修复项 → 下次复验时间
```

**三个机制串成一张决策表**：

| 问题 | 机制 | 决策 |
|---|---|---|
| 重启最多丢多少 | RDB/AOF | 纯缓存可不配；会话/计数类 AOF everysec |
| 过期数据何时消失 | 惰性+定期 | 必设 TTL；别依赖「过期即释放」的精确性 |
| 内存满了怎么办 | 淘汰策略 | 缓存 allkeys-lru/lfu；主存储 noeviction + 容量规划 |

**INFO：实例的体检报告**。三个机制的健康度都有对应的 INFO 指标——排障与容量规划的第一站：

```bash
redis-cli INFO memory | grep -E "used_memory_human|maxmemory_human|mem_fragmentation_ratio"
#   used_memory_human: 1.85G        实际数据占用
#   maxmemory_human: 2.00G          上限
#   mem_fragmentation_ratio: 1.35   碎片率（>1.5 考虑 activedefrag 或重启，>2 有问题）

redis-cli INFO stats | grep -E "evicted_keys|expired_keys|keyspace_hits|keyspace_misses"
#   evicted_keys                    已淘汰数（持续增长 = 内存吃紧正在挤 key）
#   keyspace_hits / misses          缓存命中率 = hits/(hits+misses)（<80% 检查 TTL 与键设计）

redis-cli INFO persistence | grep -E "rdb_last_save_time|rdb_last_bgsave_status|aof_enabled"
#   rdb_last_bgsave_status: ok      最近一次快照成败（err = 磁盘/fork 有问题，立刻查）
#   rdb_changes_since_last_save     距上次快照的写入数（太大 = 丢失窗口大）
```

`INFO all` 一次全看，但日常按需 grep 更清爽——这三组指标（内存/命中/持久化）正好对应本篇三大机制，**监控告警也基本就配它们**。

**主从复制：持久化之外的另一层保障**。持久化解决「磁盘坏/重启丢数据」，主从复制解决「单机宕机服务中断」——两者互补，这也是生产部署的最小高可用形态：

```text
架构：1 主（写）+ N 从（读）
  从库启动时发 SYNC → 主库 bgsave 全量快照传给从库（首次全量同步）
  之后主库把写命令实时流给从库（命令传播，毫秒级延迟）
  主库宕机 → 从库提升为主（手动 promote 或哨兵/集群自动选举）

与持久化的关系：
  复制不等于备份——主库误删的数据会同步给所有从库（删错是「复制性事故」）
  持久化不等于高可用——磁盘完好但机器挂了，服务照样中断
  生产形态 = 持久化（防数据丢）+ 主从（防服务断）+ 监控（防不知道）
```

本课程聚焦单机认知；「从库怎么提升、哨兵怎么选主」属于进阶部署主题——但「复制延迟导致从库读旧数据」（MongoDB 课的读己之写问题）在这里同样存在，读从库的业务要有同样的容忍度设计。

## 跟做主线：亲手实验三个机制

**实验 1：观察 RDB 与丢数据窗口**（docker 环境）：

```bash
docker run -d --name rdb-test -p 6379:6379 redis:7
redis-cli SET before "这条会留下"
redis-cli SET after "这条大概率丢"
docker kill rdb-test                      # 模拟宕机（不给落盘机会）
docker rm rdb-test
docker run -d --name rdb-test2 -p 6379:6379 -v $PWD/dump:/data redis:7 redis-server --save 60 1
redis-cli GET before                      # in：快照里有的在
redis-cli GET after                       # nil：快照点之后的丢了
```

**实验 2：AOF 的 1 秒窗口**：

```bash
docker run -d --name aof-test -p 6379:6379 redis:7 redis-server --appendonly yes
redis-cli SET k1 v1
# 等待 appendfsync everysec 刷盘后 kill 容器，重启后 k1 在
# 连续 SET 大量 key 后立刻 kill：最后 1 秒内的写入丢失——这就是 everysec 的账本
```

**实验 3：淘汰策略行为**：

```bash
docker run -d --name lru-test -p 6379:6380 redis:7 \
  redis-server --maxmemory 2mb --maxmemory-policy allkeys-lru
redis-cli -p 6380
> for i in $(seq 1 20000); do SET key:$i "aaaa...64字节" >/dev/null; done
> DBSIZE          # 远小于 20000：老 key 已被 LRU 淘汰
> GET key:1       # nil：最久没用的第一批先走
```

三个实验跑完，「RDB 丢快照间的、AOF 丢最后 1 秒、LRU 丢最久没用的」从三句话变成三次亲历。

## 常见坑

1. **坑 1：以为 TTL 到点 key 立刻释放内存**。过期靠惰性+定期删除，内存释放有滞后；大量 key 同时过期还会造成「过期风暴」。错峰 TTL（缓存篇的抖动）同样适用。
2. **坑 2：缓存实例没配 maxmemory**。内存涨到 OS 极限被 OOM-kill，整个服务突然全挂——比「淘汰慢 key」糟糕得多。任何 Redis 实例第一件事：maxmemory + 策略。
3. **坑 3：PERSIST 用在会话上**。取消过期 = 永久 key = 内存泄漏候选。审计时 `SCAN` 找 TTL 为 -1 的 key，临时数据永远带 TTL。
4. **坑 4：AOF always 上生产**。每条命令刷盘，写入吞吐断崖。everysec 是「丢失 1 秒」与性能的标准平衡点；真要零丢失，Redis 单点本来就不够（上主从/哨兵，属于进阶部署话题）。
5. **坑 5：RDB 单独扛重要数据**。两次快照间的分钟级丢失对计数器/分布式锁不可接受。重要数据 AOF；RDB 只当兜底快照。
6. **坑 6：fork 卡顿被忽略**。大实例（10GB+）BGSAVE/fork 瞬间有可观延迟毛刺，X 秒级的 P99 抖动多半来自它——监控毛刺时间点与 save 规则对齐即可确认。
7. **坑 7：把复制当备份**。主库 DEL 的命令会同步到全部从库——误删是「复制性事故」，防误删靠权限、二次确认与 RDB 异地快照，不靠从库。
8. **坑 8：maxmemory 忘了算 fork 内存**。BGSAVE 的写时复制峰值内存 ≈ 实例内存 × 修改率——maxmemory 设满机器内存时 fork 一触发就 OOM，留 20~30% 余量是基线。

## 小练习

1. 跑通三个实验，记录每个实验「预期 vs 实际」的结果表。
2. 把实验 1 改造为 AOF 版本（appendonly yes + everysec），对比两次宕机的丢失窗口，写出两种方案的适用场景判断。
3. 实验一个 PERSIST 事故：SET 带 EX → PERSIST → 重启容器 → key 仍在（为什么？），再连续开 10 个 PERSIST 的 key 观察 DBSIZE——给「临时数据管理」写三条纪律。
4. 用 INFO memory 与 INFO stats 观察实验 3 实例的 used_memory 与 evicted_keys 计数——学会用 INFO 判断「是否正在发生淘汰」。
5. 思考题：你的业务里有「验证码」「课程缓存」「用户学习计数」三类数据，分别给出持久化配置（RDB/AOF/不配）与淘汰策略（能否被淘汰），并说明理由——这道题就是本篇决策表的实战应用。
6. INFO 体检：对你自己的实例跑本文三组 INFO 命令，记录 used_memory/命中率/最近 bgsave 状态三项，并给实例写一份「体检结论」。
7. 主从实验（可选）：docker 起一主一从（slaveof 配置），主库写入后从库 SLAVEOF NO ONE 提升为主——亲手体验一次手动故障转移。
