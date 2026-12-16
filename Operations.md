# 部署与运维

本页面向负责服务器部署与日常运维的同学，概括生产环境如何运行、如何安装与更新、如何备份与排障。逐项细节以仓库内文档为准：[部署与运维指南](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/operations/deployment.md) · [配置参考](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/configuration.md)。

## 运行架构

生产环境是 **Nginx + Docker 容器**（容器内 Gunicorn ASGI / `UvicornWorker`）；数据库缺省为 SQLite 单文件，可切换 PostgreSQL；前端（React）的构建产物由 Django 直接托管，没有独立的前端服务。宿主机上只留 nginx、PostgreSQL / pgbouncer、Redis 与运行时资产。

```text
浏览器
  ↓  HTTP/1.1（有证书后可 HTTP/2）
Nginx
  ├── /static/ → 静态文件（collectstatic 产物）
  ├── /media/  → 用户上传文件
  └── 其余路径（含 WebSocket 升级）
        ↓  一律 HTTP/1.1 + Upgrade（unix socket）
      Docker 容器 club-app（network_mode: host）
        └── Gunicorn UvicornWorker × N → Django ASGI
```

关键点：

- 容器内 Gunicorn 只监听安装目录下的 unix socket（`run/gunicorn.sock`），对外只有 Nginx 的 80 / 443；不需要开放其他端口。
- **缺省单 worker**：不配 Redis 时内存通道层（`InMemoryChannelLayer`）不能跨进程扇出——保持 1 个 worker（[ADR-0015](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0015-channels-without-redis.md)）；配置 `REDIS_URL` 后可提高 `GUNICORN_WORKERS`（[ADR-0021](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0021-postgresql-redis-and-multiworker.md)；SQLite 怕多写者，多 worker 建议同时切 PostgreSQL）。
- **PostgreSQL 连接池**：支持 pgbouncer 的 transaction pooling——`DB_PORT` 指向池端口即可；服务端游标与 psycopg3 自动 prepared statements 已在配置中关闭，无需额外设置。
- WebSocket 两条：`/ws/messaging/`（须登录，推私信 / 通知）与 `/ws/exam-board/`（匿名可连的教室看板广播）。
- **没有更新守护进程**：旧的 `common/updater.py` 已于 2026-11-20 弃用；生产升级由 CI 推镜像、`club-deploy.timer` 在夜间窗口内重建容器（见下）。
- Nginx 两段协议：浏览器 → Nginx 用 HTTP/1.1（有 TLS 后可开 HTTP/2）；Nginx → Gunicorn **一律 HTTP/1.1**，必须透传 `Upgrade` / `Connection` 头；整站一个 `location /` 反代到 unix socket 即可，不要按路径拆成两套上游协议。

## 首次搭建（容器宿主）

生产采用容器化运行，首次搭建用 `scripts/install-docker-host.sh`：

```bash
git clone https://github.com/nhyzcms/club-management-website.git /tmp/club-install
cd /tmp/club-install

sudo ./scripts/install-docker-host.sh --check      # 先体检，不改任何东西
sudo ./scripts/install-docker-host.sh --yes --deploy-key-file /root/deploy.pub
```

它会装 Docker Engine（走阿里云镜像源）、创建 `clubdeploy` 用户、安装 compose 与 deploy 脚本、起 `club-deploy.timer`，并把部署公钥写进 `authorized_keys`（`restrict` + 强制命令，只放行 `stage` / `tick` / `status`）。

前提：`/opt/club/.env` 已存在（从旧部署沿用或按 `.env.example` 填写），脚本会把属主设为 `root:clubdeploy`。nginx / PostgreSQL / Redis 留在宿主机，脚本不动它们。

**首次切流**（旧裸机服务切到容器）：

```bash
sudo ./scripts/install-docker-host.sh --yes --cutover sha-<要上线的 sha>
```

