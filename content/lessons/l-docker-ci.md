---
id: l-docker-ci
slug: docker-ci
title: 从本地到服务器：镜像仓库与 CI 部署
difficulty: 3
estMinutes: 85
tags: [Docker, CI/CD, 部署]
summary: 镜像 push/pull 与 tag 策略、GitHub Actions 自动构建推送、服务器 pull + compose 重启——打通「git push 到生产更新」的最后一公里。
updated: 2026-11-29
resources:
  - id: r-docker-push
    title: Docker 官方 · Push/pull 镜像
    url: https://docs.docker.com/get-started/docker-concepts/building-images/build-tag-and-publish-an-image/
    type: doc
    difficulty: 2
    note: tag 与仓库概念的正篇。
  - id: r-actions-docs
    title: GitHub Actions 文档
    url: https://docs.github.com/actions
    type: doc
    difficulty: 2
    note: 本篇 workflow 语法逐项参考；cs-study 仓库自己的 deploy.yml 是现成示例。
  - id: r-swe-cicd
    title: 平台《软件工程实践》· CI/CD 篇
    url: https://github.com/guhl0427/cs-study
    type: doc
    difficulty: 2
    note: Actions 的三层结构（事件/作业/步骤）在那篇讲过，本篇专注部署链路。
---

> 一句话定义：部署链路四站——CI 构建+测试 → 打镜像推仓库 → 服务器 pull 最新镜像 → compose 滚动重启；「git push 一发，生产自动更新」的自动化，本质是把这四步脚本化并守住质量门。

## 概念讲解

**镜像仓库：跨机器传输的标准通道**。本地构建的镜像怎么上服务器？不是 scp 文件夹，而是走仓库：

```bash
# 本地：打 tag 推送（tag 全名 = 仓库地址/命名空间/名字:标签）
docker build -t ghcr.io/yourname/todo-api:1.0.0 .
docker push ghcr.io/yourname/todo-api:1.0.0

# 服务器：拉取运行
docker pull ghcr.io/yourname/todo-api:1.0.0
docker run -d -p 3000:3000 ghcr.io/yourname/todo-api:1.0.0
```

仓库三选一：**Docker Hub**（公共默认）、**GHCR**（GitHub Container Registry，配合 Actions 最顺）、**阿里云 ACR**（国内拉取快）。登录用 `docker login`（PAT/密码）。

**tag 策略：可回滚的关键设计**。每个镜像必须能明确对应「哪次构建」：

```text
tag 三件套（每个发布都要打全）：
  todo-api:1.2.0        语义化版本（手动/CI 注入）
  todo-api:git-8f3e2a1  git commit 短哈希（追溯：这镜像对应哪次提交）
  todo-api:latest       最新（方便但危险——见下）

纪律：latest 会漂移（今天和昨天不是同一镜像），生产回滚靠版本 tag 而不是 latest；
     版本号来源单一（package.json 或 git tag），CI 读取注入，不手工对齐。
```

**CI 部署链路：把四站写进 workflow**。接软件工程课的 Actions 三层结构（事件→作业→步骤），部署版 workflow：

```yaml
# .github/workflows/deploy.yml
name: build-and-deploy
on:
  push:
    branches: [main]           # 主干合并 → 触发部署链路

jobs:
  build-push:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write          # 允许推 GHCR
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: npm }
      - run: npm ci
      - run: npm test          # 质量门：测试不过不部署！
      - name: Login GHCR
        uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - name: Build & push
        uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest

  deploy:
    needs: build-push          # 构建成功才进入部署作业
    runs-on: ubuntu-latest
    steps:
      - name: SSH deploy
        uses: appleboy/ssh-action@v1
        with:
          host: ${{ secrets.SERVER_HOST }}
          username: ${{ secrets.SERVER_USER }}
          key: ${{ secrets.SERVER_SSH_KEY }}
          script: |
            cd /srv/todo-api
            docker compose pull          # 拉最新镜像（compose 文件里 image: 写 GHCR 地址）
            docker compose up -d --remove-orphans
            docker image prune -f        # 清理旧镜像防磁盘堆积
```

逐点拆解这段 workflow 的工程要点：

1. **质量门前置**：`npm test` 在构建镜像之前——不过测试连镜像都不该生成（呼应测试金字塔：CI 是质量关卡，不是打包器）。
2. **机密走 secrets**：服务器地址/SSH 私钥全部进 GitHub Secrets，workflow 文件里只有引用；SSH key 用专用的部署密钥（最小权限），不用个人钥匙。
3. **tag 用 git sha**：`${{ github.sha }}` 让每个镜像可追溯到具体提交——回滚 = 把 compose 文件里的 image tag 改回旧 sha 再 up。
4. **deploy 依赖 build**：`needs: build-push` 保证顺序与失败短路——构建失败，部署作业不跑。
5. **服务器侧极简**：`pull + up -d` 两行——因为所有复杂性都已固化在镜像与 compose 文件里，服务器只是「仓库的搬运工」。

**回滚与发布节奏**。自动化链路的价值一半在发布、另一半在回滚：

```bash
# 回滚流程：找到上一个正常版本的 sha，改 compose 的 image tag，重启
ssh server "cd /srv/todo-api \
  && sed -i 's|todo-api:8f3e2a1|todo-api:5c9d77e|' docker-compose.yml \
  && docker compose up -d"
# 更稳妥的姿势：compose 文件里 image: ghcr.io/xxx/todo-api:${APP_TAG}，回滚只改一个环境变量
```

