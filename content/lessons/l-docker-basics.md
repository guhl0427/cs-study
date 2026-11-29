---
id: l-docker-basics
slug: docker-basics
title: 镜像与容器：把应用装进集装箱
difficulty: 2
estMinutes: 75
tags: [Docker, 部署]
summary: 镜像/容器/仓库三概念、run/exec/ps/logs 日常命令、把 Node 应用容器化——「在我电脑上是好的」从此成为历史。
updated: 2026-11-29
resources:
  - id: r-docker-docs
    title: Docker 官方文档
    url: https://docs.docker.com/
    type: doc
    difficulty: 1
    note: 安装指南与命令参考；Get Started 系列与本篇结构一致。
  - id: r-pwd
    title: Play with Docker（在线实验室）
    url: https://labs.play-with-docker.com/
    type: tool
    difficulty: 1
    note: 浏览器里给一台 4 小时寿命的 Linux 主机装 Docker 玩，本机没装环境也能学。
---

> 一句话定义：镜像 = 应用 + 依赖 + 运行环境的只读打包件，容器 = 镜像的运行实例——一次构建，处处运行，「在我电脑上是好的」变成了「每台电脑上跑的都是同一个东西」。

## 概念讲解

**容器解决什么问题**。部署的历史痛点：你本地用 Node 20 + Redis 7，服务器是 Node 16 + 没有 Redis——环境差异是 bug 之源。Docker 把「应用 + 它需要的整个环境」打包成镜像，服务器上跑的就是你本地验证过的那个镜像：

```text
虚拟机：模拟整套操作系统（GB 级、分钟级启动、重）
容器：  共享宿主机内核，只打包应用与依赖（MB 级、秒级启动、轻）
        隔离的是「进程视角」——每个容器有自己的文件系统/网络/进程空间
```

三个概念的关系：

```text
镜像（image）：只读模板，类似「安装光盘」/「类」
容器（container）：镜像运行起来的实例，类似「安装好的系统」/「对象」——可同时跑多个
仓库（registry）：存镜像的地方，Docker Hub = 官方公共仓库（GitHub 之于 git）
```

**装好就玩**：Windows/macOS 装 Docker Desktop，Linux 按官方脚本。然后命令五连：

```bash
docker run hello-world        # 拉 hello-world 镜像并运行——验证安装

docker run -d -p 8080:80 --name web nginx
# -d 后台运行；-p 宿主机8080端口→容器80端口（端口映射）；--name 起名

docker ps                     # 运行中的容器（-a 加上已停止的）
docker logs web               # 看容器日志（-f 跟踪）
docker exec -it web bash      # 钻进容器开个 shell（像 ssh 进去）
docker stop web && docker rm web    # 停止并删除
docker images                 # 本地镜像列表
docker rmi nginx              # 删镜像
```

每个参数都在回答一个问题：`-d`「怎么跑」（前台看日志/后台托管）、`-p`「怎么访问」（宿主机端口转发）、`--name`「叫什么」（方便后续命令引用）。**容器是一次性的**——删除容器不心疼，数据要放「卷」（Compose 篇细讲），这是容器的核心心智。

**容器生命周期图**：

```text
docker pull    镜像仓库 →→ 本地镜像
docker run     本地镜像 →→ 运行中容器 ──docker stop──→ 已停止容器 ──docker rm──→ 消失
                              │ docker exec 钻入 │ docker logs 看日志 │ docker inspect 看配置
```

**跟做主线：把 Node 应用容器化**。用上一门课的 todo API 项目（没有就用最小 Express 应用）：

```bash
mkdir docker-demo && cd docker-demo
npm init -y && npm install express
```

```js
// server.mjs —— 最小待办 API（内存版即可）
import express from 'express';
const app = express();
app.use(express.json());
const todos = [{ id: 1, title: '被容器化的第一条待办', done: false }];

app.get('/api/todos', (req, res) => res.json(todos));
app.listen(process.env.PORT ?? 3000, () => console.log('listening'));
```

