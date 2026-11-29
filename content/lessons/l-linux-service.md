---
id: l-linux-service
slug: linux-service
title: systemd 服务：让应用自己活着
difficulty: 2
estMinutes: 75
tags: [Linux, systemd, 部署]
summary: systemctl 的服务生命周期、写一个自己的 unit 文件、日志随 journald 走——「退出终端应用就死」的朴素部署升级为「开机自启 + 崩溃自愈」的正式部署。
updated: 2026-11-29
resources:
  - id: r-systemd-docs
    title: systemd 官方文档（man 手册汇总）
    url: https://www.freedesktop.org/wiki/Software/systemd/
    type: doc
    difficulty: 3
    note: unit 文件各指令的权威定义；man systemd.service 更直接。
  - id: r-digitalocean-systemd
    title: How To Use Systemctl（DigitalOcean 教程）
    url: https://www.digitalocean.com/community/tutorials/how-to-use-systemctl-to-manage-systemd-services-on-a-server
    type: doc
    difficulty: 1
    note: systemctl 命令的实战手册，本篇命令的补充练习源。
---

> 一句话定义：systemd 是 Linux 的「进程总管家」——unit 文件声明「这个应用怎么启动、挂了怎么办、开机要不要起」，systemctl 是你和总管家的对话窗口；服务化 = 应用从「终端里的前台进程」变成「系统托管的后台服务」。

## 概念讲解

**为什么裸跑不行**。`ssh user@server` 里直接 `node server.js`：断开 SSH（或终端关闭）→ SIGHUP → 应用死掉；服务器重启 → 应用忘了起来；应用崩溃 → 无人拉起。三个问题 systemd 全管：

```text
裸跑的三个死穴            systemd 的对应解法
断开 SSH 应用就死      →  服务进程脱离终端会话，由 systemd 托管
服务器重启忘启动       →  WantedBy=multi-user.target：开机自启
崩溃后无人管           →  Restart=always：自动拉起（服务自愈）
```

**systemctl 十二连**。管理服务的日常词汇一次集齐：

```bash
sudo systemctl start myapp       # 启动
sudo systemctl stop myapp        # 停止（发 SIGTERM，等优雅退出——呼应进程信号纪律）
sudo systemctl restart myapp     # 重启（部署新版后必做）
sudo systemctl status myapp      # 状态总览：active/failed、PID、最近日志几行
sudo systemctl enable myapp      # 开机自启（改的是「开机要不要起」的声明）
sudo systemctl disable myapp     # 取消自启
systemctl is-active myapp        # 脚本里问一句状态（退出码可判断）
systemctl list-units --type=service --state=running   # 全部在跑的服务
systemctl daemon-reload          # 改了 unit 文件后必须执行（重新装载配置）
journalctl -u myapp -f           # 跟踪服务日志（下一章展开）
systemctl cat myapp              # 直接查看 unit 文件内容（不用猜路径）
systemctl show myapp -p Restart  # 查单个配置项的生效值（排障精确制导）
systemctl edit myapp             # override 模式：不动原文件，叠加差异（/etc/systemd/system/myapp.service.d/override.conf）
```

后三条是进阶日常：`systemctl cat` 免去记忆 unit 文件路径；`show -p` 精确确认某个指令的实际生效值；`edit` 的 override 机制是「不改发行版/软件自带的 unit」的标准姿势——升级软件时你的定制不会被覆盖。
`status` 输出的读法值得练一眼：

```text
● myapp.service - Todo API Service
     Loaded: loaded (/etc/systemd/system/myapp.service; enabled; vendor preset: enabled)
    ── enabled = 已设开机自启；文件路径在 /etc/systemd/system（自定义服务的家）
     Active: active (running) since Fri 2026-11-29 10:00:00 UTC; 5s ago
    ── active (running) 正常；failed = 崩了；activating = 启动中/反复重启
   Main PID: 12345 (node)
      Tasks: 11 Memory: 45.0M
```

**写一个自己的服务**。把 Node 课的 todo API 变成正式服务——unit 文件是声明式配置，每行都有明确含义：

