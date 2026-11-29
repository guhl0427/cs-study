---
id: l-linux-logs
slug: linux-logs
title: 日志排查：从 grep 管道到故障定位
difficulty: 3
estMinutes: 80
tags: [Linux, 日志, 排障]
summary: journalctl 按 unit/时间过滤、grep/awk/sort 管道统计日志、一次完整故障的排查演示——「服务器出事了」从黑盒 panic 变成有章法的十步排查。
updated: 2026-11-29
resources:
  - id: r-journalctl
    title: systemd journalctl 手册
    url: https://www.freedesktop.org/software/systemd/man/journalctl.html
    type: doc
    difficulty: 2
    note: 过滤参数全表；本篇覆盖常用 20%。
  - id: r-linux-logs-guru
    title: 日志文件位置总览（Log File Locations）
    url: https://access.redhat.com/documentation/zh-cn/red_hat_enterprise_linux/9/html/monitoring_and_managing_system_status_and_performance/index
    type: doc
    difficulty: 2
    note: 传统日志（/var/log 系）与 journald 的关系梳理。
---

> 一句话定义：日志排查的功夫 = 「问对时间」（journalctl 时间窗）+「问对范围」（unit/优先级过滤）+「算出结论」（grep/awk/sort 统计管道）——按这套章法，故障从玄学变成操作。

## 概念讲解

**日志在哪、谁写的**。现代 Linux 的日志分两套：

```text
journald（systemd 接管）:  journalctl 统一查询——服务日志、内核日志全在这
传统文件（/var/log/）:    syslog/auth.log（登录审计）、nginx access.log/error.log（应用自写）

规则：systemd 服务的 stdout/stderr 自动进 journald（服务篇的纪律在此兑现）；
     nginx/应用自己写的日志在 /var/log 下——两套都要会查。
```

**journalctl 的时间窗思维**。排查的第一问永远是「什么时候开始的」：

```bash
journalctl -u myapp                       # 某服务的全部日志
journalctl -u myapp -f                    # 跟踪新日志（tail -f 的 journal 版）
journalctl -u myapp --since "10 min ago"  # 最近 10 分钟——最常用的入口
journalctl --since "2026-11-29 09:00" --until "2026-11-29 10:00"
journalctl -p err -u myapp                # 只看错误级别以上（p: emerg/alert/crit/err/warning/info/debug）
journalctl -u myapp -n 50                 # 最近 50 行
journalctl --disk-usage                   # 日志占了多少磁盘（吃满磁盘的元凶常有它）
sudo journalctl --vacuum-size=500M        # 收缩到 500M（磁盘清理手段）
```

**journalctl 与 grep 的分工**。两个工具常被混用，边界其实是清晰的：

```text
journalctl 的活：按「元数据」过滤——unit/时间窗/优先级/内核
  （它知道每条日志是谁写的、什么级别、什么时候，索引化查询，秒出）

grep 的活：按「内容」过滤——拿到 journalctl 的输出后再按文本模式细筛
journalctl -u myapp --since "1 hour ago" | grep -i timeout
  ↑ 先用元数据把范围切小，再用 grep 按内容精筛——顺序反了（对全量日志 grep）
    就是日志篇坑 9 的性能事故
```

组合习惯：journalctl 定位「哪段时间/哪个服务」，grep 定位「哪类内容」，awk/sort/uniq 出「统计结论」——四段流水线各司其职。

**文本管道：日志统计的四段式**。grep 找、awk 切、sort 排、uniq 计——这是日志分析的通用算式：

```bash
# 1. grep：过滤。常用参数 -i 忽略大小写、-v 反选、-n 行号、-c 计数、-A/-B 上下文
grep -i "error" app.log
grep -c "Timeout" app.log                 # 出现次数——数量级先摸清
grep -A 5 "Stack overflow" app.log        # 命中行 + 后 5 行（错误堆栈跟着）

# 2. awk：按列切。nginx access.log 的第 1 列是 IP、第 7 列是路径
awk '{print $1}' access.log | sort | uniq -c | sort -rn | head -5
#    ↑ 拆出 IP 列 → 排序 → 去重计数 → 按次数倒排 → 前 5——「访问量最大的 5 个 IP」一条管道

# 3. 组合拳：统计最近一小时的 5xx 响应路径分布
grep " 5[0-9][0-9] " access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head -10

# 4. tail/watch：盯实时变化
tail -f /var/log/nginx/error.log          # 跟踪错误日志（复现问题时开着）
watch -n 5 'grep -c 5xx /var/log/nginx/access.log'   # 每 5 秒刷一次计数
```

