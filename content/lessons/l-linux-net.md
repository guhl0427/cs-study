---
id: l-linux-net
slug: linux-net
title: 网络排查与安全基线
difficulty: 3
estMinutes: 80
tags: [Linux, 网络, 安全]
summary: ss/curl/ping 的服务器视角用法、端口被谁占用、防火墙放行、SSH 加固清单——把「服务起了但连不上」这类经典问题的排查路径走通。
updated: 2026-11-29
resources:
  - id: r-net-course
    title: 平台《计算机网络入门》课程
    url: https://github.com/guhl0427/cs-study
    type: doc
    difficulty: 1
    note: TCP/HTTP/DNS 的原理在那门课；本篇是「服务器视角」的实操补全。
  - id: r-ssh-hardening
    title: OpenSSH 安全加固指南
    url: https://www.ssh.com/academy/ssh/harden
    type: doc
    difficulty: 3
    note: sshd_config 各项加固指令的说明，本篇清单的展开版。
---

> 一句话定义：服务器网络的日常 = 「确认监听」（ss）+「连通测试」（curl/ping）+「防火墙放行」（ufw）+「进门加固」（ssh）——「服务起了但连不上」的问题一定出在这四环的某一环。

## 概念讲解

**ss：谁在监听、谁连着我**。netstat 的现代替代（更快更全）：

```bash
ss -tlnp                 # TCP 监听端口（t=tcp, l=listening, n=数字显示, p=进程）
# 输出解读：
# LISTEN  0  128  0.0.0.0:3000   users:(("node",pid=1234))
#   ── 0.0.0.0 = 监听所有网卡（外部可访问）；127.0.0.1 = 只听本机回环（外部进不来！）

ss -tnp                  # 已建立的连接（看谁连着我、连着谁）
ss -tn state established '( dport = :443 )'    # 状态过滤语法
sudo ss -tlnp | grep :80         # 80 端口被谁占了——经典问题
```

「服务起了但连不上」的第一嫌疑：**应用监听了 127.0.0.1 而不是 0.0.0.0**——很多框架默认只听 localhost，服务器视角看就是「外部永远连不上」。修正：启动参数绑定 `0.0.0.0`（配合防火墙白名单控制暴露面）。`ss` 是这个问题的显微镜：LISTEN 行的地址列一秒定性。

**ping 与 curl：连通性分层测试**。网络问题按层排查——不同工具测不同层：

```bash
ping 8.8.8.8              # 第 3 层通不通（IP 层；国内测 baidu.com 更稳）
ping db-server            # DNS（名字解析）+ IP 一起测——服务名解析失败先 ping 一下
curl -v http://localhost:3000/healthz   # 第 7 层通不通（HTTP 应用层）
curl -I https://example.com             # 只要响应头（状态码+头部）
curl -v telnet://db-host:5432            # 端口连通性（TCP 层握手测试）
# -v 的价值：每一步（DNS 解析→TCP 连接→TLS 握手→请求发出→响应）都打出来，断在哪一步一目了然
```

网络课的分层模型在这里变成排查清单：**ping 不通查 IP/路由，curl TCP 阶段失败查端口/防火墙，TLS 失败查证书，HTTP 阶段失败查应用**。curl 是服务器上的万能探针——接口调试课的方法论（状态码字典、计时诊断）在这里全部适用。

**ufw：防火墙的门禁系统**。Ubuntu 的防火墙前端（底层 nftables/iptables），心智是「默认全关、逐个放行」：

```bash
sudo ufw status verbose              # 当前规则（默认 inactive——很多人不知道自己根本没开防火墙）
sudo ufw default deny incoming       # 默认：进站全拒（门禁基线）
sudo ufw default allow outgoing      # 出站默认放行

sudo ufw allow 22/tcp                # SSH 必须第一个放行！否则下一行把自己锁在门外
sudo ufw allow 80,443/tcp            # Web 端口
sudo ufw allow from 10.0.0.5 to any port 5432   # 只允许内网 IP 访问数据库端口
sudo ufw enable                      # 启用（前面规则就绪再开）
sudo ufw delete allow 3000/tcp       # 应用端口不该暴露公网——删除规则（nginx 反代来对外）
```

黄金法则：**应用端口（3000 等）不对公网开放**，公网只留 80/443 由 nginx 反代；数据库端口只对内网/本机开放。暴露面最小化 = 攻击面最小化。云服务器的安全组（阿里云/腾讯云控制台）是另一层门禁，两层都要放行才通——「明明 ufw allow 了还是不通」多半是安全组没配。

