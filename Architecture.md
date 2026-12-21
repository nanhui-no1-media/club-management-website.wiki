# 架构总览

本页从整体视角介绍社团管理系统「由哪些部分组成、一次访问会经历什么、各功能模块如何分工」。想动手把项目跑起来请看[快速开始](Getting-Started)与[开发指南](Development)；服务器侧的部署细节见[部署与运维](Operations)。

## 系统结构

- **单体 Django 应用**：同一进程对外提供 REST API（Django REST Framework）、Django Admin 管理后台、WebSocket 实时推送（Django Channels），并**直接托管 React 构建产物**——没有独立的前端服务。
- **生产形态**：Nginx（唯一对外入口）+ Docker 容器（容器内 Gunicorn ASGI / UvicornWorker，`network_mode: host`）；缺省单 worker + SQLite（开发与生产同款），可选 PostgreSQL + Redis 频道层并提高 worker 数（[ADR-0021](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0021-postgresql-redis-and-multiworker.md)）。nginx / PostgreSQL / pgbouncer / Redis 留在宿主机。
- **Redis 依赖是可选的**：不配 Redis 时实时推送使用进程内内存通道层（InMemory Channel Layer），实时连接只在本进程内有效、worker 保持 1（[ADR-0015](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0015-channels-without-redis.md)）；配置 Redis 频道层后可多 worker（SQLite 怕多写者，建议同时切换 PostgreSQL）。
- **两条 WebSocket**：
  - `/ws/messaging/` —— 须登录；推送评论 / 私信 / 通知（只做「去刷新」提示，数据仍走 HTTP）。
  - `/ws/exam-board/` —— 公开可连；教室看板的课表与题目误刊广播。

## 请求生命周期

一次访问的完整路径如下（HTTP 与 WebSocket 共用同一个 ASGI 进程）：

```
浏览器
  │  HTTP / WebSocket
  ▼
Nginx（对外唯一入口；/static/ 与 /media/ 静态文件由它直接对外）
  │  unix socket（Gunicorn 只监听本机套接字，不直接暴露端口）
  ▼
Gunicorn（ASGI / UvicornWorker × 1）
  ▼
Django（config.asgi:application）
  ├─ HTTP：中间件链 → URLconf → 视图（DRF ViewSet / 函数视图）→ JSON 响应
  ├─ WebSocket：AuthMiddlewareStack → consumer（messaging / exam_board）
  ├─ /legacy/：Django 模板直出只读 HTML（不经 SPA，不依赖前端构建产物）
  ├─ /legacy-retro/：同一批 legacy 视图的复古表格前端（IE1–4 从 /legacy/ 302 过来）
  └─ SPA：`/` 与 `/index(.html)` 直出入口页；站内一级前缀的干净链接 302 到 `/#/…`；其余路径 404
```

要点：

- **中间件链**（顺序即行为）：Basic 闸门（仅 test 环境，生产 no-op）→ `/admin/` IP 白名单 → 429 HTML 说明页 → Django 标准件（安全 / 会话 / CSRF / 认证等）→ 强制改密闸门 → 身份有效期惰性执行（响应后，按会话节流）→ 统一设备令牌（请求阶段挂 `device_token`、响应种 HttpOnly Cookie）→ 风控封禁 → 多端会话（最多 3 台设备；被顶设备收到下线提示）→ 登录保护与限流 → 未登录 XHR 401 JSON 改写 → TUS 请求头格式闸门 → TUS 大文件上传的请求头解析。
- **HTTP 是事实源**：页面数据一律通过 HTTP 读写；WebSocket 只负责「有新消息，去刷新」的提示，断线不影响任何功能。
- **前端 hash 路由**：站内地址形如 `/#/news`、`/#/reviews`；服务端只认 `/`、`/index`、`/index.html` 三个入口，`SPA_PATH_PREFIXES` 白名单把 `/news/123` 这类干净链接 302 到 `/#/news/123`，白名单之外返回 404（没有 catch-all）。

## 模块地图（16 个 Django 应用）