切流会先 `stop` + `disable` 旧的 `club.service`（旧 unit 与容器抢同一个 unix socket），再拉起容器。旧的裸机安装方式（`scripts/install.sh`）仍保留在仓库；每个版本发布时 Release 会附一份 `club-<sha>.tar.gz` + `.sha256`（供裸机 / 离线安装），生产现行路径仍是容器。

**CI 侧 Secrets**：`DEPLOY_HOST` / `DEPLOY_PORT` / `DEPLOY_USER` / `DEPLOY_SSH_KEY` / `DEPLOY_KNOWN_HOSTS`，完整步骤见仓库 `deploy/README.md`。

## 环境变量要点

配置分三层：**`.env`（进程环境变量）** 管密钥与基础设施，改完需重启；**Django settings** 管代码内默认；**站点策略**（Django Admin 四张领域表：认证 / 频控 / 上传 / 内容，存数据库）管运营旋钮，改完即时生效。`.env` 不入库，生产需 `chmod 600`。

`.env` 常用项简述：

| 变量 | 用途 | 生产要点 |
|---|---|---|
| `SECRET_KEY` | Django 签名密钥 | 必填；生产下留空则进程拒绝启动 |
| `DJANGO_DEBUG` | 调试开关 | 必须为 `0` |
| `ALLOWED_HOSTS` | 允许的 Host，逗号分隔 | 必填；按 `.env.example` 填写 |
| `FRONTEND_URL` | 邮件链接的站点来源 | 建议填正式域名 |
| `EMAIL_HOST_USER` | 163 邮箱账号 | 按需；不配则邮件打印到终端（console 后端） |
| `EMAIL_HOST_PASSWORD` | 邮箱的 **SMTP 授权码**（不是登录密码） | 配了账号就必填 |
| `NOTIFICATIONS_DELIVERY_ASYNC` | 通知外发投递模式 | 默认异步（不阻塞请求、失败自动重试）；设 `0` 回退同步投递 |
| `LOGIN_CHALLENGE` | 陌生设备二次验证开关 | 默认开启；线上异常可设 `0` 应急关闭挑战（设备与登录记录照常写入） |
| `RISK_BAN` | 风控封禁总开关 | 默认 `1` 即拦；线上异常可设 `0` 应急停用（中间件整体跳过），改完需重建容器 |
| `ADMIN_ALLOWED_IPS` | `/admin/` 来源 IP 白名单，逗号分隔 | 空 = 不限制；配置后非名单来源一律 404 |
| `IP2REGION_DB` | 离线 IP 库路径 | 可选；默认安装目录下 `data/ip2region_v4.xdb`，缺失时登录记录只记 IP、不显示城市 |
| `CLUB_DATA_DIR` | 统一数据根：媒体等持久数据的存放位置 | 可选；缺省 = 安装目录（行为不变），如安装目录下的 `data/` |
| `TURNSTILE_SITE_KEY` | Cloudflare Turnstile 站点公钥 | 按需；与 secret 两项都填才启用 |
| `TURNSTILE_SECRET_KEY` | Turnstile 服务端密钥（保密） | 按需 |
| `UPDATE_GITHUB_TOKEN` | 旧更新器凭据（更新器已删除） | 仅 `install.sh` 的独立安装（拉 Release）沿用；容器部署不读 |
| `UPDATE_GITHUB_REPO` | 同上，`install.sh` 拉取仓库 `owner/repo` | 同上 |
| `CLUB_DEPLOY_WINDOW_START` / `CLUB_DEPLOY_WINDOW_END` / `CLUB_DEPLOY_TZ` | 容器切换窗口 | 默认 `01:00` / `03:00` / `Asia/Shanghai` |
| `CLUB_DEPLOY_KEEP_IMAGES` / `CLUB_DEPLOY_KEEP_DUMPS` | 镜像 / 数据库快照保留份数 | 默认 `3` / `5` |

逐项默认值、派生逻辑与代码读取的额外变量见[配置参考](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/configuration.md)。