**SSH 加固清单**。进门通道是攻击重灾区（全网扫描爆破 22 端口的自动化攻击每分钟都有），加固五件套写进 `/etc/ssh/sshd_config`：

```text
Port 2222                    # ① 改端口：躲开全網扫描（治标但成本极低）
PermitRootLogin no           # ② 禁 root 直登：攻击者猜不到用户名组合
PasswordAuthentication no    # ③ 只许密钥：密码爆破整体失效
MaxAuthTries 3               # ④ 限尝试次数
AllowUsers deploy            # ⑤ 白名单用户

# 改完 sudo systemctl reload sshd —— 先开新终端测试新配置能登录，再断开旧会话！
# （配置错把自己锁在门外是真实事故：务必保留已登录的旧会话做备份通道）
```

进阶层：fail2ban（自动封爆破 IP）、双因素（2FA）、跳板机。个人项目做到五件套已超过大多数教程水平。

**跟做主线：一次「连不上」的完整破案**

```bash
# 场景：部署了 API，浏览器访问 http://server-ip:3000 超时。按层排查：

# 1. 应用层：服务真的在跑吗？
systemctl status myapp                        # active (running) ✓

# 2. 监听层：监听地址对吗？（头号嫌疑）
sudo ss -tlnp | grep :3000
# 输出 127.0.0.1:3000  → 破案！只听回环，外部连不上
# 修复：启动参数绑定 0.0.0.0，重启服务后确认输出 0.0.0.0:3000

# 3. 防火墙层：放行了吗？
sudo ufw status                               # inactive → 根本没开防火墙（另一常见形态）
sudo ufw allow 22/tcp && sudo ufw allow 3000/tcp && sudo ufw enable
# 云服务器再查安全组控制台是否放行 3000

# 4. 链路层：从本机 curl 验证
curl -v localhost:3000/healthz                # 应用层正常响应 ✓
# 浏览器再试 http://server-ip:3000 —— 通了

# 5. 收尾：按最小暴露面原则修正架构（3000 收回内网，nginx 反代 443）
sudo ufw delete allow 3000/tcp
# nginx 配置 443 → proxy_pass localhost:3000，certbot 一条命令上 HTTPS
sudo certbot --nginx -d yourdomain.com
```

破案过程演示了四环排查顺序：**服务状态 → 监听地址 → 防火墙/安全组 → 应用响应**——由近及远、每步证伪一个假设。这个顺序比任何工具都重要。

## 进阶武器：curl 计时诊断与 DNS 实验

四环排查之外的精确武器——curl 的 `-w` 把「慢在哪一段」量化成数字（呼应性能课的分段归因）：

```bash
curl -o /dev/null -s -w \
  'DNS %{time_nametlookup}s | TCP %{time_connect}s | TLS %{time_appconnect}s | 首字节 %{time_starttransfer}s | 总计 %{time_total}s\n' \
  https://example.com
# 输出示例：
# DNS 0.031s | TCP 0.048s | TLS 0.096s | 首字节 0.184s | 总计 0.201s
# 逐段读法：
#   DNS 长        → 域名解析问题（换 DNS / hosts 固定）
#   TCP 长        → 网络距离/丢包（CDN 该上场了）
#   TLS-TCP 长    → 证书链/握手配置问题
#   首字节-TLS 长 → 服务器处理慢（后端瓶颈，回到应用层排查）
# 与 LCP 四段归因同一思想：分段测量，责任到段
```

**DNS 实验三连**（理解解析链路，呼应网络课的 DNS 篇）：

```bash
# 1. 查看完整解析链：本地缓存 → 递归服务器 → 权威服务器
nslookup example.com                  # 快速查（走系统配置的 DNS）
dig example.com +short                # 简洁版答案
dig example.com                       # 全量：QUESTION/ANSWER/AUTHORITY 各节 + TTL

# 2. hosts 劫持实验：把某域名指到本地
echo "127.0.0.1 test.local" | sudo tee -a /etc/hosts
curl http://test.local:3000/          # 现在解析到本机——调试「域名还没生效」的神器
# 排障应用：怀疑 DNS 污染/缓存时，dig 对比 hosts 固定后 curl 的差异
# 记得清理：编辑 /etc/hosts 删掉测试行（忘了它会让以后的排查更加混乱）

# 3. TTL 观察：dig 输出的 TTL 数字随本地缓存递减——理解「为什么改 DNS 记录要等」
```

**mtr：链路质量透视**（ping/traceroute 的合体）：

