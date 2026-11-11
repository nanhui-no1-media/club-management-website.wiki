# 快速开始

本页面向**第一次上手本项目的开发者**：把项目在本地跑起来、跑通测试、知道接下来该读什么。

想先了解系统有什么功能，看[功能一览](Features)；想直接参与开发，看[开发指南](Development)。

## 环境要求

| 依赖 | 版本 | 说明 |
| --- | --- | --- |
| Python | 3.14 | 仓库已固定版本；`uv sync` 会自动准备解释器 |
| uv | 0.11 及以上 | 后端唯一的依赖管理工具 |
| Node.js | 22 | CI 固定使用 22；本地版本略新 / 略旧通常也可用 |
| npm | 随 Node 附带 | 前端依赖管理，按 lockfile 安装 |

不需要预先准备 `.env`：本地配置自带默认值（调试模式开启、邮件输出到控制台），克隆后即可直接运行。

## 本地起步

### 后端

```bash
# 1. 安装 Python 依赖（uv 会自动准备 Python 3.14）
uv sync

# 2. 创建本地数据库（SQLite 文件，不入库）
uv run python manage.py migrate

# 3. 可选：创建超级管理员（用于登录 Django 后台 /admin/）
uv run python manage.py createsuperuser

# 4. 启动开发服务器 → http://localhost:8000
uv run python manage.py runserver
```

### 前端

```bash
cd frontend

# 1. 安装依赖（也可用 npm ci：严格按 lockfile 安装）
npm install

# 2. 启动开发服务器 → http://localhost:3000（带热更新）
npm run dev
```

前端开发服务器会把 API 与 WebSocket 请求自动代理到后端（`localhost:8000`），本地开发时直接访问 `http://localhost:3000` 即可使用整个站点。

### 检查是否就绪

| 检查 | 预期 |
| --- | --- |
| 浏览器打开 `http://localhost:3000` | 正常看到站点页面 |
| 打开 `http://localhost:8000/admin/` | Django 后台登录页（用 `createsuperuser` 创建的账号） |
| `curl http://localhost:8000/site-policy/` | 返回站点策略 JSON |
| `uv run python manage.py check` | 无错误输出 |
| `uv run python manage.py test` | 全套测试通过（`Ran N tests ... OK`） |

> `http://localhost:8000/` 直接访问时，页面来自前端构建产物 `frontend/dist/`；尚未构建前端时先跑一次 `npm run build`。

## 常用命令

| 命令 | 作用 |
| --- | --- |
| `uv sync` | 安装 / 同步 Python 依赖 |
| `uv run python manage.py migrate` | 应用数据库迁移 |
| `uv run python manage.py makemigrations` | 生成迁移文件（修改模型后） |
| `uv run python manage.py runserver` | 启动后端开发服务器（:8000） |
| `uv run python manage.py test` | 运行测试（可加 app 名或 `app.模块`） |
| `uv run python manage.py check` | 检查项目配置 |
| `uv run python manage.py createsuperuser` | 创建超级管理员 |
| `cd frontend && npm run dev` | 启动前端开发服务器（:3000） |
| `cd frontend && npm run build` | 生产构建 |
| `cd frontend && npm test` | 前端单元 / 组件测试（Vitest） |
| `cd frontend && npx playwright test` | 浏览器 E2E（Playwright；见[开发指南](Development)） |

## 生产构建

```bash
cd frontend
npm run build
```

构建产物写入 `frontend/dist/`，由 Django 直接托管：SPA 页面、静态资源，以及 **Django 后台使用的 SurveyJS 静态文件**都在其中，不需要单独部署前端服务。构建脚本自带两项产物断言，产物缺文件会直接失败。

服务器上的安装、更新与维护请看[部署与运维](Operations)。

## 接下来读什么

仓库 `docs/` 目录里有完整文档，建议按顺序：

1. [docs/getting-started.md](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/getting-started.md) —— 本页的详细版
2. [docs/architecture/overview.md](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/architecture/overview.md) —— 架构与模块地图
3. [docs/api/README.md](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/api/README.md) —— API 总览与各模块接口
4. [docs/operations/deployment.md](https://github.com/nhyzcms/club-management-website/blob/documentation/docs/operations/deployment.md) —— 部署与运维

Wiki 上继续：

- [架构总览](Architecture) —— 技术栈、请求链路与设计决策
- [开发指南](Development) —— 开发流程与贡献方式
- [功能一览](Features) —— 全站功能模块速查
- [常见问题](FAQ) —— 遇到问题先查这里

## 几个常见坑

- **`uv.lock` 容易起噪音**：`uv` 的任意命令都可能重写锁文件；提交前用 `git checkout uv.lock` 还原。
- **前端构建内存不足**：webpack 报 `ERR_WORKER_OUT_OF_MEMORY` 时，用 `NODE_OPTIONS="--max-old-space-size=4096" npm run build` 重试——是机器内存压力，不是代码问题。
- **部分目录不入库**：`frontend/dist/`、`db.sqlite3`、`media/`、`data/`、`.env` 都不在仓库里，全新克隆后没有它们是正常的。
