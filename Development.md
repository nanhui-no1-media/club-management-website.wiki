# 开发指南

面向想参与本项目的贡献者：本地把项目跑起来见[快速开始](Getting-Started)，系统结构见[架构总览](Architecture)。本页汇总协作约定——分支与提交、PR 与 CI、测试要求、前端构建、权限词汇与文档同步。

## 分支与 Commit 约定

- 分支命名：`feat/<简短描述>`、`fix/<简短描述>`、`refactor/<简短描述>`；发版整合用 `release/<日期>`（如 `release/2026-09-25`）。
- Commit 信息：conventional 前缀 + 可选作用域 + **中文说明**，常用前缀 `feat` / `fix` / `refactor` / `chore` / `docs` / `style` / `perf` / `revert`。示例：
  - `feat(about): 新增「支持我们」区块`
  - `fix(ci): 打包自检改用归档成员提取，规避 CI 管道 SIGPIPE`
- 一个 PR 聚焦一个主题，改动尽量小而可回退；分支从 `main` 最新处切出。
- 提交前留意：`uv` 命令可能重写 `uv.lock` 产生噪音（如镜像 URL 差异）；无意修改锁文件时先还原，别把噪音混进改动。

## PR 流程与 CI

- 需求与缺陷以 GitHub Issue 管理，使用 `gh` CLI 操作；议题使用五个标准标签：`needs-triage` / `needs-info` / `ready-for-agent` / `ready-for-human` / `wontfix`。
- 流程：切分支开发 → 推送并开 PR（任意 PR 都会触发 CI）→ 评审通过、CI 全绿后合入 `main`。PR 描述里写清动机、改动范围与自测方式。
- **不要直接推送 `main`**：改动一律走分支 + PR；PR 被合并后若还要继续改，另开分支 / PR。
- CI 四个必跑 job 加一个发布 job（配置见 [ci.yml](https://github.com/nhyzcms/club-management-website/blob/main/.github/workflows/ci.yml)）：

| Job | 触发 | 做什么 |
|---|---|---|
| `backend` | 任意 PR / push 到 `main` | `uv sync --frozen` → `uv run python manage.py test` |
| `frontend` | 同上 | Node 22 → `npm ci && npm run build` → 断言 SurveyJS 产物存在 |
| `frontend-test` | 同上 | Node 22 → `npm ci` → `npm test`（Vitest 单元 / 组件测试） |
| `e2e` | 同上 | 复用 `frontend` 构建产物 → 安装 chromium → `npx playwright test`（自动起独立库与服务） |
| `release` | **仅** push 到 `main` 且前四个 job 通过 | 打包 `club-<sha>.tar.gz` + `.sha256`，连同 `install.sh` 创建 GitHub Release（附 changelog） |

CI 没有独立的 `migrate` 步骤：迁移的完整性由测试套件在测试库上自动应用验证。

本地复现 CI 的等价命令：

```bash
uv sync --frozen && uv run python manage.py test             # backend job
cd frontend && npm ci && npm run build                       # frontend job
cd frontend && npm test                                      # frontend-test job
cd frontend && npx playwright test                           # e2e job（自动起独立库与服务；首次需装浏览器）
```

`release` job 产出的包就是生产自动更新所消费的发行物（机制见[部署与运维](Operations)）。

## 测试要求

- 提交前跑**全量测试**并保证全绿：`uv run python manage.py test`；开发中可按 app / 模块单跑（如 `uv run python manage.py test accounts`）。`manage.py check` 可做项目配置自检。
- **改动模型必须随代码提交迁移文件**：用 `makemigrations` 生成并入库提交。测试库靠迁移搭建——迁移缺失或损坏会让 `backend` job 直接失败。
- 测试环境有两项提速设置（密码哈希切 MD5、邮件走内存后端），仅在测试运行时生效，不影响生产。
- 前端测试：`cd frontend && npm test`（Vitest 单元 / 组件测试）；浏览器 E2E `cd frontend && npx playwright test`（Playwright，chromium；自动起独立库与服务，首次需 `npx playwright install chromium --with-deps`）。涉及 UI 的 PR 仍建议在描述中附验证路径或预览图。
- **不要在生产服务器上跑测试或构建**：生产机资源很小（2 核 / 2 GB 内存），测试与构建请交 CI（或自己的机器）。

## 前端构建注意

- Node.js 以 **22** 为准（CI 固定值）；依赖用 `npm ci` 按 lockfile 安装。
- 生产构建 `npm run build`：webpack 打包 → 拷贝 SurveyJS 静态文件 → 运行两个产物断言脚本（缺文件即构建失败）。升级 `survey-*` / Chart.js 后必须重跑 `npm run copy-surveyjs`。
- 构建报内存不足（`ERR_WORKER_OUT_OF_MEMORY`）时加大 Node 堆重试：`NODE_OPTIONS="--max-old-space-size=4096" npm run build`——这是机器内存压力，不是代码问题。
- 开发服务器默认 3000 端口，将后端前缀代理到 `http://localhost:8000`；前端没有 `process.env` 注入，环境差异靠相对路径 + 代理抹平。
- **新增后端 API 前缀要两处同步登记**：`config/urls.py` 的 catch-all 排除清单与 `frontend/webpack.config.js` 的 `devServer.proxy`——漏一处，开发态请求会被 SPA 或 dev server 吞掉。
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
- [部署与运维](Operations) —— 发布包与自动更新的消费方式
- [常见问题](FAQ)
