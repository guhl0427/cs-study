---
id: l-docker-file
slug: docker-file
title: Dockerfile 工程化：分层缓存与多阶段构建
difficulty: 3
estMinutes: 85
tags: [Docker, 构建优化]
summary: Dockerfile 指令逐条吃透、构建缓存的命中规则（改一行代码别重装依赖）、多阶段构建把镜像从 1GB 瘦到 50MB——用体积对比实验建立优化手感。
updated: 2026-11-29
resources:
  - id: r-dockerfile-ref
    title: Dockerfile 指令参考
    url: https://docs.docker.com/reference/dockerfile/
    type: doc
    difficulty: 2
    note: 全部指令的权威语义（FROM/WORKDIR/COPY/RUN/ENTRYPOINT…）。
  - id: r-docker-best
    title: Docker 官方构建最佳实践
    url: https://docs.docker.com/build/building/best-practices/
    type: doc
    difficulty: 3
    note: 本篇「层序与缓存」「多阶段构建」的官方出处。
---

> 一句话定义：Dockerfile = 构建镜像的配方，每条指令生成一层；**层的顺序决定缓存的命中率**（常变的放后面），**多阶段构建**让最终镜像只装运行时、不装编译工具——体积从 GB 级瘦到几十 MB。

## 概念讲解

**从零写一个 Dockerfile**。承接上一篇手工 `docker run` 的要素，固化成文件：

```dockerfile
# Dockerfile —— 第一版（能用，但有毛病）
FROM node:20-alpine          # 基础镜像：起点（含 node 与 npm）

WORKDIR /app                 # 后续指令的工作目录（相当于 cd /app）

COPY package.json package-lock.json ./   # 先只拷贝依赖清单！
RUN npm ci                   # 安装依赖——独立成层

COPY . .                     # 再拷贝源代码
EXPOSE 3000                  # 声明服务端口（文档作用）
CMD ["node", "server.mjs"]   # 容器启动命令（数组形式，直接 exec，不带 shell）
```

```bash
docker build -t todo-api:1.0 .
# -t 打标签；. 是构建上下文（把哪些文件交给 Docker——.dockerignore 管这个）

docker run -d -p 3000:3000 --name todo todo-api:1.0
curl localhost:3000/api/todos
```

指令逐条吃透四个要点：

1. **FROM 选小基础镜像**：`alpine`（几十 MB）vs `debian` 系（数百 MB）——生产默认 alpine，除非依赖特殊系统库。
2. **WORKDIR 而不是 cd**：每个 RUN 都是独立 shell，cd 不跨指令生效；WORKDIR 是持久的。
3. **COPY 顺序是玄机**（下面细说）：依赖清单先拷、源码后拷。
4. **CMD 与 ENTRYPOINT 的区别**：CMD 是「默认命令可被 run 参数覆盖」；ENTRYPOINT 是「固定入口」——`docker run 镜像 sh` 能进 shell 是因为 CMD 被覆盖了。

**构建缓存：为什么 COPY package.json 要放在 COPY . . 前面**。Docker 对每层做缓存：**指令没变 + 上下文文件没变 → 直接复用缓存层**；某层失效后，其后所有层全部重建：

```text
场景 A（先 COPY . . 再 RUN npm ci）：
  改一行 server.mjs → COPY . . 层失效 → npm ci 层跟着失效 → 重装依赖（网络拉包，1~3 分钟）

场景 B（先 COPY package.json → npm ci → 再 COPY . .）：
  改一行 server.mjs → COPY . . 层失效 → npm ci 层命中缓存（package.json 没变）→ 秒级重建
```

这就是「先拷清单再装依赖再拷源码」顺序的原因——**按「变化频率」排列层序**：最稳定的（基础镜像/系统依赖）在前，最易变的（你的源码）在后。第二条纪律：`.dockerignore` 把 node_modules、.git、dist 排除出构建上下文——上下文小，传输快，还避免「本地 node_modules 覆盖容器内安装」的经典事故：

```text
# .dockerignore
node_modules
.git
dist
.env        # 秘密永远不进镜像！
*.md
```

**多阶段构建：编译环境不进最终镜像**。需要编译的场景（TypeScript、Go、前端打包）——编译工具链很大，但运行时根本不需要：

```dockerfile
# 构建阶段：全副武装的编译环境
FROM node:20-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
RUN npm run build           # 产出 dist/（编译后的 JS）

# 运行阶段：干净的小镜像，只从上一阶段拷产物
FROM node:20-alpine
WORKDIR /app
ENV NODE_ENV=production
COPY package.json package-lock.json ./
RUN npm ci --omit=dev       # 只装生产依赖（不装 devDependencies）
COPY --from=build /app/dist ./dist   # 只拷编译产物！
EXPOSE 3000
CMD ["node", "dist/server.mjs"]
```

`COPY --from=build` 是精髓：**两个阶段的文件系统完全隔离**，只有显式拷贝的文件进入最终镜像——TypeScript 编译器、devDependencies、源码统统留在构建阶段。体积对比实验（主线任务）：

```bash
# 单阶段（全量依赖+源码）vs 多阶段（仅生产依赖+产物）
docker build -t todo:mono -f Dockerfile.mono .
docker build -t todo:multi -f Dockerfile .
docker images | grep todo
# 典型结果：mono ≈ 250MB+ vs multi ≈ 80MB——拉取、启动、攻击面全部缩小
```

**RUN 合并与清理**。每条 RUN 生成一层，层里的删除不会缩小镜像（删除只是「在上层盖标记」）：