```bash
mtr -rw example.com     # 报告模式：每一跳的丢包率/延迟一目了然
# 输出列：Loss% / Snt / Avg / Best / Wrst——定位「慢在我家、运营商还是目标机房」
# 排障应用：用户反馈「访问慢」，mtr 报告直接甩给云厂商工单，数据说话
```

**排查命令速查卡**。本篇与日志篇的命令浓缩成一张「出事时按序查」的卡片，建议打印贴在工位：

```text
服务没通？按序五查（每查一步排除一个假设）：
  1. systemctl status myapp            服务活着吗？
  2. sudo ss -tlnp | grep :PORT        监听地址对吗（0.0.0.0 vs 127.0.0.1）？
  3. sudo ufw status / 云安全组        防火墙两层都放行了吗？
  4. curl -v localhost:PORT/healthz    本机应用层响应正常吗？
  5. curl -v http://server-ip:PORT     从外部视角复现（对比第 4 步差异定位层）

网络慢？分段计时：
  ping <host>                          IP 层 + DNS
  mtr -rw <host>                       逐跳丢包/延迟
  curl -w 计时模板                     DNS/TCP/TLS/首字节四段归因

安全复核（接手新机器必跑）：
  sudo ufw status verbose              防火墙基线
  sudo ss -tlnp                        全部监听面（有无多余暴露）
  cat /etc/ssh/sshd_config | grep -E "PermitRoot|Password"   SSH 基线
  sudo lastb | head                    最近失败登录（爆破迹象）
```

这张卡的哲学与日志篇十步模板一致：**故障排查从「自由发挥」变成「按清单执行」**——每一步排除一个假设，五步之内定位层位。

## 常见坑

1. **坑 1：监听 127.0.0.1 就以为服务挂了**。「外部连不上」九成是监听地址或防火墙，先 `ss` 看地址列再喊救命。
2. **坑 2：ufw enable 前没放行 SSH**。规则默认全拒时开启防火墙 = 把自己锁在门外。**allow 22 永远是第一条**；云上再留控制台的 VNC 救命通道。
3. **坑 3：改 sshd 配置直接断开会话**。配置写错 + 断开 = 永远进不去。改完先开新终端验证，旧会话保持到最后。
4. **坑 4：数据库端口对公网开放**。3306/5432/6379 对全网开放等于把数据库挂上靶场——ufw 只对内网/本机放行，或干脆不 listen 公网 IP。
5. **坑 5：以为开过防火墙**。Ubuntu 默认 ufw inactive——多数服务器其实裸奔。`ufw status` 确认基线是运维接手新机器的第一动作。
6. **坑 6：ping 不通 = 服务挂了**。ping 测的是 IP 层，被禁 ICMP 或防火墙挡了也会不通——分层测试（ping + curl -v）分开定位，别用一个工具下结论。
7. **坑 7：改了 /etc/hosts 忘了清理**。测试行留在 hosts 里会让未来某天的「为什么连到了奇怪的 IP」排查变成灵异事件——实验完立即清理，并在提交记录里注明。
8. **坑 8：证书问题只看浏览器**。curl -v 才能看到握手细节（证书过期/链不完整/域名不匹配三种错的明确报错），`openssl s_client -connect host:443` 是更底层的证书诊断仪。

## 小练习

1. 跑通「连不上」破案主线，制造监听回环、防火墙未开、安全组未放行三种故障，各用 ss/ufw/status 定位一次。
2. 用 curl -v 分析三段输出：正常响应、TCP 拒绝（服务没起）、TLS 失败（证书错）——写出每段在「哪一层断掉」的判断依据。
3. 完成 SSH 加固五件套，实测：改端口后旧端口连不上、密码登录被拒、密钥登录正常；保留旧会话验证「锁门流程」。
4. ufw 规则设计题：一台服务器跑 nginx(80/443) + API(3000) + MySQL(3306，只给本机 nginx 用) + SSH——写出完整规则集并逐条说明为什么这样设计。
5. 思考题：服务器安全基线（防火墙+SSH 加固+最小权限）与 Docker 课的「镜像最小化」、Node 课的「错误信息不外泄」是不是同一哲学？用一句话概括这个哲学。
6. curl 计时实验：对你部署的站点与一个知名大站各跑一次 -w 计时，逐段对比记录「哪一段差距最大」——写出你的判断（距离问题还是服务问题）。
7. mtr 实战：对你的服务器与国内任一大站各跑 `mtr -rw`，对比丢包率与每跳延迟曲线——学会把报告读成「链路故事」。
