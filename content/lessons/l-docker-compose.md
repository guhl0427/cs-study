---
id: l-docker-compose
slug: docker-compose
title: Compose 编排：一条命令起整套环境
difficulty: 3
estMinutes: 85
tags: [Docker, Docker Compose, 编排]
summary: 一个 YAML 描述「app + 数据库 + 缓存」全套环境：服务、网络、数据卷、健康检查与依赖顺序——团队新人 `docker compose up` 一条命令全环境就绪。
updated: 2026-11-29
resources:
  - id: r-compose-docs
    title: Compose 官方文档
    url: https://docs.docker.com/compose/
    type: doc
    difficulty: 2
    note: 文件语法权威参考；「Compose file reference」是逐项配置的字典。
  - id: r-compose-wait
    title: compose 编排示例（官方 awesome-compose）
    url: https://github.com/docker/awesome-compose
    type: doc
    difficulty: 2
    note: 常见组合（Node+Mongo、React+Node+Redis）的官方现成配方，学完本篇去抄模板。
---

> 一句话定义：Compose 用一个 YAML 文件把「多个容器的拓扑」声明化——服务怎么起、端口怎么通、数据存哪、启动顺序谁先谁后；`docker compose up` 一条命令拉起全栈，`down` 一条命令干净收场。

## 概念讲解

**为什么需要编排**。上一章手工 `docker run` 一个应用可以；真实项目是「Node 应用 + MySQL + Redis」三件套——三条 run 命令、端口互联、数据卷、启动顺序全靠记。Compose 把这些写成代码：

```yaml
# docker-compose.yml —— 本课程项目的完整环境
services:
  app:
    build: .                          # 用 Dockerfile 构建（也可用 image: 引现成镜像）
    ports:
      - "3000:3000"
    environment:
      DATABASE_URL: mysql://root:secret@db:3306/todo    # ← 主机名直接写服务名 db！
      REDIS_URL: redis://cache:6379
      JWT_SECRET: dev-secret-not-for-prod
    depends_on:
      cache:
        condition: service_healthy   # 等健康检查通过再启动 app（不只是「进程起来了」）
      db:
        condition: service_healthy
    command: sh -c "npx prisma migrate deploy && node dist/server.mjs"
                                     # 启动前先迁移数据库——部署流程代码化

  db:
    image: mysql:8
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: todo
    volumes:
      - db-data:/var/lib/mysql       # 命名卷：数据落在宿主机的 docker 卷里，容器重建不丢
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost", "-psecret"]
      interval: 5s
      timeout: 3s
      retries: 10

  cache:
    image: redis:7-alpine
    volumes:
      - cache-data:/data
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 5s
      timeout: 3s
      retries: 10

volumes:
  db-data:                           # 声明命名卷（Docker 管理，含名字的独立磁盘）
  cache-data:
```

```bash
docker compose up -d          # 一条命令：构建 + 创建网络 + 按依赖顺序起全部服务
docker compose logs -f app    # 看某服务日志
docker compose ps             # 服务状态（healthy/unhealthy 一目了然）
docker compose down           # 停止并删容器（卷默认保留——数据不丢）
docker compose down -v        # 连卷一起删（重置数据，慎用）
```

**Compose 帮你解决了三件事**，逐个理解：

**1. 服务网络：服务名即主机名**。Compose 为所有服务建独立网络，容器间用**服务名当 DNS**：`DATABASE_URL` 里的主机 `db` 直接解析到 mysql 容器——不用查 IP、不用固定端口互联。宿主机访问走 ports 映射；容器互相访问不需要 ports（网络内直接通）。

**2. 数据卷：容器的一次性 vs 数据的持久性**。三种挂载方式，用途分明：

```yaml
volumes:
  - db-data:/var/lib/mysql          # 命名卷：Docker 管理的生命周期（数据库数据首选）
  - ./src:/app/src                  # bind mount：宿主机目录直通（开发热更新用）
  - /app/node_modules               # 匿名挂载：容器内路径优先于 bind（防止宿主机的 node_modules 覆盖容器内依赖）
```

开发期组合拳：源码 bind mount（改代码容器内立即可见）+ node_modules 匿名挂载（依赖在容器内安装）——「容器即开发环境」的常见形态。

**3. 健康检查与启动顺序**。`depends_on` 默认只保证「容器启动了」，不保证「服务就绪了」——MySQL 容器进程起来后初始化还要十几秒，app 立刻连接会报错。`condition: service_healthy` + healthcheck 才是真正的「等就绪」。这暴露了分布式系统的通用规律：**服务有「进程活着」和「服务可用」两种状态**——健康检查是两者的分界线（呼应 Node 课的 /healthz 端点）。

**开发/生产同一份文件的两条路线**。Compose 文件可以叠写（override）：

```bash
# docker-compose.yml（基底：生产形态）+ docker-compose.override.yml（自动叠加：开发形态）
# dev 版差异：app 用 bind mount 源码 + command: npm run dev（热重启）
docker compose up      # 自动合并 override——开发形态
docker compose -f docker-compose.yml up   # 显式指定基底——生产形态演练
```

本课程项目（cs-study 的后端演练）实际用例：README 里的「一键起后端环境」就是 compose 文件——**环境即代码**：新人 clone 后 `docker compose up` 就有完整可用的开发环境，告别「装三天环境」。

## 跟做主线：三服务全栈环境

沿用 Node 课的 todo API（改造成 connect MySQL 的版本，或直接用 SQL 课项目的任意 Node 服务），按上面的 compose 文件跑通：

