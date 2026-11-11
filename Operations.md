# 部署与运维

本页面向负责服务器部署与日常运维的同学，概括生产环境如何运行、如何安装与更新、如何备份与排障。逐项细节以仓库内文档为准：[部署与运维指南](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/operations/deployment.md) · [配置参考](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/configuration.md)。

## 运行架构

生产环境是 **Nginx + Gunicorn（ASGI / `UvicornWorker`）+ systemd**；数据库缺省为 SQLite 单文件，可切换 PostgreSQL；前端（React）的构建产物由 Django 直接托管，没有独立的前端服务。

```text
浏览器
  ↓  HTTP/1.1（有证书后可 HTTP/2）
Nginx
  ├── /static/ → 静态文件（collectstatic 产物）
  ├── /media/  → 用户上传文件
  └── 其余路径（含 WebSocket 升级）
        ↓  一律 HTTP/1.1 + Upgrade（unix socket）
      Gunicorn UvicornWorker × 1 → Django ASGI
        └── scripts/updater.py（同一 systemd cgroup 内的兄弟进程）
```

关键点：

- Gunicorn 只监听安装目录下的 unix socket（`run/gunicorn.sock`），对外只有 Nginx 的 80 / 443；不需要开放其他端口。
- **缺省单 worker**：不配 Redis 时内存通道层（`InMemoryChannelLayer`）不能跨进程扇出——保持 1 个 worker（[ADR-0015](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0015-channels-without-redis.md)）；配置 `REDIS_URL` 后可提高 `GUNICORN_WORKERS`（[ADR-0021](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0021-postgresql-redis-and-multiworker.md)；SQLite 怕多写者，多 worker 建议同时切 PostgreSQL）。
- **PostgreSQL 连接池**：支持 pgbouncer 的 transaction pooling——`DB_PORT` 指向池端口即可；服务端游标与 psycopg3 自动 prepared statements 已在配置中关闭，无需额外设置。
- WebSocket 两条：`/ws/messaging/`（须登录，推私信 / 通知）与 `/ws/exam-board/`（匿名可连的教室看板广播）。
- **更新守护进程与 web 同 cgroup、同生命周期**：启动脚本以兄弟进程方式拉起 `scripts/updater.py`；停服务时 systemd 清理整个 cgroup，因此没有单独的更新 service unit。
- Nginx 两段协议：浏览器 → Nginx 用 HTTP/1.1（有 TLS 后可开 HTTP/2）；Nginx → Gunicorn **一律 HTTP/1.1**，必须透传 `Upgrade` / `Connection` 头；整站一个 `location /` 反代到 unix socket 即可，不要按路径拆成两套上游协议。

## 一键安装

`scripts/install.sh` 支持两条路径（自动识别 `apt` / `dnf` / `yum`）：

**独立安装**（机器上还没有源码；发布包内已含前端产物，不需要 Node）：

```bash
curl -fsSL https://github.com/nhyzcms/club-management-website/releases/latest/download/install.sh | sudo bash -s -- -y
```

管道安装必须带 `-y`（否则交互读取会吞掉脚本自身的输入）。也可以先下载脚本再运行；指定历史版本用 `--from-release club-<sha>`。

**就地部署**（已有源码树，在目录内执行）：

```bash
sudo ./scripts/install.sh
```

就地部署缺前端产物时会安装 Node.js 22 并构建前端，其余流程与独立安装一致。

常用参数：

| 参数 / 变量 | 作用 |
|---|---|
| `--skip-deps` | 跳过系统包安装（自行准备依赖时用） |
| `-y` / `--yes` | 非交互模式；管道安装必带 |
| `--from-release [tag]` | 强制从 GitHub Release 拉包，可指定 tag / sha |
| `APP_DIR` | 安装目录（默认 `/opt/club`） |
| `APP_USER` | 服务用户（独立安装默认 `club`） |
| `SERVICE_NAME` | systemd / Nginx 服务名（默认 `club`） |
| `SERVER_NAME` | Nginx `server_name`（默认 `_`，即按 IP / 任意域名） |
| `FRONTEND_URL` | 拼邮件链接用的站点地址 |
| `SUPERUSER_USERNAME` / `SUPERUSER_EMAIL` / `SUPERUSER_PASSWORD` | 首个超级用户；密码留空则随机生成并只打印一次 |

