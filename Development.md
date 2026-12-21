# 开发指南

面向想参与本项目的贡献者：本地把项目跑起来见[快速开始](Getting-Started)，系统结构见[架构总览](Architecture)。本页汇总协作约定——分支与提交、PR 与 CI、测试要求、前端构建、权限词汇与文档同步。

## 分支与 Commit 约定

- 分支命名：`feat/<简短描述>`、`fix/<简短描述>`、`chore/<简短描述>`、`docs/<简短描述>`、`ci/<简短描述>`；全小写、短横线、不用中文。
- **分支模型**：`feat/*` / `fix/*` 从 `develop` 拉出，先合 `develop`（只要求 CI 绿，不要求 review）；评审发生在发布 PR（`release/*` → `main`），一次审完全部。急修从 `main` 拉 `hotfix/*` 直接对 `main` 开 PR——仍要完整 CI + review，且目标为 `main` 的 PR **必跑全套 e2e**；合完回流 `develop`（自动开 PR）。
- 长期分支只有 `main`（生产）、`develop`（集成）、`documentation`（文档）、`assets/pr-previews`（预览图床）、`test-env`（预演环境部署分支，只放 `deploy/test/`）；合并后短命分支自动删除。
- **测试代码不单独开分支**：测试文件跟功能代码一起进 `main`——只活在分支上的测试会让 `main` 的 CI 跑空集并报绿。**`test-env` 是部署分支**，不承载业务代码或测试代码：push `develop` 后 `test-env.yml` 自动合并、构建并部署预演环境。
- Commit 信息：conventional 前缀 + 可选作用域 + **中文说明**，常用前缀 `feat` / `fix` / `chore` / `docs` / `refactor` / `test` / `ci`。示例：
  - `feat(about): 新增「支持我们」区块`
  - `fix(ci): PR→main 必跑 e2e`
- 一个 PR 聚焦一个主题，改动尽量小而可回退；分支生命周期目标 ≤ 1 周。
- 提交前留意：`uv` 命令可能重写 `uv.lock` 产生噪音（如镜像 URL 差异）；跑测试用 `.venv/bin/python manage.py test` 可避免；无意修改锁文件时先还原。

## PR 流程与 CI

- 需求与缺陷以 GitHub Issue 管理，使用 `gh` CLI 操作；议题使用五个标准标签：`needs-triage` / `needs-info` / `ready-for-agent` / `ready-for-human` / `wontfix`。
- 流程：切分支开发 → 推送并开 PR（`feat/*` / `fix/*` 默认 base=`develop`）→ 评审通过、CI 全绿后合入；发布时从 `develop` 切 `release/vX.Y.Z` 对 `main` 开 PR，评审合并即发布审批。
- **不要直接推送 `main`**：改动一律走分支 + PR；PR 被合并后若还要继续改，另开分支 / PR。
- 改文档对 `documentation` 分支开 PR（`main` 上出现 `docs/` 会被 `docs-guard` 拦下）。
- CI 检查（`.github/workflows/ci.yml`）：

| Job | 触发 | 做什么 |
|---|---|---|
| `source-guard` | 目标为 `main` 的 PR | 只放行 `release/*` / `hotfix/*` 来源；其余分支直接 fail |
| `backend` | push `main` / `develop`、任意 PR | `uv sync --frozen` → `uv run python manage.py test` |
| `frontend` | 同上 | Node 22 → `npm ci && npm run build` → 断言 SurveyJS 产物存在 |
| `frontend-test` | 同上 | Node 22 → `npm ci` → `npm test`（Vitest 单元 / 组件测试） |
| `e2e` | 见下 | 复用 `frontend` 构建产物 → 安装 chromium / firefox / webkit → 按 `--project` 逐个 `npx playwright test --project=<name>`（每个内核独立库与服务、互不污染；三内核约 12–15 分钟） |
| `release` | push `main` | 打包 `club-<sha>.tar.gz` + `.sha256`；仅当该提交带 `v*` tag 时挂到对应 Release（每个版本一份） |

`e2e` 的闸门在 **step 层**（job 总会启动并报 success，避免必需检查停在 skipped）：**只有 PR→`main` 与 push `main` 真跑**；其余（PR→`develop`、push `develop`、`ci:full` 标签）一律 no-op（约 8 秒仍报 success）——develop 的集成验证交给预演环境，不再每次推 develop 都烧一遍浏览器全量。

CI 没有独立的 `migrate` 步骤：迁移的完整性由测试套件在测试库上自动应用验证。