## 发布与升级（容器 CD + SemVer）

生产升级走**容器 CD**：合并进 `main` → CI → Image 构建并推 `ghcr.io` → Deploy 用 SSH 执行 `deploy.sh stage`（只登记，不切换）→ 服务器 `club-deploy.timer` 在窗口内 `apply`。

- **CI**：`source-guard`（`main` 只收 `release/*` / `hotfix/*` 来源）+ 四道测试闸 `backend` / `frontend` / `frontend-test` / `e2e`。`e2e` **只在 PR→`main` 与 push `main` 真跑**；其余（PR→`develop`、push `develop`、`ci:full` 标签）走 no-op（job 仍报 success，避免必需检查停在 skipped）——develop 的集成验证交给预演环境。版本提交另跑 `release` job，把发行包挂到对应 Release。
- **Image**：多阶段构建 + 冒烟（布局守卫 / `migrate` / `/site-policy/` 返回 JSON / `/changelog/` 内容一致 / `/changelog/history/` 形状与首条版本 / SPA 入口含 `id="root"`），推 `sha-<sha>` 与 `:latest`；push `develop` 也构建，供预演环境拉取；手动 dispatch 也推，供发布收尾补镜像。
- **Deploy**：只在 `main` 的 Image 成功后登记 `sha-<sha>` 到 `run/pending-release`；job 上限 30 分钟（拉 300–500 MB 镜像可能十几分钟）。`ensure_image` 对单次拉取限时 20 分钟、最多重试 3 次（15s → 30s 退避）——GHCR 层在国内链路会中途断流，一次失败不代表镜像坏了。
- **apply**（窗口内，默认 `[01:00, 03:00)` Asia/Shanghai）：`pg_dump` 直连 5432（不走 pgbouncer 6432）→ `migrate` → `collectstatic` → 重建容器 → 健康检查（最多 90 秒）；失败自动回滚到上一 tag。

**版本号**遵循 SemVer（唯一真源 `pyproject.toml`）：手动 dispatch `release.yml` 开 `release/vX.Y.Z` PR，评审合并即发布审批；`main` 上版本变化自动打 `vX.Y.Z` tag、建 GitHub Release、给镜像补版本 tag、滚动 Milestone；`ci.yml` 的 `release` job 再把 `club-<sha>.tar.gz` + `.sha256` 挂到该版本 Release（每个版本一份），`release.yml` 另附 `club-<version>-debug.tar.gz` 调试包（源码 + 便携 test 编排）。细则见仓库根 `RELEASING.md`。**发布不等于上线**——切换仍等夜间窗口。

**线上版本**：页脚常驻版本号（发布版 `vX.Y.Z`，开发版 `vX.Y.Z+距 tag 提交数`），发版后弹一次更新说明；也可直接 `curl https://<站点>/version/`——比对 `base_version` 与刚发布的版本即可判断是否已切换（发布之后 `main` 上还有 hotfix / 回流，线上常是 `channel=dev`，别拿它当「未切换」），发行说明在 `/changelog/`。合并发布 PR 后若一条 workflow 都没触发，用 `gh workflow run release.yml --ref main -f finish=1` 补收尾，再 `gh workflow run image.yml --ref main` 补镜像。

**手动操作**：

```bash
sudo -u clubdeploy /opt/club/scripts/deploy.sh status            # 当前版本 / 待发布 / 窗口 / 健康
sudo -u clubdeploy /opt/club/scripts/deploy.sh now sha-<sha>     # 立刻切换（忽略窗口）
sudo -u clubdeploy /opt/club/scripts/deploy.sh stage sha-<sha>   # 只拉镜像登记
sudo -u clubdeploy /opt/club/scripts/deploy.sh rollback          # 回上一版（不还原数据库）
```

改 `.env` 后必须重建容器（`deploy.sh now <当前 tag>`）；`docker restart` 不够——compose 的 `env_file` 只在创建时读取。