管道思维 = 把「人眼翻日志」变成「数据流水线」：每个命令做一件事，串起来就是报表。这与 Redis 课「INCR 原子计数」、前端「filter/map 链」是同一种世界观——**用数据流思考**。

**dmesg 与系统级信号**。应用层日志之外，内核层面的异常（OOM 杀进程、磁盘错误）在 dmesg：

```bash
sudo dmesg | grep -i "out of memory"      # OOM-killer 杀了谁——「服务莫名消失」的常见真凶
journalctl -k --since "1 hour ago"        # 内核日志的 journal 视角（-k = kernel）
df -h                                     # 磁盘满检查（日志膨胀第一现场）
free -h                                   # 内存概况
```

「服务莫名死了」的排查三板斧按序出手：`systemctl status`（failed 状态？）→ `journalctl -u x --since "30 min ago"`（崩溃前的最后输出）→ `sudo dmesg | grep -i oom`（被内核杀的？）。多数「玄学故障」在这三步内现形。

## 跟做主线：一次完整故障排查

场景设定：用户反馈「API 偶发 504，下午 2 点后加重」。按章法走十步（在演练机上制造故障：写一个每秒打日志、偶发慢查询的服务）：

```bash
# 1. 圈定时间窗：故障「加重」的时间点附近
journalctl --since "13:30" --until "15:00" | grep -i "timeout" | wc -l
# 输出 47 ——超时集中出现在该时段，先确认规模

# 2. 看服务自己的最后输出（崩溃/错误模式）
journalctl -u myapp --since "13:30" -p warning | tail -30
# 发现规律：每条 504 前 2 秒都有 "DB connection pool exhausted"

# 3. 查是否被内核干预
sudo dmesg --time-format iso | grep -i -E "oom|error" | tail
# 无 OOM——排除内存问题，方向转向连接池

# 4. 应用层日志统计：慢查询的分布
grep "slow query" app.log | awk '{print $3}' | sort | uniq -c | sort -rn | head
# /api/courses 占 92% ——锁死接口

# 5. 交叉验证时间相关性
grep "slow query" app.log | grep "14:0" | wc -l    # 14 点段的数量 vs 10 点段
# 前者是后者 8 倍 → 与「2 点后加重」吻合

# 6. 结合部署时间线（变更常常是诱因！）
journalctl -u myapp --since "13:50" --until "14:00" | grep -i "started"
# 13:55 服务重启过——查这天的部署记录，发现下午刚上了一个无分页的课程列表接口

# 结论：新接口全表查询无 LIMIT，流量一上来连接池耗尽 → 504
# 修复：加 LIMIT + 索引（数据库课的知识闭环），发布后观察 30 分钟
grep -c "slow query" app.log   # 修复后 10 分钟归零——用数字确认恢复
```

十步排查的通用模板（背下来）：**① 圈时间窗 → ② 看服务日志模式 → ③ 排除内核干预（OOM/磁盘）→ ④ 统计错误分布定位模块 → ⑤ 时间相关性交叉验证 → ⑥ 对照部署/变更记录 → ⑦ 形成假设 → ⑧ 最小修复 → ⑨ 数字验证恢复 → ⑩ 记录复盘**。第 ⑥ 步「对照变更」是新手最容易跳过、老手最先看的一步——**大部分故障是刚改出来的**。

## 完整案例复盘：OOM 杀机

「应用莫名消失」的教科书案例——把十步模板走一遍（这个案例的每一步都可以在演练机复现）：

```bash
# 现场还原：写一个吃内存的脚本，让内核出手
python3 -c "a=[];"$'\n'"while True: a.append('x'*10000000)" &   # 每循环多吃 ~10MB
# 几十秒后：进程消失，终端输出 Killed——没有 traceback、没有日志

# 十步排查示范：
# ① 时间窗：进程什么时候死的？—— 审计日志
journalctl --since "10 min ago" | grep -i kill
# systemd[1]: myapp.service: Main process exited, code=killed, status=9/KILL

# ② 服务视角：systemd 说了什么？
systemctl status myapp        # failed (signal: SIGKILL…)——SIGKILL 通常是内核干的

# ③ 内核日志找证据：
sudo dmesg -T | grep -i -E "oom|out of memory" | tail -5
# [Fri Nov 29 14:02:33 2026] Out of memory: Killed process 12345 (python3) total-vm:...
# [Fri Nov 29 14:02:33 2026] oom_reaper: reaped process 12345
# ④~⑦ 交叉验证：free -h 看当前水位、journalctl 看 oom 评分、对照部署记录（无变更）
# ⑧ 归因：应用内存无上限增长（缺流式处理/缓存无界）——这是应用 bug 不是系统问题
# ⑨ 修复：加内存上限保护 + 修应用（如分批处理）
# ⑩ 记录：故障时间线、根因、修复项——复盘文档归档
```