| 应用 | 负责什么 |
|---|---|
| `accounts` | 账号、登录与会话、身份认证、社员身份编号、安全验证、资料与头像 |
| `activities` | 活动（众议 / 征集 / 展示 / 调研）与问卷 |
| `events` | 活动壳 + 形态模块（明信片互寄、跑操点歌）；通用活动 CRUD 已下线 |
| `about` | 关于页与站点静态区块内容 |
| `announcements` | 全站弹窗公告（原件保真渲染、受众、已读台账） |
| `attachments` | 全站统一附件与上传（大文件走 TUS 断点续传） |
| `common` | 站点策略、跨模块公共模型（标签、内容锚点） |
| `exam_board` | 考试看板（批次 / 科目、题目误刊） |
| `messaging` | 评论、私信、通知、横幅公告、禁言 |
| `news` | 社团新闻 |
| `panorama` | 校园全景图库（DJI 导入、分层切片、多级浏览） |
| `recruitment` | 招生与加入（招生公告、自我介绍问卷） |
| `reviews` | 统一审核系统：发布审核 / 意见反馈 / 举报案 |
| `tasks` | 任务，状态机流转 |
| `tutorials` | 教程文章（视频 / 文档） |
| `legacy` | 旧浏览器只读版：服务端直出纯 HTML 的首页 / 新闻 / 活动 / 教程 / 关于页（只读、无 Cookie）；含 IE1–4 的复古前端 `/legacy-retro/` |

各模块接口的字段级说明见仓库 `docs/api/` 目录，本页只做全景概述。

## 前端摘要

- **技术栈**：React 19 + TypeScript + Webpack 5；打包产物 `frontend/dist/` 由 Django 直接渲染与收集。
- **形态**：HashRouter 单页应用（SPA），全部路由集中在 `App.tsx` 声明、页面级懒加载；页面文件一律 `*Page.tsx`。
- **页面约定**：绝大多数页面套全站外壳 `AppShell`（顶栏 + 用户菜单 + 页脚）；详情页用等价外壳 `PageChrome`（在后台 iframe 嵌入场景自动简化）；任务表单、考试看板、移动版等自持独立布局。
- **数据访问**：组件不直接 `fetch`，一律经 `api/` 模块；错误按类型化结果（会话被挤、限流、权限不足……）统一处理。
- **移动版**：一套独立的移动布局站点（`/#/m` 系列，含首页 / 新闻 / 活动 / 教程 / 加入 /「我的」/ 私信 `/#/m/messages`，以及登录成员的工作台：审核台 / 待办 / 通知 / 任务；新闻、活动、教程均含列表与详情页；明信片互寄从首页「重大活动」进入 `/#/postcard`）；手机浏览器打开站点根路径会自动跳转到手机版；每次刷新还会对比 UA 类别，在「手机 / 桌面」两个版本间自动落到对应页面。2026-12 起更多页面在手机 UA 下直接内联手机外壳（不跳页）：社员查询 / 意见反馈与详情 / 注册登录与找回密码 / 账号安全 / 用户主页 / 课表 / 安全验证 / 关于我们 / 校园全景 / 任务表单 / 问卷编辑·结果·统计 / 全景管理 / 点歌管理等。
- **旧浏览器精简版**：`/legacy/` 由 Django 模板直出纯 HTML（不属于 SPA），给不支持现代 JS/CSS 的旧浏览器只读浏览新闻、活动、教程与关于页；入口在主站「浏览器过旧」提示页下方。IE1–4 访问 `/legacy/` 会自动跳到表格布局的复古前端 `/legacy-retro/`（旧预览地址 `/legacy-new/` 301 过去）。见[功能一览](Features)。
- **富文本与问卷**：内容编辑用 Tiptap（服务端做安全清洗），问卷基于 SurveyJS（编辑、填写、统计一套体系）。
- **主题**：支持浅色 / 深色 / 跟随系统三态切换（顶栏切换、偏好按设备保存），切换即时生效；后台管理界面同步跟随。深色页面底色为纯黑（`#000`，OLED 省电），卡片与表单靠层级色区分。

前端的完整结构（目录、路由清单、组件分组、样式体系）见仓库[前端架构文档](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/architecture/frontend.md)。

## 权限与可见性

全站访问控制以 **Django 权限 + `has_perm` 为唯一判定轴**——不检查分组名，分组只是权限的打包容器；超级管理员是唯一的应用级逃生舱。门禁呈四级谱系：**公开 → 登录 → 已认证 → 具体权限**；「已认证」是身份态（实名认证 / 邮箱 / 认证码 / 后台委任等任一通道通过即算数），它本身不授予具体能力，只放开标注「已认证」的功能（如任务认领、活动参与）。读取默认走「身份 + 可见性过滤」，敏感读才使用专门权限；写入 = 权限与所有权的组合。前端只消费服务端算好的 `can_*` 能力布尔来显隐按钮——那是 UI 预判，不是安全边界，真正的校验永远在后端。特别的，**审核是一条正交轴**：它只门控「公开展示」，不改变对象自身的业务状态与生命周期。

深入阅读：

- 仓库文档：[访问控制](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/guides/access-control.md) · [身份认证](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/guides/certification.md) · [安全验证](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/guides/security-verification.md) · [审核系统](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/guides/moderation.md)
- Wiki 页面：[管理指南](Guide-Admins)（权限怎么分配与使用）· [成员指南](Guide-Members)（认证与可见范围）