```bash
docker compose up -d
docker compose ps                       # 三个服务都应 healthy

# 验证服务发现：app 容器里 ping 数据库
docker compose exec app sh -c "getent hosts db"     # 解析出 db 容器的内部 IP

# 验证数据持久化：插一条数据 → down → up → 数据还在
curl -X POST localhost:3000/api/todos -H "Content-Type: application/json" -d '{"title":"卷验证"}'
docker compose down && docker compose up -d
curl localhost:3000/api/todos           # 数据还在（db-data 卷起作用）

# 验证健康检查依赖：故意把 redis healthcheck 改错，观察 app 起不来
docker compose logs app                 # 输出会卡在等待依赖 healthy

# 一键重置开发环境（这行命令值得背下来）
docker compose down -v && docker compose up -d --build
```

最后体会「环境即代码」的迁移演练：把 compose 文件 + Dockerfile + .env.example 给另一个没见过项目的同学（或换台机器），他能不能在 10 分钟内跑起来？能——这套配置就是合格的。

**Compose 命令速查**。up/down 之外，这七条覆盖日常运维：

```bash
docker compose up -d --build        # 改了代码后重建并重启（build + up 合体）
docker compose restart app          # 只重启某个服务（不重建）
docker compose stop / start app     # 停止/启动（保留容器）
docker compose logs -f --tail=100 app   # 跟踪某服务日志（tail 控制起点）
docker compose exec app sh          # 钻进容器（同 docker exec）
docker compose config               # 校验并渲染最终 YAML（合并 override 后的样子）——改配置先跑它
docker compose ps -a                # 全部服务状态（含已退出）
```

**profiles：一文件多形态的官方机制**。上文的 override 是「开发叠加生产」，profiles 则是「同一文件里标注哪些服务属于哪个环境」：

```yaml
services:
  app: { ... }                      # 默认总是启动
  db: { ... }
  adminer:                          # 数据库管理工具——只在 dev profile 启动
    image: adminer
    profiles: ["dev"]
  prometheus:                       # 监控——只在 ops profile 启动
    image: prom/prometheus
    profiles: ["ops"]
```

```bash
docker compose --profile dev up -d     # 带上 adminer
docker compose up -d                   # 生产形态（adminer/prometheus 不启动）
# 同一个文件服务「日常开发」与「生产部署」两种形态——比维护两份 YAML 更不易漂移
```

**卷的备份与迁移**。数据进了命名卷后，备份/迁移用不了 scp——卷的搬运要用「临时容器中转」：

```bash
# 备份：起一个临时容器挂载两个目录，tar 打包卷内容到当前目录
docker run --rm -v db-data:/data -v "$PWD":/backup alpine \
  tar czf /backup/db-data-$(date +%F).tar.gz -C /data .

# 恢复：反向解包（新机器上先创建卷）
docker volume create db-data
docker run --rm -v db-data:/data -v "$PWD":/backup alpine \
  sh -c "cd /data && tar xzf /backup/db-data-2026-11-29.tar.gz"

# 卷与 bind mount 的取舍复盘：
#   命名卷：Docker 管理、可备份迁移、跨平台安全（数据库首选）
#   bind mount：宿主机路径直通、可 git 管理（源码热更首选）但路径耦合宿主机
```

## 常见坑

1. **坑 1：depends_on 不加 condition**。容器启动 ≠ 服务就绪，app 连不上还在初始化的 MySQL。healthcheck + service_healthy 是标准解。
2. **坑 2：数据库数据没挂卷**。down 后数据蒸发（容器层随删）。数据库、上传文件、缓存持久化数据一律命名卷。
3. **坑 3：生产 compose 里写明文密码**。compose 文件进仓库，密码用 `${MYSQL_PASSWORD}` 引 .env（compose 同目录的 .env 自动注入），生产用平台 secret 管理。
4. **坑 4：容器互联靠宿主机端口**。服务间访问写 `localhost:3306`（这是容器自己的 localhost，不是 db 容器）——服务名才是网络内的正确主机名。
5. **坑 5：down -v 当常规操作**。它删除全部卷（数据全清）。日常迭代用 down；-v 只在「重置环境」时用，命令行里多看一眼再回车。
6. **坑 6：一个容器塞多服务**。「nginx+node+mysql 全塞一个容器」失去隔离与独立伸缩。每个进程一个容器（One concern per container）是编排的前提假设。
7. **坑 7：volumes 键忘了在顶层声明**。命名卷必须在顶层 volumes: 段声明（匿名卷除外）——漏声明直接 YAML 校验报错，`docker compose config` 一秒定位。
8. **坑 8：改了 compose 文件忘 --build**。代码改动后 `docker compose up -d` 不会重新构建镜像——带 --build 或先 build，否则「改了没生效」困扰新手一下午。

## 小练习

1. 跑通三服务全栈主线，完成四项验证（服务发现/数据持久/健康依赖/一键重置），记录每步现象。
2. 给 app 服务加 scale 实验：`docker compose up -d --scale app=3` 起三个应用实例（需去掉 ports 固定映射），用 `docker compose ps` 观察——理解「服务 vs 容器实例」的区别。
3. 实现开发/生产双形态：基底 compose + override，override 里 app 用 bind mount + `npm run dev`；两种形态各启动一次验证行为差异。
4. 写一个 `.env.example` 并把全部密码改成变量引用；故意漏配一个变量观察 compose 报错提示——体验配置 fail fast。
5. 思考题：Compose 的服务编排与 Kubernetes 的区别是什么？写一段「什么时候 Compose 够用、什么时候需要 K8s」的判断（提示：单机 vs 集群、自动扩缩容、声明式滚动发布）。
