# Dify Docker Compose 架构说明

## 架构图

```mermaid
graph TB
    User["🌐 用户浏览器"] -->|"80/443"| nginx

    subgraph 入口层
        nginx["nginx\n反向代理"]
    end

    nginx -->|"/console, /api, /v1"| api
    nginx -->|"/"| web

    subgraph 应用层
        web["web\nNext.js 前端\n:3000"]
        api["api\nFlask API Server\n:5001"]
        plugin_daemon["plugin_daemon\n插件守护进程\n:5002/:5003"]
    end

    subgraph 异步任务层
        worker["worker\nCelery Worker\n处理 dataset/workflow/mail 等队列"]
        worker_beat["worker_beat\nCelery Beat\n定时任务调度器"]
    end

    subgraph 数据层
        db_postgres["db_postgres\nPostgreSQL :5432\n主业务数据库"]
        redis["redis\nRedis :6379\n缓存 + Celery 消息队列"]
        weaviate["weaviate\nWeaviate :8080\n向量数据库 (RAG)"]
    end

    subgraph 安全隔离层
        sandbox["sandbox\n代码沙箱\n:8194\n执行用户代码"]
        ssrf_proxy["ssrf_proxy\nSquid 代理\n:3128\n防 SSRF 攻击"]
    end

    api -->|"读写业务数据"| db_postgres
    api -->|"缓存/会话"| redis
    api -->|"向量检索"| weaviate
    api -->|"派发异步任务"| redis
    api -->|"调用插件"| plugin_daemon
    api -->|"执行代码节点"| sandbox

    worker -->|"消费任务"| redis
    worker -->|"读写数据"| db_postgres
    worker -->|"向量写入"| weaviate
    worker_beat -->|"定时触发"| redis

    sandbox -->|"外网请求走代理"| ssrf_proxy
    api -->|"外网请求走代理"| ssrf_proxy
    ssrf_proxy -->|"过滤后放行"| Internet["🌍 外部 LLM API\nOpenAI / Anthropic 等"]

    plugin_daemon -->|"回调 API"| api
    plugin_daemon -->|"读写插件数据"| db_postgres
```

## 各服务职责说明

| 服务 | 镜像 | 职责 |
|---|---|---|
| **nginx** | nginx:latest | 统一入口，路由分发，SSL 终止 |
| **web** | langgenius/dify-web:1.13.3 | Next.js 前端，用户界面 |
| **api** | langgenius/dify-api:1.13.3 | Flask API，处理同步请求，运行 Gunicorn (gevent) |
| **worker** | langgenius/dify-api:1.13.3 | Celery Worker，处理耗时异步任务（文档索引、workflow 执行等） |
| **worker_beat** | langgenius/dify-api:1.13.3 | Celery Beat，定时任务调度（日志清理、插件升级检查等） |
| **db_postgres** | postgres:15-alpine | 主数据库，存储用户、应用、对话、工作流等业务数据 |
| **redis** | redis:6-alpine | 双重角色：① 缓存/会话 ② Celery 消息队列的 Broker |
| **weaviate** | semitechnologies/weaviate:1.27.0 | 向量数据库，存储文档 embedding，支撑 RAG 知识库检索 |
| **sandbox** | langgenius/dify-sandbox:0.2.14 | 隔离沙箱，安全执行 workflow 中用户编写的 Python/JS 代码 |
| **ssrf_proxy** | ubuntu/squid:latest | Squid 正向代理，防止服务器被利用发起内网攻击（SSRF） |
| **plugin_daemon** | langgenius/dify-plugin-daemon:0.5.3-local | 插件运行时，管理第三方插件的安装和执行 |

## 关键设计说明

### api / worker / worker_beat 使用同一镜像
三个服务共用 `langgenius/dify-api` 镜像，通过环境变量 `MODE` 区分启动模式：
- `MODE=api` → 启动 Gunicorn HTTP 服务
- `MODE=worker` → 启动 Celery Worker
- `MODE=beat` → 启动 Celery Beat

### Redis 的双重角色
- **DB 0**：应用缓存、会话存储
- **DB 1**：Celery Broker，api 生产任务，worker 消费任务

### SSRF 防护机制
sandbox 和 api 发出的所有外网 HTTP 请求都必须经过 `ssrf_proxy`（Squid），
防止恶意用户构造请求探测内网服务。

### 网络隔离
- `ssrf_proxy_network`：sandbox、api、worker 专用，与代理通信
- `default`：其余服务互通
- sandbox 不加入 default 网络，只能通过代理访问外网，进一步隔离