## 横切机制速览

- **站点策略**：拆成四张领域表（认证 / 频控 / 上传 / 内容策略），注册 / 私信 / 评论 / 内容审核 / 限流 / 上传上限等开关集中管理，改动即时生效；前端读取公开投影并据此收敛入口显隐。
- **版本信息**：CI 把版本号与发行说明刻进镜像，经公开的 `/version/` 与 `/changelog/` 暴露；页脚显示版本、发版后弹一次更新说明。`/version/` 的 `environment` 由运行时注入（`production` / `test`，同一镜像），test 环境据此显示 TEST 横幅。
- **身份有效期**：认证不是一劳永逸——认证带有效期（默认 365 天，到期需重新认证）、管理员身份带有效期（默认 730 天，到期自动撤销）、注册后未认证有宽限（默认 60 天，超期自动停用）；由登录与请求时的惰性检查执行，另可用命令定时兜底，到期前两个月 / 一个月会自动提醒本人；注册成功 / 认证通过时还会弹窗说明到期时间与规则。
- **安全验证（Step-up）**：修改密码、换绑邮箱、管理安全问题、注销账号等敏感操作前需**本人确认**（动态口令 / 邮箱验证码 / 安全问题 / 恢复代码，按操作与账号可用性过滤；与「认证」正交）；通过后 10 分钟内同作用域免复验。
- **通知外发投递**：站内通知「落库 + 实时推送」走快路径；外发（邮件）默认**异步**——进程内队列 + 守护线程，失败自动退避重试、重启由扫描补投，不新增常驻进程（可设开关回退同步；见 [ADR-0024](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0024-async-notification-delivery.md)）。
- **多端登录与登录保护**：同一账号最多 3 台设备同时保持登录态，第 4 台登录自动顶掉最久未活动的那台；被顶设备收到 `session_superseded` 下线提示。同一账号 10 分钟内成功登录达到 5 次后，新登录会短暂进入保护期。
- **账号安全中心**：登录方式（密码 / 邮箱 / 安全问题 / 滚动密钥 / 恢复代码）、设备列表与登录记录集中在一页；设备信任只由「在这台设备完成过一次二次验证」写入，新设备登录要过 202 挑战，没有任何二次验证方式的账号本次豁免并提示绑定（见 [ADR-0029](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0029-account-security-center.md)）。后台可「封禁该设备」（立即下线、禁止再登录）。
- **风控封禁**：R1 扫描敏感路径 / R2 404 洪水 / R3 登录撞库 / R6 设备令牌 UA 家族不符（同令牌 UA 家族与签发时不一致 → 吊销该令牌；同 IP 60 分钟内 5 枚不同令牌触发 → 封 IP）四条规则自动封 IP 网段（IPv4 `/32`、IPv6 `/64`），默认即拦；登录用户与 `/auth/` `/admin/` 等入口永不被封，缓存故障放行。`RISK_BAN=0` 是应急总闸，R2 可在「频控策略」单独关；解封走后台动作或 `manage.py lift_ban`（都会清缓存）。规则清单在 `accounts/risk_rules.py`（`BAN_RULES`）。
- **附件与私有媒体**：全站文件统一走附件模型；身份证明等审计材料存放在非公开位置，只能经鉴权接口读取。2026-12 起普通附件也按宿主受众鉴权：`file_url` 指向 `/attachments/{id}/file/`，`/media/attachments/` 在 nginx 层是 `internal`（外部直链 404），响应 `no-store`，撤权即失效。
- **发布与升级**：容器 CD——CI 构建镜像 → `deploy.sh stage` 登记 → 夜间窗口内重建容器（apply 前 `pg_dump`、健康检查失败自动回滚）；版本号走 SemVer（`release.yml` + Milestone），版本 Release 附一份 `club-<sha>.tar.gz`。旧更新守护进程已于 2026-11-20 弃用、2026-11-21 删除（见[部署与运维](Operations)）。

## 延伸阅读

- 仓库架构文档：[架构总览（详版）](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/architecture/overview.md) · [前端架构](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/architecture/frontend.md)
- [API 总览与全局约定](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/api/README.md)（认证 / CSRF / 分页 / 错误格式）
- [ADR-0015：Channels 无 Redis](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0015-channels-without-redis.md)（单 worker 与内存通道层的由来）
- [ADR-0021：PostgreSQL / Redis / 多 worker](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0021-postgresql-redis-and-multiworker.md)（多 worker 的引入条件）
- [ADR-0022：校园全景图库](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0022-campus-panorama-library.md)（多级分层方案与静态渲染器）
- 同 Wiki：[开发指南](Development) · [部署与运维](Operations) · [常见问题](FAQ)
