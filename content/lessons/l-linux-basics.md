---
id: l-linux-basics
slug: linux-basics
title: 登录服务器：SSH、权限与进程管理
difficulty: 2
estMinutes: 80
tags: [Linux, 运维]
summary: SSH 密钥登录、rwx 权限模型、用户组、进程查看与终止——第一次摸到真实服务器的全套基本功，跟做一个「多用户协作的文件目录」。
updated: 2026-11-29
resources:
  - id: r-tlcl
    title: The Linux Command Line（中文版）
    url: http://billie66.github.io/TLCL/
    type: book
    difficulty: 1
    note: 命令行圣经的中文翻译，第 3/9/10 章覆盖本篇内容。
  - id: r-explainshell
    title: explainshell.com（逐参数解释命令）
    url: https://explainshell.com/
    type: tool
    difficulty: 1
    note: 把任何命令粘进去看每个参数的官方解释——学命令神器。
---

> 一句话定义：服务器运维的第一课是「怎么安全进门」+「谁能动什么」+「东西卡住怎么处理」——SSH 密钥登录、rwx 权限模型、进程查看与终止，三件事撑起 Linux 服务器的日常。

## 概念讲解

**先有个服务器**。没有云主机就用本地虚拟机/WSL2（`wsl --install -d Ubuntu`）演练，命令完全一致。本篇命令均在 Ubuntu 系验证。

**SSH：进门的方式**。密码登录已过时（可被爆破），密钥对是标准姿势：

```bash
# 本地生成密钥对（一次性）
ssh-keygen -t ed25519 -C "you@machine"   # ~/.ssh/id_ed25519（私钥，绝不外传）+ .pub（公钥，可贴服务器）

# 把公钥装到服务器（两条等价，选一）
ssh-copy-id user@server-ip
# 或手工：把 .pub 内容追加到服务器的 ~/.ssh/authorized_keys

ssh user@server-ip        # 免密登录成功
# 密钥原理：私钥签名挑战 → 服务器用公钥验证——网络只传签名不传私钥
```

配置文件让常用服务器免记忆：

```text
# ~/.ssh/config（本地）
Host myserver
  HostName 1.2.3.4
  User deploy
  Port 22
  IdentityFile ~/.ssh/id_ed25519

# 之后 ssh myserver 一条命令进门
```

服务器端加固（安全基线，进阶篇会展开）：`PermitRootLogin no`（禁 root 直登）+ `PasswordAuthentication no`（只许密钥）写进 `/etc/ssh/sshd_config` 后 `systemctl restart sshd`。

**权限模型：rwx 三位一体**。Linux 一切皆文件，每个文件有「三组三权」：

```bash
ls -l app.js
# -rw-r--r--  1 deploy dev 1024 Nov 29 app.js
# │└┬┘└┬┘└┬┘
# │ │  │  └── 其他人的权限：r--（只能读）
# │ │  └───── 组的权限：r--（组 dev 只能读）
# │ └──────── 所有者的权限：rw-（deploy 可读写）
# └ 类型：- 文件，d 目录，l 软链接
```

```text
r(4) 读   w(2) 写   x(1) 执行 —— 三权各归所有者/组/其他人
chmod 755 deploy.sh     # rwxr-xr-x：自己全权，别人可读可执行（脚本的常见形态）
chmod 600 id_ed25519    # rw-------：只有自己能读（私钥的正确权限；错权限 ssh 直接拒绝！）
chmod +x script.sh      # 加执行权（最常用的一招）
chown deploy:dev app.js # 改所有者与组（通常需要 sudo）
```

目录的 x 有点反直觉：**目录的 x = 能进入（cd）**，r = 能列出内容，w = 能增删其中的文件。「目录 644」会让你能 ls（r）却进不去（缺 x）——排查「Permission denied」时先看是不是这种错配。

**用户与组：多用户协作的基础**：

```bash
whoami                   # 我是谁
sudo useradd -m -s /bin/bash alice    # 建用户（-m 建家目录）
sudo passwd alice
sudo groupadd devs
sudo usermod -aG devs alice           # 加入组（-aG：追加到组，别丢主组！）
id alice                 # 验证：uid=... gid=... groups=...
sudo -l                  # 查我能 sudo 什么（最小权限意识）
```

部署账号的纪律：**应用用专用账号跑**（如 deploy，不能 sudo），不用 root 跑服务——进程被攻破时损失范围 = 该账号的权限。

**进程管理：找到它、看清它、处理它**：

```bash
ps aux | grep node       # 全进程列表里过滤 node
top                      # 实时看 CPU/内存（按 P 按 CPU 排序，M 按内存，q 退出）
htop                     # top 的现代化替代（可交互选中杀进程）

kill 12345               # 发 SIGTERM（优雅终止：给进程收尾机会——Node 课的 SIGTERM 处理这时生效）
kill -9 12345            # SIGKILL（强杀：进程连告别都没有，最后手段）
pkill -f "node server"   # 按命令行模式批量杀
kill -l                  # 全部信号列表
```

信号优先级：先 TERM（进程有机会落盘/关连接——Docker 课的优雅关闭靠它），几秒不退再 -9。`top` 里看进程的 `%CPU`、`%MEM`、`TIME+`——「服务器变卡」的第一诊断动作就是 top 找元凶。

**跟做主线：搭一个多用户协作目录**。模拟团队服务器场景（有服务器最好，WSL 也行）：