```ini
# /etc/systemd/system/myapp.service
[Unit]
Description=Todo API Service
After=network.target mysql.service     # 网络就绪、数据库起来后再启动（顺序声明）

[Service]
User=deploy                            # 用低权账号跑（呼应权限课的纪律）
Group=deploy
WorkingDirectory=/srv/todo-api
ExecStart=/usr/bin/node dist/server.mjs
Restart=always                         # 崩溃自动拉起
RestartSec=5                           # 崩了 5 秒后重启
Environment=NODE_ENV=production        # 环境变量注入（配置外置原则）
EnvironmentFile=/srv/todo-api/.env     # 或从文件读（.env 格式：KEY=VALUE）
# 更硬的安全边界（可选进阶）：
NoNewPrivileges=true
ProtectSystem=full                     # /usr /boot /etc 只读化

[Install]
WantedBy=multi-user.target             # 多用户模式（正常启动态）时拉起 = 开机自启
```

```bash
sudo systemctl daemon-reload     # 写完必做：装载新配置
sudo systemctl enable --now myapp   # --now = enable 的同时立刻启动（两步并一步）
systemctl status myapp           # 确认 active (running)
curl localhost:3000/healthz      # 服务真的活着
```

三个最容易踩的指令：**Restart=always 是自愈的开关**（不写 = 崩了躺平）；**After 只管顺序不管等待**（「network.target 之后启动」不等于「网络一定通」，连数据库的等待逻辑要在应用里重试或用 healthcheck 意识处理）；**User= 决定文件权限**（WorkingDirectory 里的文件要归这个用户，否则 Permission denied——权限课的知识在这里实战）。

**重启策略的精细控制**。Restart 的几种值各有语义：

```text
Restart=no          默认：退出不重启
Restart=always      无论怎么退都重启（部署后 systemctl restart 也会保持托管）
Restart=on-failure  只在异常退出（非零退出码/被信号杀）时重启——自杀式 exit 0 不重启
Restart=on-success  只在正常退出时重启（少见）

配套：RestartSec 重启间隔；StartLimitBurst/StartLimitIntervalSec 防反复崩溃打转
     （如 10 秒内崩 5 次就停止尝试，进入 failed 状态等人来看）
```

**systemd timer：比 crontab 更现代的定时任务**。定时脚本（备份、报表、清理）是运维刚需——systemd 的 timer 单元与 crontab 各占半壁，语法更声明化且日志直进 journald：

```ini
# /etc/systemd/system/backup.service —— 任务本体
[Unit]
Description=Nightly DB Backup

[Service]
Type=oneshot                  # 一次性：跑完即退（区别于常驻服务）
User=deploy
ExecStart=/srv/scripts/backup.sh
```

```ini
# /etc/systemd/system/backup.timer —— 触发器
[Unit]
Description=Run backup every night

[Timer]
OnCalendar=*-*-* 03:00:00     # 每天 03:00（systemd 日历语法，支持更复杂的表达）
RandomizedDelaySec=300        # 随机延迟 0~5 分钟：多机错峰，避免同时打满网络
Persistent=true               # 错过的任务（如服务器当时关机）开机后补跑

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer      # 启用定时器
systemctl list-timers                          # 查看全部定时器与下次触发时间
journalctl -u backup.service -n 20             # 看最近一次执行的日志
```

timer 相对 crontab 的三个真实优势：**Persistent 补跑**（cron 错过就是错过了）；**日志进 journald**（cron 的输出要自己重定向邮箱/文件）；**依赖声明化**（After=network.target 保证网络就绪）。crontab 依然是最低门槛方案（`crontab -e` 一行搞定），两者都要会读——接手任何服务器都可能遇到任一种。

**跟做主线：从裸跑到服务化的迁移**。体验完整迁移路径（用自己的任意 Node/Python 应用）：