```dockerfile
# 反例：两层，rm 无法撤销 apk add 造成的体积
RUN apk add --no-cache curl
RUN rm -rf /var/cache/apk/*

# 正解：一层完成「安装+清理」（apk --no-cache 自动不缓存）
RUN apk add --no-cache curl && node -e "console.log('ok')"
# apt 系：RUN apt-get update && apt-get install -y --no-install-recommends pkg && rm -rf /var/lib/apt/lists/*
```

**启动命令的最佳实践**：容器前台进程 = 主进程，收到 SIGTERM 才能优雅关闭（呼应 Node 课的优雅关闭）：

```dockerfile
# node 直接作为 PID 1：SIGTERM 直达进程（npm run 会多包一层 shell 拦住信号）
CMD ["node", "dist/server.mjs"]
```

## 跟做主线：三个 Dockerfile 的体积与缓存对比

```bash
# 写三个文件：Dockerfile.mono（单阶段全量）、Dockerfile（多阶段）、.dockerignore
docker build -t todo:mono .          # 版本 1：先 COPY . . 再 npm ci（观察改代码后的重建耗时）
echo "// 改动一行" >> server.mjs && docker build -t todo:mono .
# 记录耗时：依赖重装，1~3 分钟

docker build -t todo:multi . && echo "// 再改一行" >> server.mjs && docker build -t todo:multi .
# 记录耗时：npm ci 层命中缓存，秒级——顺序对了缓存就命中

docker images                        # 对比三个镜像体积，填入你的记录表：
# 镜像            体积       改码后重建耗时
# todo:mono      ___MB      ___秒
# todo:multi     ___MB      ___秒
```

再补一个安全检查：`docker run --rm todo:multi ls -a /app`——确认最终镜像里没有 .env、没有 node_modules 的 devDependencies、没有 TypeScript 源码。**镜像是你发给全世界的运行包，内容最小化 = 性能 + 安全双收益**。

**ARG 与 ENV：构建期与运行期的两套变量**。这两个指令长得很像，作用期完全不同——混淆是 Dockerfile 的经典翻车点：

```dockerfile
ARG NODE_VERSION=20              # ARG：只在「构建期」有效（build 时可覆盖）
FROM node:${NODE_VERSION}-alpine
ARG APP_PORT=3000

ENV PORT=${APP_PORT}             # ENV：写进镜像，「运行期」一直存在（容器内可见）
ENV NODE_ENV=production
CMD ["node", "dist/server.mjs"]
```

```bash
# 区别验证：
docker build --build-arg APP_PORT=4000 -t todo:4000 .   # 构建时覆盖 ARG
docker run --rm todo:4000 env | grep PORT               # PORT=4000 已固化进镜像
docker run -e PORT=5000 --rm todo:4000 env | grep PORT  # 运行时 -e 再覆盖 ENV
# 经验：版本/构建参数用 ARG（不进最终镜像层）；运行配置用 ENV（可被 -e 再覆盖）
# 秘密永远既不进 ARG 也不进 ENV——build-arg 会留在镜像历史里
```

**标签管理：版本号的单一来源**。镜像 tag 应该从构建流水线自动生成，而不是每次手敲：

```bash
# 本地脚本版：从 package.json 读版本号
VERSION=$(node -p "require('./package.json').version")
SHA=$(git rev-parse --short HEAD)
docker build -t todo-api:${VERSION} -t todo-api:git-${SHA} -t todo-api:latest .
# 三个 tag 一次打全（版本/提交/最新）——发布产物可追溯，与 CI 课的 tag 策略一致
```

## 常见坑

1. **坑 1：COPY . . 一把梭**。依赖重装、上下文臃肿、秘密入镜像三重问题。按「清单→依赖→源码」拆层 + .dockerignore。
2. **坑 2：.env 进镜像**。`.dockerignore` 排除 .env，配置走环境变量（`-e` / Compose environment / 平台注入）——镜像里翻出密钥是安全事故。
3. **坑 3：RUN 里的 rm 想当然减体积**。层不可变，删除只在上层盖标记——「安装+清理」合并进同一条 RUN。
4. **坑 4：用 npm start / npm run 当 CMD**。npm 是包装器，信号转发差、还多一层进程。直接 `CMD ["node", "入口.js"]`，PID 1 收得到 SIGTERM。
5. **坑 5：alpine 依赖兼容性想当然**。musl libc 与 glibc 二进制不完全兼容，个别原生依赖（如 bcrypt 的编译版本、sharp）在 alpine 上有坑——遇到就查该包文档的 Docker 建议，或退 debian-slim。
6. **坑 6：构建上下文给 .（根目录）还不写 .dockerignore**。把整个硬盘目录树传给 Docker 守护进程——构建慢到怀疑人生。上下文 = 只含必要文件的目录。
7. **坑 7：秘密放进 build-arg**。ARG 会留在镜像层历史里，`docker history` 可见——构建期凭据（私有 npm token）用 BuildKit 的 --mount=type=secret，运行期凭据走环境变量。

## 小练习

1. 跑通主线三文件对比实验，填写体积/耗时记录表；第二次构建时观察输出里的 CACHED 行验证缓存命中。
2. 实现「改依赖」场景：npm install 一个新包后再构建，观察 COPY package.json 层失效、npm ci 重跑——理解「清单变 = 依赖层失效」的必然性。
3. 给你的 Dockerfile 加 HEALTHCHECK 指令（`HEALTHCHECK CMD wget -qO- localhost:3000/healthz || exit 1`），用 `docker ps` 看 healthy 状态——为 Compose 篇的健康检查预热。
4. 用 dive 工具（或 docker history）分析 todo:mono 的体积大头在哪一层，写一份「瘦身清单」说明每条优化对应的字节数。
5. 思考题：构建缓存命中与「镜像可复现」之间会不会冲突？（提示：npm ci 按 lock 精确安装 vs 缓存只看文件哈希——两者何时一致、何时可能各说各话？）