脚本大致流程：装系统依赖 → `uv sync --frozen` → 生成 / 补全 `.env`（写入密钥、域名与生产开关）→ 迁移数据库与收集静态文件 → 创建超级用户 → 写 systemd unit 与 Nginx 站点、开服务。安装完成后建议补邮件 / Turnstile / 更新 token 等可选凭据并重启，再登录 Django Admin 把成员加入对应权限组。

## 环境变量要点

配置分三层：**`.env`（进程环境变量）** 管密钥与基础设施，改完需重启；**Django settings** 管代码内默认；**站点策略**（Django Admin 五张领域表：认证 / 频控 / 上传 / 更新 / 内容，存数据库）管运营旋钮，改完即时生效。`.env` 不入库，生产需 `chmod 600`。

`.env` 常用项简述：

| 变量 | 用途 | 生产要点 |
|---|---|---|
| `SECRET_KEY` | Django 签名密钥 | 必填；生产下留空则进程拒绝启动 |
| `DJANGO_DEBUG` | 调试开关 | 必须为 `0` |
| `ALLOWED_HOSTS` | 允许的 Host，逗号分隔 | 必填；安装脚本会写入 |
| `FRONTEND_URL` | 邮件链接的站点来源 | 建议填正式域名 |
| `EMAIL_HOST_USER` | 163 邮箱账号 | 按需；不配则邮件打印到终端（console 后端） |
| `EMAIL_HOST_PASSWORD` | 邮箱的 **SMTP 授权码**（不是登录密码） | 配了账号就必填 |
| `NOTIFICATIONS_DELIVERY_ASYNC` | 通知外发投递模式 | 默认异步（不阻塞请求、失败自动重试）；设 `0` 回退同步投递 |
| `LOGIN_CHALLENGE` | 陌生设备二次验证开关 | 默认开启；线上异常可设 `0` 应急关闭挑战（设备与登录记录照常写入） |
| `IP2REGION_DB` | 离线 IP 库路径 | 可选；默认安装目录下 `data/ip2region_v4.xdb`，缺失时登录记录只记 IP、不显示城市 |
| `CLUB_DATA_DIR` | 统一数据根：媒体等持久数据的存放位置 | 可选；缺省 = 安装目录（行为不变），如安装目录下的 `data/` |
| `TURNSTILE_SITE_KEY` | Cloudflare Turnstile 站点公钥 | 按需；与 secret 两项都填才启用 |
| `TURNSTILE_SECRET_KEY` | Turnstile 服务端密钥（保密） | 按需 |
| `UPDATE_GITHUB_TOKEN` | 读 Release 用的 GitHub PAT | 自动更新必填 |
| `UPDATE_GITHUB_REPO` | 更新来源仓库 `owner/repo` | 默认即本项目仓库 |

逐项默认值、派生逻辑与代码读取的额外变量见[配置参考](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/configuration.md)。

## 自动更新机制

生产升级走 **GitHub Release + 更新守护进程**，不建议在生产机 `git pull` 后手工构建（独立安装的机器往往没有 git 历史，发布包也不含版本库）。发布包形如 `club-<sha>.tar.gz`（附 `.sha256` 校验），由 CI 在 `main` 上自动打包发布。

守护进程行为要点：

- 按站点策略的轮询间隔（默认 900 秒）检查最新 Release，下载到安装目录 `backups/releases/`；支持断点续传、校验失败重下与指数退避重试；未完成的临时文件绝不参与应用。首次启动还会预取当前版本包，作为回滚保险。
- 只在**应用窗口**内应用：默认 `Asia/Shanghai` 01:00–03:00，且距窗口结束还有至少 30 分钟——总开关与这些参数都在 Django Admin「更新策略」里。
- 应用流程：写维护旗标拦住访问 → 备份 SQLite 到 `backups/db-<时间戳>.sqlite3` → 解包到暂存目录 → 替换代码树（`.env`、数据库、`media`、`private_media`、`data`、`backups`、虚拟环境、`.git` 一律排除）→ 同步依赖 → 迁移数据库 → 收集静态文件 → 重载并健康检查。
- **成功**后记录当前版本、清理旧包并撤下维护页；**失败或窗口关闭**则自动回滚（恢复上一版本的代码树 + 应用前的数据库快照），若回滚后仍不健康则保留维护页。维护页会按步骤显示进度。

**手动立即升级**（忽略窗口，立刻应用到最新 Release 或指定包）：