```bash
# 第 0 步：先裸跑，制造三个死穴（断开终端验证应用死掉——亲历才有对照）

# 第 1 步：应用上架：代码放 /srv/todo-api，.env 配好，手工跑通一次
cd /srv/todo-api && node dist/server.mjs    # 验证应用本身没问题

# 第 2 步：写 unit 文件（上文模板，改路径与账号）
sudo vim /etc/systemd/system/myapp.service
sudo systemctl daemon-reload
sudo systemctl enable --now myapp

# 第 3 步：验证三个死穴全部治愈
systemctl status myapp                  # active (running)
sudo systemctl reboot                   # 重启服务器（虚拟机/WSL 重开）
systemctl status myapp                  # 重启后自动起来了（enable 生效）
sudo pkill -f "node dist/server"        # 手工杀进程
sleep 6 && systemctl status myapp       # 5 秒后自动复活（Restart=always 生效）

# 第 4 步：部署新版
# git pull / scp 新代码 → npm ci --omit=dev → sudo systemctl restart myapp
journalctl -u myapp -n 20               # 看重启后的启动日志确认版本
```

第 3 步的「杀掉自动复活」实验是这个课程系列里最有安全感的瞬间之一——服务从「宠物」（死了心疼）变成「牲口」（死了换一个），这正是 12-factor 的进程管理哲学。

## 常见坑

1. **坑 1：改了 unit 文件忘 daemon-reload**。systemctl 报「unit file changed on disk」或行为没变——reload 是装载新配置的必要动作。
2. **坑 2：ExecStart 用相对路径**。`ExecStart=node server.mjs` 找不到（路径相对 WorkingDirectory 但可执行文件要绝对路径）——node/npm/应用脚本一律写绝对路径（`which node` 查）。
3. **坑 3：权限错配启动失败**。User=deploy 但 /srv/todo-api 归 root——日志里 Permission denied。chown -R deploy:deploy 修正（权限课的模型在此兑现）。
4. **坑 4：应用写死前台交互行为**。要求确认（y/n）、依赖终端颜色、监听 stdin 的应用不适合服务化——服务化应用要「无头可跑」（12-factor：日志进 stdout，配置进环境）。
5. **坑 5：After= 数据库就误以为「等到数据库通」**。After 只排启动顺序，不等就绪。应用侧做连接重试，或先起数据库再手启应用（或改用容器编排的 healthcheck）。
6. **坑 6：把日志写文件又忘轮转**。服务日志建议直接 stdout（journald 接管），非要写文件就配 logrotate——磁盘被一个日志文件吃满是最经典的运维事故之一。
7. **坑 7：Type=oneshot 的服务被当作常驻排查**。timer 触发的一次性任务在 systemctl status 里显示 inactive (dead) 是正常态——别把它当「挂了」重启，要看 journalctl 的最近执行记录。
8. **坑 8：EnvironmentFile 用了 shell 语法**。unit 文件的 .env 是 KEY=VALUE 平面格式，不支持 export/变量展开/引号转义的那套 shell 解析——复杂逻辑放包装脚本，unit 保持纯净。
9. **坑 9：timer 只 enable 不查 list-timers**。OnCalendar 写错（如 `03:00` 缺秒位段）会静默不触发——enable 后必须 `systemctl list-timers` 确认「下次触发时间」符合预期。
10. **坑 10：改端口/路径后只 restart 不查 status**。ExecStart 路径错误会让服务进入反复重启——restart 后看一眼 status 与 journalctl 是发布流程的收尾动作，不是可选项。

## 小练习

1. 跑通迁移主线四步，每步记录 systemctl status 的输出变化（enabled/failed/running）。
2. 实验 Restart 三种值的行为差异：always / on-failure 下分别让应用 `exit 0` 与崩溃退出，观察是否拉起。
3. 给服务加 `StartLimitBurst=3, StartLimitIntervalSec=60`，让应用启动即崩（改错端口配置），观察「打转保护」进入 failed 状态后 systemctl status 的提示。
4. 写一个自己的 unit 文件跑一个 Python/Node 脚本（每分钟写一行时间戳到文件），journalctl 验证输出，再 disable + stop 清理。
5. 思考题：systemd 服务与 Docker 容器都是「进程托管」，各自的隔离边界与适用场景是什么？（提示：同一台机多服务 vs 环境打包迁移；团队服务器 vs CI 部署链路。）
6. timer 实战：为主线的 todo-api 加一个「每晚备份 todos.json 到 ~/backup」的 timer（service + timer 两个 unit），用 list-timers 确认触发时间，journalctl 验证执行记录，最后 disable --now 清理。