从案例里沉淀三条铁律：**SIGKILL 结局的进程先查 dmesg**（应用日志永远来不及写）；**OOM 的本质是资源无界**（缓存无界/读大文件不流式/连接池泄漏），修应用而不是加内存；**systemd 的 Restart=always 会无限复活被 OOM 的进程**（可能反复 OOM 打转）——配 StartLimitBurst 防抖。

**日志的生命周期管理**。日志只管「查」，不管「活多久」——生命周期靠配置：

```bash
# journald 的磁盘限额（/etc/systemd/journald.conf）
#   SystemMaxUse=500M     最多占 500M（超了自动滚删最旧）
#   MaxRetentionSec=30day 最长保留 30 天
sudo systemctl restart systemd-journald     # 改完重启 journald 生效
journalctl --disk-usage                     # 随时查占用
sudo journalctl --vacuum-time=7d            # 手动收缩：只留 7 天

# 传统文件日志（nginx/自写文件）交给 logrotate（/etc/logrotate.d/myapp）
# /var/log/myapp/*.log {
#   daily          每天切割
#   rotate 14      保留 14 份
#   compress       旧日志 gzip（省 80%+ 空间）
#   missingok      没有日志文件也不报错
#   copytruncate   切割时直接复制再清空原文件（应用无需重开文件句柄）
# }
```

磁盘是日志事故的最终战场：**df -h 是每一次接手服务器的第一动作**——日志吃满磁盘时，MySQL 停写、应用假死、SSH 都可能异常，症状远比病因吓人；从 journald 限额到 logrotate 到监控告警，磁盘水位必须有三层防线。

## 常见坑

1. **坑 1：翻日志没有时间窗**。全量翻亿万行日志 = 大海捞针。`--since` 先把窗口切小，再谈其他。
2. **坑 2：只看应用日志不看内核**。OOM 杀进程在应用日志里毫无痕迹（进程直接消失）——dmesg 是第二必查点。
3. **坑 3：grep 大文件不加 -m 或 wc**。在 GB 级日志上跑无界 grep 会占满 I/O——先 `tail -n 10000` 抽样，或 head 限制规模。
4. **坑 4：统计口径不统一**。「错误多了」没有基线（之前多少？现在多少？）。所有结论用计数对比表达——数字才是排障语言。
5. **坑 5：journald 把磁盘吃满**。日志无上限增长最终拖垮整台机器——`journalctl --disk-usage` 定期看，`SystemMaxUse=500M` 写进 journald.conf 限流。
6. **坑 6：日志里有敏感数据**。把用户手机号、token 打进日志——日志会进聚合系统、会被导出，敏感信息一律脱敏（打码尾号）。
7. **坑 7：logrotate 配了不生效**。多数发行版按日触发 logrotate，刚配完想立刻验证用 `logrotate -f /etc/logrotate.d/myapp` 强制一次；另外 copytruncate 与「应用自重开句柄」两种流派别混用。
8. **坑 8：OOM 后只加内存不查根因**。内存条翻倍只是把爆炸点后移——OOM 的真根因几乎总在应用层（无界缓存/不流式/泄漏），修复顺序：先定位泄漏点再谈扩容。
9. **坑 9：管道统计直接扫 GB 级文件**。全量 grep 会占满 I/O 影响线上服务——先 `tail -n 100000` 抽样或 `--since` 限窗，统计结论抽样足够；确需全量时在从库/备份副本上跑。
10. **坑 10：grep 的时间戳模式与日志格式不匹配**。日志时间戳是 ISO 格式还是本地化格式（Nov 29）？先 `head -3` 看准格式再写 grep 模式——模式错了统计结果是垃圾。

## 小练习

1. 用演练机跑通 journalctl 十连命令；给自己服务注入 100 条 error 日志，用管道统计出「每种错误的次数分布」。
2. 完整复现主线故障排查十步（自己造故障：慢接口 + 高频日志），每步记录命令与发现。
3. 日志分析实战：写一个 access.log 样例（或用 nginx 真实日志），产出三张「报表」：Top5 访问 IP、Top5 被访问路径、每分钟 5xx 计数——全部用一条管道完成。
4. 制造一次「磁盘被日志吃满」的演练：疯狂写日志至 df 报警，然后按本文方法定位（du 排序找到大文件）并清理、配置 journald 限流。
5. 思考题：「十步排查模板」里哪几步是自动化候选（监控告警自动触发）？画出「人该做的部分 vs 系统该做的部分」的分工图。