```bash
cd <安装目录>
set -a; . ./.env; set +a
.venv/bin/python scripts/updater.py --apply-now
```

`--apply-now` 可跟完整 hash、7 位以上前缀、`club-<sha>` 标签或磁盘上已有的包路径；省略则应用 GitHub 最新版。建议以服务用户身份执行。终端里 Ctrl+C 不会立刻中断——当前步骤结束后会询问继续 / 取消 / 回滚；无终端时按默认值执行。

**回滚**到任意以往版本（只换代码树，**不还原**数据库，避免丢上线后的数据）：

```bash
.venv/bin/python scripts/updater.py --rollback            # 本地最新非当前包
.venv/bin/python scripts/updater.py --rollback <sha 前缀>  # 7 位以上
```

升级 / 回滚后检查：`systemctl status club`、`journalctl -u club -n 50 --no-pager`、`run/applied-release`（当前生效版本）。不要在生产树里手工 `git checkout` 或解包。

## 备份与恢复要点

需要自行备份的数据面：

| 内容 | 说明 |
|---|---|
| `db.sqlite3`（或 PostgreSQL） | 全部业务数据（PostgreSQL 用 `pg_dump` 备份） |
| `media/` | 用户上传的公开媒体（头像、封面、活动图片、附件等） |
| `private_media/` | 身份证明等私有媒体，**不在** `media/` 内，需单独备份 |
| `backups/` | 发行包缓存（回滚依据）与更新器自动生成的数据库快照 |

> 媒体等持久数据放在**数据根**中：缺省即安装目录本身；启用统一数据根（`CLUB_DATA_DIR`，如安装目录下的 `data/`）后，`media` 与 `private_media` 都位于 `<数据根>/` 之下——机制与换根操作见仓库文档[统一数据根](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/operations/data-root.md)。

更新器**不碰** `data` / `media` / `private_media` / `backups`（在同步排除清单内），因此必须自行安排备份与异地保存。

手动备份（SQLite 用 `.backup`，不要直接 `cp` 运行中的库）：

```bash
cd <安装目录>
sqlite3 db.sqlite3 ".backup 'backups/db-manual-<时间戳>.sqlite3'"
tar -czf backups/data-<日期>.tar.gz data/media data/private_media   # 未启用数据根时改为：media private_media
```

建议保留最近 7–30 天版本并同步到对象存储或 NAS；更新器生成的快照按站点策略裁剪（默认保留 5 份）。

恢复要点：**数据库** —— 先停服务，清理残留的 `-journal` / `-wal` / `-shm` 文件，复制快照并校准文件属主，再启动；**媒体** —— 解包归档到对应位置；**代码** —— 优先用 `--rollback`（会自动同步依赖、收集静态文件并重载），而不是手工解包。恢复后核对服务状态与关键页面（首页、`/admin/`、登录后 WebSocket 握手）。

## 日常服务管理

```bash
sudo systemctl status club            # 状态
sudo systemctl restart club           # 重启（读取 .env 变更）
sudo systemctl reload club            # 平滑重载 worker
sudo journalctl -u club -f            # 跟日志（web 与更新器同一条流）
```

维护拦截（全站 503，写维护旗标文件而非数据库）：

```bash
uv run python manage.py maintenance on --message "机房维护，预计 30 分钟"
uv run python manage.py maintenance status
uv run python manage.py maintenance off
```

身份有效期兜底（撤销过期管理员、停用超期未认证账号；登录 / 请求时的惰性检查只覆盖活跃账号，建议配 cron / systemd timer 定期执行）：

```bash
uv run python manage.py enforce_validity            # 执行一次
uv run python manage.py enforce_validity --dry-run  # 只统计，不改动
```

通知外发（邮件）为默认**异步**投递（失败自动退避重试、重启不丢）；补投 / 排障入口：

```bash
uv run python manage.py flush_notifications              # 排空内存队列 + 补投到期的待投递行
uv run python manage.py flush_notifications --limit 500  # 限量（默认 200）
```

账号有效期说明群发（一次性运营动作；给全体启用用户发个性化站内私信 + 通知，跳过已注销 / 停用账号，重跑自动去重）：

```bash
uv run python manage.py send_validity_broadcast --dry-run     # 只统计与预览，不落库
uv run python manage.py send_validity_broadcast --from admin  # 指定发送者（缺省取最早创建的超级管理员）
```