```bash
# 1. 准备：管理员（你）+ 两个协作账号
sudo groupadd project
sudo useradd -m -G project bob
sudo useradd -m -G project alice

# 2. 项目目录：组共享读写
sudo mkdir /srv/project
sudo chown root:project /srv/project     # 目录归 project 组
sudo chmod 770 /srv/project              # 组内全权，其他人完全无权

# 3. setgid：新文件自动继承组（协作目录的关键细节）
sudo chmod 2770 /srv/project             # 2 = setgid 位
sudo -u bob touch /srv/project/bob.txt   # 以 bob 建文件
ls -l /srv/project                       # bob.txt 的组是 project（不是 bob 的主组）——组继承生效

# 4. umask：新文件的默认权限基线
umask                                    # 输出 0022：文件默认 644、目录 755 的来源
# 原理：666 - 022 = 644（文件）；777 - 022 = 755（目录）
```

```bash
# 5. 进程实验：起一个后台进程，观察、终止
sleep 600 &                # 后台睡 10 分钟
jobs                       # 查看本 shell 的后台任务
ps aux | grep sleep
kill %1                    # 用作业号杀（%1）；或用 ps 找 PID 后 kill
top                        # 观察实时状态，q 退出
```

五个步骤跑完，SSH、权限、组、setgid、umask、进程六件事全部亲手落地。

## 文件传输与备份：scp/rsync 与 tar

服务器上的第二个日常是「把东西搬来搬去」——部署包上传、日志下载、数据备份，三件工具全搞定：

```bash
# scp：简单直接（ssh 的复制版）
scp app.tar.gz deploy@myserver:/srv/todo-api/     # 上传
scp deploy@myserver:/var/log/app.log ./           # 下载
scp -r ./config deploy@myserver:/etc/myapp/       # 整个目录

# rsync：scp 的进化版——增量传输（只传差异），大目录同步神器
rsync -avzP ./dist/ deploy@myserver:/srv/todo-api/dist/
#   -a 归档模式（递归+保留权限时间戳） -v 详细 -z 压缩 -P 断点续传+进度
#   尾斜杠语义：./dist/ 传「目录内容」，./dist 传「目录本身」——记错会套一层目录

# tar：打包+压缩（Linux 世界的 zip）
tar czf backup-2026-11-29.tar.gz /srv/todo-api    # c 创建 z gzip f 文件名
tar xzf backup-2026-11-29.tar.gz -C /tmp/restore  # x 解压到指定目录
tar tzf backup-2026-11-29.tar.gz | head           # t 只看清单（不解压先检查——安全习惯）
```

组合成一次完整的「发布备份」流程（上线前先备份是纪律）：

```bash
ssh myserver "tar czf ~/backup/$(date +%F).tar.gz /srv/todo-api"   # 服务器侧备份
rsync -avzP ./dist/ myserver:/srv/todo-api/dist/                   # 增量上新版本
ssh myserver "sudo systemctl restart myapp"                        # 重启服务
# 回滚预案：备份包解压覆盖回旧版 → restart——与 Docker 课的回滚思想互为镜像
```

**find + xargs：按条件批量操作**。批量清理/处理文件的高频组合：

```bash
find /var/log/myapp -name "*.log" -mtime +7      # 7 天前的日志
find /var/log/myapp -name "*.log" -mtime +7 -delete   # 直接删（dry-run 先跑上一行！）
find . -name "*.tmp" -size +10M -print           # 大临时文件
find . -type f -name "*.sh" -exec chmod +x {} \;  # 批量加执行权
```

原则：**find 先「只打印」确认结果，再改成 -delete/-exec**——按错条件的批量删除不可逆，dry-run 是保命习惯。

## 常见坑

1. **坑 1：私钥权限太开放**。`id_ed25519` 权限 644 → SSH 报 `WARNING: UNPROTECTED PRIVATE KEY FILE` 并拒绝使用。`chmod 600` 修复——SSH 对私钥权限比你还严格。
2. **坑 2：chmod 777 修权限**。「Permission denied 就 777」是安全隐患大全（谁都能写改）。按最小权限给：文件 644、可执行 755、共享目录 770 + setgid。
3. **坑 3：usermod 丢了主组**。`usermod -G project bob`（漏 -a）会把 bob 从其他组全部移除——追加组永远 `-aG`。
4. **坑 4：kill -9 当第一选择**。进程没有收尾机会：数据没落盘、连接没关闭、锁没释放。先 TERM，等 3~5 秒，最后才 -9。
5. **坑 5：用 root 跑应用服务**。进程被打穿 = 整台服务器沦陷。专用低权账号 + 端口用非特权端口（>1024）+ 80/443 由 nginx 反代转发。
6. **坑 6：sudo 里用重定向**。`sudo echo x > /etc/file` 权限不够（重定向是当前用户 shell 做的）——`sudo tee /etc/file` 或 `sudo sh -c 'echo x > /etc/file'`。
7. **坑 7：rsync 尾斜杠语义搞反**。`src/` 传内容、`src` 传目录本身——目标端多出一层 dist/dist 是最常见的小事故，传完 `ls` 核对一眼。
8. **坑 8：find -delete 前不 dry-run**。按错条件的批量删除不可逆——永远先跑「只打印」版本核对清单，再改删除。

## 小练习

1. 跑通 SSH 密钥登录主线，配置 ~/.ssh/config 用别名免密登录两台（或 WSL 与本机互登）。
2. 完成多用户协作目录五步实验；然后故意给目录 chmod 644 观察 bob 的「能列不能进」，理解目录 x 的含义。
3. 进程实验：写一个死循环脚本跑后台，top 找到它的 CPU 占用，pkill 按名字终止；再用 `kill -STOP`/`-CONT` 演示暂停/恢复。
4. 权限侦探：手工制造三个 Permission denied 场景（读别人的 600 文件、进缺 x 的目录、写 755 的他人文件），分别解释原因与最小修复。
5. 思考题：「应用用专用低权账号跑」和 Windows 上「别用管理员日常办公」是不是同一个原则？写出 Linux 最小权限模型对部署流程的三条具体要求。