第一步先手工跑通「容器里跑 Node」：拉官方 Node 镜像、把代码挂进去、起服务：

```bash
docker run -d --name todo-manual \
  -p 3000:3000 \
  -v "$PWD:/app" -w /app \
  node:20-alpine \
  sh -c "npm install && node server.mjs"
# -v 把当前目录挂进容器的 /app（bind mount：宿主机文件双向同步）
# -w 设置工作目录
# node:20-alpine 指定镜像与版本（alpine = 精简发行版，几十 MB）
# 最后是要在容器里执行的命令

curl http://localhost:3000/api/todos      # 容器里的服务，宿主机直接访问
docker logs todo-manual                    # 看应用日志
```

这条 `docker run` 手工版揭示 Docker 的全部要素：**基础镜像（node:20）+ 代码挂载 + 端口映射 + 启动命令**。手工版的问题：换个机器要重新敲命令、依赖没固化、没有版本——所以需要 Dockerfile（下一篇）把这些固化成「配方」。

**理解镜像分层**（先建立直觉，下一篇深入）：

```bash
docker history node:20-alpine
# 输出一层层的 layer：基础发行版 → node 安装 → 环境变量 → ……
# 镜像是「洋葱」：一层叠一层，层可复用（多个镜像共享同一基础层，磁盘省空间）
```

数据去哪了？容器内写的数据随容器删除而消失（可写层跟着容器走）——验证一下：

```bash
docker exec todo-manual sh -c "touch /app/data.txt"    # 容器内写文件
docker stop todo-manual && docker start todo-manual     # 停止重启：数据还在（容器没删）
docker rm -f todo-manual && docker run --name todo-manual2 ...   # 换新容器：data.txt 没了
# 结论：容器 = 一次性；要留下来的数据放卷（volume），代码进镜像/仓库
```

「容器是一次性的，数据用卷」这个心法先记住，Compose 篇把卷配置展开。

**容器的网络模型**。`-p` 背后的网络细节值得一次讲清——容器网络有四种模式，日常两种：

```bash
docker run -d -p 8080:80 nginx      # bridge 模式（默认）：容器在独立网桥网段
# 数据路径：宿主机 8080 → iptables/NAT → 容器内 80
# 容器之间：同一 bridge 网络内用「容器 IP」或「容器名」互通（自定义网络才有 DNS）

docker network create app-net       # 自定义网络：容器名解析（DNS）的关键！
docker run -d --network app-net --name db mysql:8
docker run -d --network app-net --name app todo-api
docker exec app ping db             # 用容器名直接 ping 通（Compose 的服务名解析就是它）
# 默认 bridge 网络没有 DNS——这正是「要用 Compose/自定义网络」的原因

docker run -d --network host nginx  # host 模式：容器直接用宿主机网络栈（无隔离，性能最高）
docker run -d --network none xxx    # none：无网络（离线任务）
```

理解网络模型后，「容器连不上数据库」一类问题的检查清单就成形了：**同一网络吗（docker network inspect）→ 容器名对吗 → 端口对吗（容器内部端口，不是映射端口）→ 防火墙放行吗**。

**常用体检命令补充**。前文的五连之外，这五条覆盖日常 90% 的「看情况」需求：

```bash
docker stats                        # 容器级 CPU/内存实时监控（top 的容器版）
docker inspect --format='{{.State.Health.Status}}' todo   # 提取健康状态
docker port todo                    # 看端口映射关系
docker cp ./local.txt todo:/app/    # 宿主机↔容器拷贝（应急调文件）
docker system df                    # Docker 磁盘占用总览（镜像/容器/卷/缓存）——磁盘满排查第一站
```

**三类应用的容器化案例集**。主线容器化了 Node 应用——把方法论推广到另外三类常见形态，各自的关键差异一次看清：