发布节奏的判断：小团队/个人项目「主干绿了就部署」（持续部署）完全够用且反馈最快；需要人工把关时在 deploy 前加 `environment: production`（GitHub 环境保护规则，可要求手动批准）——**自动化的深度跟着团队规模走**。

## 跟做主线：完整跑一遍部署链路

没有真服务器也能全链路演练——用第二台「当服务器」的机器（云主机/虚拟机/同机另一目录 + 不共享 Docker 资源）：

```bash
# 站点 1（本地当 CI 模拟）：
docker build -t ghcr.io/YOURNAME/todo-api:test1 .
docker login ghcr.io            # 用 GitHub PAT（勾选 write:packages）
docker push ghcr.io/YOURNAME/todo-api:test1

# 站点 2（服务器模拟）：
mkdir /srv/todo-api && cd /srv/todo-api
# 放一份 docker-compose.yml，image: 指向 ghcr.io/YOURNAME/todo-api:test1
docker login ghcr.io
docker compose up -d
curl localhost:3000/api/todos

# 修改代码 → 重新构建 test2 → push → 服务器侧 pull + up -d → 验证更新生效
```

跑通后把 workflow 文件写进项目，观察 Actions 页面的每次 push：绿勾链路 = 「测试→构建→推送→部署」全自动。最后思考故障预案：部署后 healthz 挂了怎么办（回滚到旧 sha）、镜像推不上去怎么办（凭据过期）、服务器磁盘满怎么办（prune 定期清理）——**部署链路的可靠性 = 每一站的故障都有预案**。

**部署故障演练清单**。链路自动化之后，「每一站坏掉会怎样」要有答案——定期演练这五个故障：

```text
□ CI 凭据失效：撤销 GHCR token → 观察构建失败的表现 → 修复流程（轮换凭据）走一遍
□ 仓库不可达：服务器上 docker login 失效 → compose pull 报错 → 补登录的应急手册
□ 磁盘写满：故意填满 /var/lib/docker → push/pull 全挂 → prune 清理 + 磁盘告警确认
□ 镜像回滚：部署坏版本 → 2 分钟内回滚到上一 sha（本文流程）→ 计时并记录堵点
□ SSH 通道丢失：部署密钥撤销 → 用备用通道（云厂商 web 终端）恢复部署能力
每次演练输出：演练时间、发现的堵点、修复动作、复验日期
```

演练的意义在 Docker/Compose 课程里一以贯之：**预案没跑过就不算预案**——真出事故时你需要的不是文档，是肌肉记忆。

**私有仓库与国内加速**。真实部署常遇到两个环境问题，各留一招：

```bash
# 1. 私有仓库（内网 Harbor/阿里云 ACR）：登录、推送、compose 引用一条龙
docker login registry.example.com
docker tag todo-api:1.0 registry.example.com/infra/todo-api:1.0
docker push registry.example.com/infra/todo-api:1.0
# compose 里 image: registry.example.com/infra/todo-api:1.0

# 2. 国内拉取慢：给 Docker daemon 配镜像加速器（/etc/docker/daemon.json）
# { "registry-mirrors": ["https://<你的加速器地址>"] } → systemctl restart docker
```

## 常见坑

1. **坑 1：生产用 latest tag**。latest 漂移 + 回滚无锚点。版本 tag + git sha 双轨，latest 只做开发便利。
2. **坑 2：secrets 明文写进 workflow**。密码/密钥一律 GitHub Secrets；日志输出 secrets 会被打码，但自己在 echo 里拼出来就白瞎了。
3. **坑 3：测试失败还部署**。CI 的第一职责是质量门——部署作业用 needs 挂在测试之后，任何一门红灯全链路停止。
4. **坑 4：服务器从不清理旧镜像**。每次部署新增几百 MB，磁盘迟早打满，compose pull 都会失败。定期 `docker image prune -f`（或 CI 里带清理步骤）。
5. **坑 5：SSH action 权限过大**。部署密钥能用 root 就用 root 的个人 key——给部署开专用账号 + 精确目录权限，泄露损失可控。
6. **坑 6：只测过「部署成功」没演练过「回滚」**。真出事故时回滚脚本从没跑过、compose 文件结构已变——回滚流程要定期演练，才能在事故时信手拈来。
7. **坑 7：workflow 的 action 版本钉 @main**。actions/checkout@main 意味着某天官方推个破坏性改动你的 CI 就红——永远钉主版本（@v4），升级是显式动作。

## 小练习

1. 跑通双站点演练全链路，记录每一步的耗时分布（构建/推送/拉取/重启）。
2. 给 workflow 加版本 tag 路由：push 到 main 部署 latest，打 v* tag 时额外产出 `1.2.3` 版本镜像（提示：on.push.tags 过滤 + 条件步骤）。
3. 演练一次回滚：部署 test2 后故意引入 bug 再部署 test3，然后按文中流程回滚到 test2，全程计时——目标 2 分钟内完成。
4. 给部署加守门：deploy 作业的 script 先 curl healthz，失败则自动回滚上一版镜像（提示：记录上一版 tag，curl 失败时 sed 回切 + up -d）。
5. 思考题：「持续部署」把 git push 直接接到生产，安全感来自哪里？列出支撑它的三个前提（测试覆盖、灰度/回滚、监控告警），并评估你当前项目三个前提各打几分。