**预演环境（test）**：**自动跟 `develop`**——push `develop` 后 `test-env.yml` 把 `develop` 合并进长期部署分支 `test-env`、构建 `:test-<sha12>` 镜像并部署（默认关闭，仓库变量 `TEST_ENV_ENABLED=true` 才跑）。应用 + PostgreSQL 在独立 compose 项目 `club-test` 里；容器只绑回环 `18003`，由宿主 nginx 在 `52603` 上做 TLS 终结（复用生产 IP 证书）再反代过去，入口为 `https://…:52603/`；旧浏览器只读版另有明文 `52604`（服务 `/legacy/`、`/legacy-retro/`、`/legacy-new`，供 IE6 手工直连；页脚按协议切链接：HTTPS 页给 52603、明文页给 52604）。**Redis 复用宿主机同一实例的 DB 1**（生产 DB 0，经 `host.docker.internal` 访问，宿主机 Redis 需放开 Docker 网关 `172.17.0.1`，只绑回环时容器连不上）；数据在独立的测试数据目录。`DEBUG=1` + 整站 HTTP Basic（`TEST_BASIC_AUTH_USER` / `TEST_BASIC_AUTH_PASSWORD`，凭据只在服务器环境文件；`/healthz/` 豁免；首次通过后种 30 天签名 Cookie `club_test_gate`），页面顶部常驻 **TEST 横幅**，三个 Cookie 名带 `test_` 前缀以隔离同主机名下的生产。服务器命令：`sudo -u clubdeploy /opt/club-test/scripts/deploy.sh {status|logs|deploy test-<sha12>|down}`；部署失败自动回滚到 `.last-good`。首次搭建与冲突处理见 `test-env` 分支的 `deploy/test/README.md`。

## 备份与恢复要点

需要自行备份的数据面：

| 内容 | 说明 |
|---|---|
| `db.sqlite3`（或 PostgreSQL） | 全部业务数据（PostgreSQL 用 `pg_dump` 备份） |
| `media/` | 用户上传的公开媒体（头像、封面、活动图片、附件等） |
| `private_media/` | 身份证明等私有媒体，**不在** `media/` 内，需单独备份 |
| `backups/` | `deploy.sh` 在每次 apply 前生成的数据库快照（`backups/db/club-<时间戳>.sql.gz`，PostgreSQL）与手工备份 |

> 媒体等持久数据放在**数据根**中：缺省即安装目录本身；启用统一数据根（`CLUB_DATA_DIR`，如安装目录下的 `data/`）后，`media` 与 `private_media` 都位于 `<数据根>/` 之下——机制与换根操作见仓库文档[统一数据根](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/operations/data-root.md)。

容器只挂载 `data/`、`staticfiles/`、`run/` 与 `.env`；重建镜像不碰这些目录，但**也不会替你备份**——`media` / `private_media` / `app-update` 需要自行归档。

手动备份（生产为 PostgreSQL；SQLite 仅裸机部署仍可能用到）：

```bash
cd /opt/club
PGPASSWORD='<DB_PASSWORD>' pg_dump -h 127.0.0.1 -U club --clean --if-exists --no-owner --no-acl \
  -f "backups/db-manual-$(date +%Y%m%d-%H%M%S).pg.sql" club
tar -czf backups/data-$(date +%Y%m%d).tar.gz data/media data/private_media   # 未启用数据根时去掉 data/ 前缀
```

建议保留最近 7–30 天版本并同步到对象存储或 NAS；`deploy.sh` 每次 apply 前自动 `pg_dump` 到 `backups/db/`，保留 5 份（`CLUB_DEPLOY_KEEP_DUMPS`）。