镜像与部署是另两条工作流：`image.yml` 在 push `main` / `develop` 或手动 dispatch 时构建镜像并推 `ghcr.io`（develop 的镜像供预演环境；dispatch 也推，供发布收尾补镜像）；`deploy.yml` 只在 `main` 的 Image 成功后执行 `deploy.sh stage` 登记，真正的切换在夜间窗口内；`test-env.yml` 在 push `develop` 时自动更新 `test-env` 分支、构建 `:test-<sha12>` 并部署预演环境（默认关闭，仓库变量 `TEST_ENV_ENABLED=true` 才跑）。版本与发行说明走 `release.yml`（线上可查 `/version/`、`/changelog/`、`/changelog/history/`；合并后没触发 workflow 时用 `-f finish=1` 补收尾，见[发布流程](https://github.com/nhyzcms/club-management-website/blob/main/RELEASING.md)），版本 Release 另附 `club-<version>-debug.tar.gz` 调试包（源码 + 便携 test 编排）。

本地复现 CI 的等价命令：

```bash
uv sync --frozen && uv run python manage.py test             # backend job
cd frontend && npm ci && npm run build                       # frontend job
cd frontend && npm test                                      # frontend-test job
cd frontend && npx playwright test --project=chromium        # e2e job 本地快跑（自动起独立库与服务；首次需装三内核浏览器）
```

合并即进入镜像构建；**合并 ≠ 上线**——生产切换在夜间窗口内由 `club-deploy.timer` 完成（机制见[部署与运维](Operations)）。

## 测试要求

- 提交前跑**全量测试**并保证全绿：`uv run python manage.py test`；开发中可按 app / 模块单跑（如 `uv run python manage.py test accounts`）。`manage.py check` 可做项目配置自检。
- **改动模型必须随代码提交迁移文件**：用 `makemigrations` 生成并入库提交。测试库靠迁移搭建——迁移缺失或损坏会让 `backend` job 直接失败。
- 测试环境有两项提速设置（密码哈希切 MD5、邮件走内存后端），仅在测试运行时生效，不影响生产。
- 前端测试：`cd frontend && npm test`（Vitest 单元 / 组件测试）；浏览器 E2E `cd frontend && npx playwright test`（Playwright，chromium · firefox · webkit 三内核；本地快跑加 `--project=chromium`；自动起独立库与服务，首次需 `npx playwright install chromium firefox webkit --with-deps`；CI 三内核各自独立起库逐个跑）。涉及 UI 的 PR 仍建议在描述中附验证路径或预览图。
- **不要在生产服务器上跑测试或构建**：生产机资源很小（2 核 / 2 GB 内存），测试与构建请交 CI（或自己的机器）。

## 前端构建注意

- Node.js 以 **22** 为准（CI 固定值）；依赖用 `npm ci` 按 lockfile 安装。
- 生产构建 `npm run build`：webpack 打包 → `gzip-live2d`（为 `.moc3` 生成 `.gz` 预压缩文件）→ 拷贝 SurveyJS 静态文件 → 运行两个产物断言脚本（缺文件即构建失败）。升级 `survey-*` / Chart.js 后必须重跑 `npm run copy-surveyjs`。
- **样式归属**：跨页复用的类名放全局 `cobalt.css`（页面全是 `React.lazy` 分包，域 CSS 只在对应 chunk 加载后生效）；全局 reset 清零了 margin，纵向容器要显式 `flex-direction: column; gap: var(--s-*)`，相邻圆角块至少留 `--s-2`。
- 构建报内存不足（`ERR_WORKER_OUT_OF_MEMORY`）时加大 Node 堆重试：`NODE_OPTIONS="--max-old-space-size=4096" npm run build`——这是机器内存压力，不是代码问题。
- 开发服务器默认 3000 端口，将后端前缀代理到 `http://localhost:8000`；前端没有 `process.env` 注入，环境差异靠相对路径 + 代理抹平。
- **新增后端 API 前缀的登记点**：在 `config/urls.py` 挂载（SPA 入口之前），并在 `frontend/webpack.config.js` 的 `devServer.proxy` 登记——漏后者，开发态请求会被 dev server 吞掉（生产已无 catch-all，不会被 SPA 截走）。站内一级页面另需加入 `SPA_PATH_PREFIXES` 白名单。
- `frontend/dist/` 不入库、由 Django 托管；全新 clone 缺产物属正常现象，先 `npm run build` 再验收页面。

## 权限词汇约定

访问控制一律「定义权限、用 `has_perm` 判定」，绝不检查组名；应用侧的流程动作使用**命名工作流权限**（`manage_*`、`reviews.moderate` 等 `Meta.permissions`，前端只消费服务端派生的 `can_*` 布尔）；Django 默认 CRUD 权限（`view` / `add` / `change` / `delete`）保留给后台类操作与敏感读，不重造 `create_news` 这类重复权限。完整原则见仓库[访问控制指南](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/guides/access-control.md)，决策背景见 [ADR-0005](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/adr/0005-access-control-principle.md)。

## 文档同步原则

文档与代码同步演进、以代码为准（发现出入请提 Issue）：

- **接口变更**：同步更新 `docs/api/` 下对应分册（每个 app 一份），并同步前端调用与类型（`frontend/src/api/`、`frontend/src/types/`）。
- **配置 / 架构变化**：环境变量改动同步 `docs/configuration.md` 与 `.env.example`；重要决策新增 ADR（`docs/adr/`）。
- 本 Wiki 是面向不同读者的概览，仓库内文档是权威来源。

## 代码风格

代码风格与协作约定参见仓库根 [CLAUDE.md](https://github.com/nhyzcms/club-management-website/blob/main/CLAUDE.md)（命令速查 + 访问控制原则）；前端开发惯例另见[前端架构文档](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/architecture/frontend.md)。

## 提交前自查

- [ ] `uv run python manage.py test` 全量通过
- [ ] 模型改动带有迁移文件
- [ ] 接口 / 配置 / 行为变更已同步文档
- [ ] 前端改动 `npm run build` 通过
- [ ] 前端改动 `npm test` 全绿（浏览器流程改动建议再跑 `npx playwright test`）
- [ ] 未把 `uv.lock` 等无关噪音混进改动

## 相关

- [快速开始](Getting-Started) —— 环境搭建与常用命令
- [架构总览](Architecture) —— 后端分层、前端结构与路由
- [部署与运维](Operations) —— 容器部署、发布与升级、备份与排障
- [常见问题](FAQ)