```bash
# 1. Python 应用：版本固定 + 依赖分层（与 Node 同款思路）
docker run -d --name py-app -p 5000:5000 \
  -v "$PWD:/app" -w /app python:3.12-slim \
  sh -c "pip install -r requirements.txt && python app.py"

# 2. 静态站点（构建产物）：nginx:alpine 直接托管
docker run -d --name site -p 80:80 \
  -v "$PWD/dist:/usr/share/nginx/html:ro" nginx:alpine
# :ro 只读挂载——静态资源无需写权限；生产配合多阶段构建把 dist 打进镜像

# 3. 数据库（如 Redis）：数据目录挂卷 + 命令参数
docker run -d --name cache -p 6379:6379 \
  -v cache-data:/data redis:7-alpine redis-server --appendonly yes
# 注意最后一段：镜像的默认启动命令可以被替换——传参即改配置
```

三个案例揭示的通用规律：**任何容器化 = 基础镜像选型 + 代码/数据挂载方式 + 端口与启动命令**三件事的组合。拿到一个新应用，先回答「它需要什么运行时、读写什么路径、监听什么端口」，容器化方案自然浮现——这也是读别人 Dockerfile 的快速入门框架。

**官方镜像的文档怎么读**。Docker Hub 每个镜像页的「How to use」都长一个样，学会读它就能接手任何镜像：

```text
以 redis 为例（hub.docker.com/_/redis）：
  Supported tags        选版本：7-alpine（生产）vs 7（调试）vs latest（别用）
  Environment Variables 支持的环境变量（密码/持久化开关等）
  Data persistence      官方推荐的数据目录挂载点（/data）
  Command line args     默认命令与传参方式（redis-server --appendonly yes）
  Health check 示例     官方建议的探活命令（redis-cli ping）
```

## 常见坑

1. **坑 1：`latest` 标签的幻觉**。`node:latest` 今天和下个月不是同一个版本——**永远锁定具体版本**（`node:20-alpine`），构建才可复现。
2. **坑 2：数据写容器内层**。删容器=删数据。数据库文件、上传文件一律用卷（volume）或挂载目录。
3. **坑 3：端口映射方向记反**。`-p 宿主机:容器`——访问宿主机 8080 打到容器 80；反了直接连接拒绝。
4. **坑 4：容器名重复冲突**。`docker run` 报 name already in use——`docker rm` 旧的，或用随机名 + `docker ps` 管理。脚本里常用 `--rm`（退出即删，适合临时任务）。
5. **坑 5：忘了 Windows 路径格式**。Git Bash 下 `$PWD` 可用；PowerShell 里写 `${PWD}` 或绝对路径；Docker Desktop 的文件共享设置要包含项目盘符。
6. **坑 6：把 Docker Desktop 卡顿归罪于容器**。Windows 上 Docker Desktop 跑在 WSL2 里，先 `wsl --status` 检查 WSL 健康度；内存限制在 Desktop 设置里调。
7. **坑 7：默认 bridge 网络里用容器名互联**。默认网络没有 DNS 解析——容器名互通必须用自定义网络（或 Compose），这是「ping 不通隔壁容器」的头号原因。
8. **坑 8：容器内时区默认 UTC**。日志时间与本地差 8 小时让排障混乱——`-e TZ=Asia/Shanghai`（应用支持时）或挂载 /etc/localtime。

## 小练习

1. 跑通命令五连与主线容器化，记录每步输出；用 `docker exec` 钻进容器执行 `node -v` 验证版本。
2. 完成数据消失实验：容器内写文件 → rm 容器 → 新容器验证文件没了；再用 `-v datavol:/app/data`（命名卷）重做，观察卷的数据跨容器存活。
3. 起 MySQL 与 Redis 容器各一个（`mysql:8`、`redis:7`），用 redis-cli 容器互通测试（`docker exec -it redis容器 redis-cli ping`）——练习端口映射与容器互联的直觉。
4. 用 `docker history` 对比 `node:20-alpine` 与 `node:20` 的层数与体积，写下「为什么生产镜像偏好 alpine」的完整分析。
5. 思考题：「容器是一次性的」这个心智对开发工作流有什么影响？（提示：数据库该不该放容器里？日志该往哪打？哪些东西必须卷化/仓库化？）
