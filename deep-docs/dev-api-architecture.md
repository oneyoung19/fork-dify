# API 后端架构

## 技术栈

| 组件 | 说明 |
|---|---|
| **Flask** | Web 框架 |
| **Flask-RESTX** | REST API + Swagger 文档自动生成 |
| **SQLAlchemy** | ORM，模型继承 `models.base.TypeBase` |
| **Celery + Redis** | 异步任务队列（文档索引、工作流执行） |
| **Pydantic v2** | 配置管理（`DifyConfig`）、DTO 校验 |
| **uv** | Python 包管理 |
| **Ruff** | 格式化 + Lint |

---

## 目录结构

```
api/
├── app_factory.py          # Flask 应用工厂，注册所有 extensions
├── app.py                  # 入口：create_app() → WSGI app
├── dify_app.py             # DifyApp 子类（Flask 扩展）
├── celery_entrypoint.py    # Celery worker 入口
├── configs/                # 全局配置（Pydantic Settings）
│   └── app_config.py       # DifyConfig — 所有环境变量收口
├── controllers/            # HTTP 层（Blueprint + Resource 类）
│   ├── console/            # /console/api/*   控制台 API
│   ├── service_api/        # /v1/*            开放 API（给开发者）
│   ├── web/                # /api/*           WebApp API（给最终用户）
│   ├── files/              # /files/*         文件上传/下载
│   ├── inner_api/          # /inner/api/*     内部服务调用
│   ├── mcp/                # /mcp/*           MCP 协议
│   └── trigger/            # /triggers/*      Webhook / 触发器
├── services/               # 业务逻辑层（协调 repositories/core/tasks）
├── core/                   # 领域核心（LLM 调用、Agent、RAG、工作流引擎）
├── models/                 # SQLAlchemy ORM 模型
├── tasks/                  # Celery 异步任务
├── extensions/             # Flask 扩展初始化（ext_*.py 每个单独一个文件）
├── migrations/             # Alembic 数据库迁移
├── repositories/           # 数据访问层（大表/复杂查询抽象）
├── libs/                   # 通用工具库
├── contexts/               # 请求上下文变量（ContextVar）
├── events/                 # 领域事件
├── factories/              # 对象工厂
└── tests/                  # 单元 + 集成测试
```

---

## Blueprint — URL 路由分区

| Blueprint | URL 前缀 | 用途 | 鉴权 |
|---|---|---|---|
| `console` | `/console/api/` | 控制台管理 API（开发者/管理员） | Session Cookie + CSRF |
| `service_api` | `/v1/` | 开放 REST API（给外部调用方） | API Key (`Authorization: Bearer`) |
| `web` | `/api/` | WebApp API（给已发布应用的最终用户） | Token（URL 参数） |
| `files` | `/files/` | 文件上传、预览、下载 | CSRF |
| `inner_api` | `/inner/api/` | 内部服务间调用（plugin_daemon 等） | Inner API Key |
| `mcp` | `/mcp/` | Model Context Protocol | - |
| `trigger` | `/triggers/` | Webhook / 外部触发器 | - |

---

## 分层架构（DDD + Clean Architecture）

```
HTTP 请求
    ↓
controllers/        ← 解析请求（Pydantic）→ 调用 service → 序列化响应
    ↓
services/           ← 业务编排：调 repositories、core、触发 tasks
    ↓
core/               ← 领域核心：LLM 调用、Agent、RAG Pipeline、工作流引擎
repositories/       ← 数据访问抽象（大表专用）
    ↓
models/             ← SQLAlchemy ORM 模型
extensions/         ← 基础设施：DB、Redis、存储、Celery...
```

### 各层职责

- **controllers**: 只做输入解析 + 响应序列化，不含业务逻辑
- **services**: 协调多个 repository/core 模块，显式声明副作用（DB 写入、外部 I/O、任务派发）
- **core**: 纯领域逻辑，与 Flask 无关
- **repositories**: 针对 workflow executions 等超大表提供查询抽象
- **tasks**: Celery 任务，必须幂等，通过 `services/async_workflow_service` 排入队列

---

## 应用启动流程（app_factory.py）

```
create_app()
  └─ create_flask_app_with_configs()     # 加载 DifyConfig、注册 before/after_request hook
  └─ initialize_extensions(app)          # 按顺序逐个 ext.init_app(app)
       ext_timezone → ext_logging → ext_warnings →
       ext_import_modules → ext_orjson → ext_forward_refs →
       ext_set_secretkey → ext_compress →
       ext_code_based_extension →
       ext_database → ext_app_metrics → ext_migrate →
       ext_redis → ext_storage → ext_logstore →
       ext_celery → ext_login → ext_mail →
       ext_hosting_provider → ext_sentry → ext_proxy_fix →
       ext_blueprints →          ← 注册所有 Blueprint（含 CORS）
       ext_commands → ext_fastopenapi →
       ext_otel → ext_enterprise_telemetry →
       ext_request_logging → ext_session_factory
```

`before_request` hook 做两件事：
1. 初始化日志上下文（`init_request_context`）
2. 企业版 License 校验（有豁免名单，防止登录页死循环）

---

## 配置系统

所有配置通过 `configs.dify_config`（Pydantic Settings 实例）统一读取环境变量，**禁止**在业务代码中直接读 `os.environ`。

```python
from configs import dify_config

if dify_config.DEBUG:
    ...
```

配置分组在 `configs/` 下多个 mixin 文件，最终合并为 `DifyConfig`。

---

## 异步任务（Celery）

- Broker + Result Backend：Redis
- Worker 进程与 API 进程使用同一镜像，通过入口区分：
  - API：`gunicorn app:app`
  - Worker：`celery_entrypoint.py`
  - Beat（定时任务）：`worker_beat` 服务
- 业务代码通过 `services/async_workflow_service` 排队，不直接调用 `.delay()`
- 所有 task 必须幂等，出错后重试不产生副作用

---

## 关键基础设施访问规范

| 资源 | 访问方式 |
|---|---|
| 数据库 | `from extensions import ext_database; db = ext_database.db`，用 SQLAlchemy context manager |
| Redis | `from extensions.ext_redis import redis_client` |
| 存储（OSS/本地） | `from extensions.ext_storage import storage` |
| 出站 HTTP | `from core.helper.ssrf_proxy import ...`（防 SSRF） |
| 配置 | `from configs import dify_config` |

---

## 测试

```bash
# 运行所有测试
make test

# 运行指定测试
make test TARGET_TESTS=./api/tests/unit_tests/...

# 格式化
make format

# Lint + 类型检查
make lint && make type-check
```

集成测试依赖真实数据库（Testcontainers），仅 CI 运行，本地不需要跑。