恢复要点：**数据库** —— 先 `sudo docker stop club-app`，清残留 `-journal` / `-wal` / `-shm`（SQLite）或用 `psql -f`（PostgreSQL）导入，再启动；**媒体** —— 解包归档到对应位置；**代码** —— 用 `deploy.sh rollback` 或 `deploy.sh now sha-<旧sha>`，不要手工改容器内文件。恢复后核对 `deploy.sh status`、`/healthz/` 与关键页面（首页、`/admin/`、登录后 WebSocket 握手）。

## 日常服务管理

```bash
sudo -u clubdeploy /opt/club/scripts/deploy.sh status   # 当前版本 / 窗口 / 容器健康
curl -fsS https://<站点>/healthz/                        # 进程探活：只回 {"status":"ok"}，不查库
sudo docker ps --filter name=club-app                    # 容器状态
sudo docker logs -f club-app                             # 跟应用日志
sudo docker exec -it club-app sh                         # 容器内排障（镜像里没有 ps）
```

> `systemctl status|restart|stop club` 已失效：`club.service` 于 2026-11-20 删除。

维护拦截（全站 503，写维护旗标文件而非数据库）：

```bash
sudo docker exec club-app python manage.py maintenance on --message "机房维护，预计 30 分钟"
sudo docker exec club-app python manage.py maintenance status
sudo docker exec club-app python manage.py maintenance off
```

身份有效期兜底（撤销过期管理员、停用超期未认证账号；登录 / 请求时的惰性检查只覆盖活跃账号，建议配 cron / systemd timer 定期执行）：

```bash
sudo docker exec club-app python manage.py enforce_validity            # 执行一次
sudo docker exec club-app python manage.py enforce_validity --dry-run  # 只统计，不改动
```

通知外发（邮件）为默认**异步**投递（失败自动退避重试、重启不丢）；补投 / 排障入口：

```bash
sudo docker exec club-app python manage.py flush_notifications              # 排空内存队列 + 补投到期的待投递行
sudo docker exec club-app python manage.py flush_notifications --limit 500  # 限量（默认 200）
```

账号有效期说明群发（一次性运营动作；给全体启用用户发个性化站内私信 + 通知，跳过已注销 / 停用账号，重跑自动去重）：

```bash
sudo docker exec club-app python manage.py send_validity_broadcast --dry-run     # 只统计与预览，不落库
sudo docker exec club-app python manage.py send_validity_broadcast --from admin  # 指定发送者（缺省取最早创建的超级管理员）
```

上传上限 / 安全头漂移自检（部署或改过 Nginx 后跑一次；以服务账号运行，需读取 `nginx -T` 的生效配置）：

```bash
sudo docker exec club-app python manage.py nginx_doctor
sudo docker exec club-app python manage.py nginx_doctor --nginx-conf /etc/nginx/conf.d/club.conf --json
```

它比对 `nginx -T` 里生效的 `client_max_body_size`（不得小于站点策略的同步 / tus 上传上限）与 `/media/` 的三条安全头（`nosniff` / `X-Frame-Options` / CSP `sandbox`）；漂移即非零退出，可直接挂进巡检。

账号彻底删除（物理删除，不可恢复；日常优先用后台「强制彻底删除」动作，命令行只用于服务器侧应急）：

```bash
sudo docker exec club-app python manage.py hard_delete_account <用户名或id>                              # 预检：只打印目标，不删除
sudo docker exec club-app python manage.py hard_delete_account <用户名或id> --mode keep --reason "冒用身份注册" --yes
sudo docker exec club-app python manage.py hard_delete_account <用户名或id> --mode purge --reason "垃圾账号" --yes
```

`keep`（默认）保留内容并匿名化到墓碑账号，`purge` 连内容一起删；`--yes` 必填。每次执行写结构化日志（`hard_delete`，不再落审计表），不会删除社员名册行，也不能删最后一个可用超级管理员。

风控封禁（后台「账户 → 风控封禁」之外的服务器侧应急通道；两个入口都会清缓存）：