上传上限 / 安全头漂移自检（部署或改过 Nginx 后跑一次；以服务账号运行，需读取 `nginx -T` 的生效配置）：

```bash
uv run python manage.py nginx_doctor
uv run python manage.py nginx_doctor --nginx-conf /etc/nginx/conf.d/club.conf --json
```

它比对 `nginx -T` 里生效的 `client_max_body_size`（不得小于站点策略的同步 / tus 上传上限）与 `/media/` 的三条安全头（`nosniff` / `X-Frame-Options` / CSP `sandbox`）；漂移即非零退出，可直接挂进巡检。

账号彻底删除（物理删除，不可恢复；日常优先用后台「强制彻底删除」动作，命令行只用于服务器侧应急）：

```bash
uv run python manage.py hard_delete_account <用户名或id>                              # 预检：只打印目标，不删除
uv run python manage.py hard_delete_account <用户名或id> --mode keep --reason "冒用身份注册" --yes
uv run python manage.py hard_delete_account <用户名或id> --mode purge --reason "垃圾账号" --yes
```

`keep`（默认）保留内容并匿名化到墓碑账号，`purge` 连内容一起删；`--yes` 必填。每次执行写 `AccountDeletionLog`，不会删除社员名册行，也不能删最后一个可用超级管理员。

问卷附件回收（问卷文件题为匿名上传，落台账；默认只预演，确认后加 `--apply`）：

```bash
uv run python manage.py sweep_survey_uploads             # 预演：超过 7 天且未被任何作答引用的文件
uv run python manage.py sweep_survey_uploads --apply     # 删除文件与台账行
uv run python manage.py sweep_survey_uploads --days 14   # 放宽保留窗口（默认 7 天）
```

## 常见排障

- **访问 502 Bad Gateway**：常见原因是 Gunicorn 未启动 / 崩溃、socket 文件缺失或权限不对、SELinux 未打标签。依次看 `systemctl status club`、`journalctl -u club`、`run/` 目录与 Nginx 日志。注意 Nginx 的 502 错误页指向维护页，浏览器看到的未必是默认错误页——先以日志定因。
- **403 / 429 等语义**：`403 registration_closed` / `verification_closed` 表示站点策略关闭了对应开关；`429 login_throttled` 表示登录失败次数超限（响应带 `Retry-After`）；`409 login_protection` 表示同一账号 10 分钟内成功登录已达 5 次，新登录被短暂挡住；`401 session_superseded` 表示会话被顶替 / 手动下线（多端登录）。CSRF 失效检查 Cookie 与 `X-Forwarded-Proto`；Host 被拒检查 `ALLOWED_HOSTS`。
- **静态文件 / 图片 404**：重跑 `collectstatic --noinput`；核对静态根、媒体根与 Nginx 的 `/static/`、`/media/` 别名一致；首页渲染失败时确认前端产物存在（`frontend/dist/index.html`）。
- **`database is locked`**：SQLite 部署保持单 worker（不要直接调大；需要多 worker 先切 PostgreSQL + Redis）；不要绕过维护旗标手工迁移——更新流程先拦访问再迁移正是为了避免并发写；避免热点写操作同时发生。
- **WebSocket 连不上 / 约一分钟断一次**：检查 Nginx 是否带 `proxy_http_version 1.1` 与 `Upgrade` / `Connection` 头（80 与 443 两个 server 块都要）、空闲超时是否设为长值（如 7 天）；确认启动脚本是 `UvicornWorker`、单 worker、`config.asgi:application` 写法。页面功能不受影响：评论、私信、通知走 HTTP，只是不实时推送。
- **全站一直 503（维护页不撤）**：用 `manage.py maintenance status` 查看原因；`reason=update` 表示有更新卡住，查看日志后可用 `--apply-now` 或 `--rollback` 收尾。

更多故障场景（自动更新不生效等）与完整命令清单见[仓库部署文档](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/operations/deployment.md)。

## 相关

- [快速开始](Getting-Started) —— 本地开发环境搭建
- [架构总览](Architecture) —— 系统结构与请求链路
- [常见问题](FAQ) —— 使用侧问题速查
- 仓库文档：[部署与运维指南](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/operations/deployment.md) · [配置参考](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/configuration.md) · [安装脚本](https://github.com/nhyzcms/club-management-website/blob/main/scripts/install.sh)