```bash
sudo docker exec club-app python manage.py risk_report              # 最近 7 天：请求 / 404 占比 / 扫描命中 / 封了哪些网段
sudo docker exec club-app python manage.py risk_report --days 3
sudo docker exec club-app python manage.py lift_ban 203.0.113.7     # 解除单个 IP（自动补 /32；IPv6 补 /64）
sudo docker exec club-app python manage.py lift_ban all             # 解除全部
```

`RISK_BAN=0` 是应急总闸（改 `.env` 后需重建容器）；R2（404 洪水）可在「频控策略」单独关掉，R1/R3 继续生效。

问卷附件回收（问卷文件题为匿名上传，落台账；默认只预演，确认后加 `--apply`）：

```bash
sudo docker exec club-app python manage.py sweep_survey_uploads             # 预演：超过 7 天且未被任何作答引用的文件
sudo docker exec club-app python manage.py sweep_survey_uploads --apply     # 删除文件与台账行
sudo docker exec club-app python manage.py sweep_survey_uploads --days 14   # 放宽保留窗口（默认 7 天）
```

## 常见排障

- **访问 502 Bad Gateway**：常见原因是容器未启动 / 崩溃、socket 文件缺失或权限不对、SELinux 未打标签。依次看 `deploy.sh status`、`docker ps`、`docker logs club-app`、`run/` 目录与 Nginx 日志。注意 Nginx 的 502 错误页指向维护页，浏览器看到的未必是默认错误页——先以日志定因。
- **403 / 429 等语义**：`403 registration_closed` / `verification_closed` 表示站点策略关闭了对应开关；`429 login_throttled` 表示登录失败次数超限（响应带 `Retry-After`）；`409 login_protection` 表示同一账号 10 分钟内成功登录已达 5 次，新登录被短暂挡住；`401 session_superseded` 表示会话被顶替 / 手动下线（多端登录）。CSRF 失效检查 Cookie 与 `X-Forwarded-Proto`；Host 被拒检查 `ALLOWED_HOSTS`。
- **静态文件 / 图片 404**：重跑 `sudo docker exec club-app python manage.py collectstatic --noinput`；核对静态根、媒体根与 Nginx 的 `/static/`、`/media/` 别名一致；首页白屏先看 `docker logs club-app` 与镜像冒烟（前端产物打包在镜像里，宿主机没有 `frontend/dist`）。
- **`database is locked`**：SQLite 部署保持单 worker（不要直接调大；需要多 worker 先切 PostgreSQL + Redis）；不要绕过维护旗标手工迁移——更新流程先拦访问再迁移正是为了避免并发写；避免热点写操作同时发生。
- **WebSocket 连不上 / 约一分钟断一次**：检查 Nginx 是否带 `proxy_http_version 1.1` 与 `Upgrade` / `Connection` 头（80 与 443 两个 server 块都要）、空闲超时是否设为长值（如 7 天）；确认启动脚本是 `UvicornWorker`、单 worker、`config.asgi:application` 写法。页面功能不受影响：评论、私信、通知走 HTTP，只是不实时推送。
- **全站一直 503（维护页不撤）**：用 `maintenance status` 查看原因；`reason=update` 只可能是旧更新器时代遗留的旗标（更新器已删除，容器部署不写它）——看 `docker logs club-app` 与 `/var/log/club-deploy.log`，用 `deploy.sh now <tag>` / `rollback` 收尾，必要时 `maintenance off`。

更多故障场景（容器升级不生效等）与完整命令清单见[仓库部署文档](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/operations/deployment.md)。

## 相关

- [快速开始](Getting-Started) —— 本地开发环境搭建
- [架构总览](Architecture) —— 系统结构与请求链路
- [常见问题](FAQ) —— 使用侧问题速查
- 仓库文档：[部署与运维指南](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/operations/deployment.md) · [配置参考](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/configuration.md) · [容器部署手册](https://github.com/nhyzcms/club-management-website/blob/main/deploy/README.md) · [发布流程](https://github.com/nhyzcms/club-management-website/blob/main/RELEASING.md)
