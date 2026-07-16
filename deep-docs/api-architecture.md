# Dify API Backend 架构全览

> 学习用文档：梳理 `/api` 工程的目录结构、调用关系和设计模式

---

## 目录

1. [工程整体分层](#1-工程整体分层)
2. [目录结构说明](#2-目录结构说明)
3. [应用启动流程](#3-应用启动流程)
4. [HTTP 请求全链路](#4-http-请求全链路)
5. [Controllers 层详解](#5-controllers-层详解)
6. [Services 层详解](#6-services-层详解)
7. [Core 层详解](#7-core-层详解)
8. [Models 层详解](#8-models-层详解)
9. [Celery 异步任务架构](#9-celery-异步任务架构)
10. [事件系统 (Domain Events)](#10-事件系统-domain-events)
11. [Extensions 加载顺序](#11-extensions-加载顺序)
12. [多租户隔离机制](#12-多租户隔离机制)
13. [Repository 模式](#13-repository-模式)
14. [设计模式汇总](#14-设计模式汇总)

---

## 1. 工程整体分层

```mermaid
graph TD
    subgraph Client["客户端"]
        WEB["Web Browser / SDK Client"]
    end

    subgraph HTTP["HTTP 层"]
        GN["Gunicorn + Gevent Workers"]
    end

    subgraph Controllers["Controllers 层 — 处理 HTTP 请求"]
        C1["console/  管理台 API"]
        C2["service_api/  服务 API"]
        C3["web/  嵌入式前端"]
        C4["inner_api/  内部 API"]
        C5["files/  文件上传下载"]
        C6["mcp/  MCP 集成"]
        C7["trigger/  Webhook 触发"]
    end

    subgraph Services["Services 层 — 业务逻辑"]
        S1["app_service.py"]
        S2["workflow_service.py"]
        S3["conversation_service.py"]
        S4["dataset_service.py"]
        S5["message_service.py"]
        S6["...80+ 其他 Service"]
    end

    subgraph Core["Core 层 — 核心执行引擎"]
        K1["core/app/  App 生成器"]
        K2["core/workflow/  工作流 DAG 引擎"]
        K3["core/rag/  知识库检索"]
        K4["core/model_manager.py  LLM 调用"]
        K5["core/tools/  工具执行"]
        K6["core/prompt/  Prompt 渲染"]
    end

    subgraph Models["Models 层 — ORM 数据模型"]
        M1["Account / Tenant"]
        M2["App / Workflow"]
        M3["Conversation / Message"]
        M4["Dataset / Document / Segment"]
    end

    subgraph Storage["持久化层"]
        DB["PostgreSQL / MySQL"]
        REDIS["Redis<br/>缓存 + Celery Broker"]
        FS["S3 / Local FS<br/>文件存储"]
    end

    subgraph Async["异步层"]
        CELERY["Celery Workers"]
        TASKS["tasks/  异步任务 40+"]
    end

    subgraph Events["事件系统"]
        EV["Blinker 信号<br/>events/"]
        EH["事件处理器<br/>events/event_handlers/"]
    end

    WEB --> GN
    GN --> Controllers
    Controllers --> Services
    Services --> Core
    Services --> Models
    Core --> Models
    Models --> DB
    Services --> REDIS
    Core --> FS
    Services --> CELERY
    CELERY --> TASKS
    TASKS --> Models
    Services --> EV
    EV --> EH
```

---

## 2. 目录结构说明

```mermaid
graph LR
    ROOT["/api/"]

    ROOT --> APP["app.py<br/>Flask 入口"]
    ROOT --> FACTORY["app_factory.py<br/>应用工厂"]
    ROOT --> DIFYAPP["dify_app.py<br/>DifyApp 子类"]
    ROOT --> CELERY_EP["celery_entrypoint.py<br/>Celery Worker 入口"]

    ROOT --> CTRL["controllers/<br/>HTTP 请求处理"]
    ROOT --> SVC["services/<br/>业务逻辑层"]
    ROOT --> CORE["core/<br/>核心引擎"]
    ROOT --> MDL["models/<br/>ORM 数据模型"]
    ROOT --> EXT["extensions/<br/>Flask 扩展 29个"]
    ROOT --> TSK["tasks/<br/>Celery 异步任务 40+"]
    ROOT --> REPO["repositories/<br/>数据访问抽象"]
    ROOT --> EVT["events/<br/>领域事件系统"]
    ROOT --> FAC["factories/<br/>对象工厂"]
    ROOT --> FLD["fields/<br/>DTO 序列化"]
    ROOT --> LIB["libs/<br/>通用工具"]
    ROOT --> CTX["contexts/<br/>请求上下文管理"]
    ROOT --> CFG["configs/<br/>配置管理"]
    ROOT --> MIG["migrations/<br/>Alembic 数据库迁移"]
    ROOT --> CMD["commands/<br/>Flask CLI 命令"]
    ROOT --> ENT["enterprise/<br/>企业版功能"]
    ROOT --> PROV["providers/<br/>外部 provider 集成"]
    ROOT --> CONST["constants/<br/>应用常量"]
```

---

## 3. 应用启动流程

```mermaid
sequenceDiagram
    participant ENTRY as app.py
    participant FACTORY as app_factory.py
    participant DIFYAPP as DifyApp
    participant EXT as extensions/*
    participant FLASK as Flask

    ENTRY->>FACTORY: create_app()
    FACTORY->>FACTORY: create_flask_app_with_configs()
    FACTORY->>DIFYAPP: DifyApp(__name__)
    DIFYAPP-->>FACTORY: app instance

    FACTORY->>FACTORY: app.config.from_object(dify_config)
    FACTORY->>FACTORY: register before_request hooks
    FACTORY->>FACTORY: register after_request hooks

    FACTORY->>FACTORY: initialize_extensions(app)

    loop 按依赖顺序加载 29 个扩展
        FACTORY->>EXT: ext_timezone.init_app(app)
        FACTORY->>EXT: ext_logging.init_app(app)
        FACTORY->>EXT: ext_database.init_app(app)
        FACTORY->>EXT: ext_redis.init_app(app)
        FACTORY->>EXT: ext_celery.init_app(app)
        FACTORY->>EXT: ext_login.init_app(app)
        FACTORY->>EXT: ext_blueprints.init_app(app)
        FACTORY->>EXT: ext_otel.init_app(app)
        FACTORY->>EXT: ...其他扩展
    end

    FACTORY-->>ENTRY: app (ready)
    ENTRY-->>FLASK: gunicorn 启动监听
```

---

## 4. HTTP 请求全链路

以 `POST /api/chat-messages` (发送对话消息) 为例：

```mermaid
sequenceDiagram
    participant CLIENT as 客户端
    participant GN as Gunicorn/Gevent
    participant CTRL as Controller<br/>web/conversation.py
    participant AUTH as 认证装饰器
    participant SVC as ConversationService
    participant GEN as ChatAppGenerator<br/>core/app/apps/chat/
    participant RAG as core/rag/
    participant LLM as core/model_manager.py
    participant DB as PostgreSQL
    participant CELERY as Celery Queue

    CLIENT->>GN: POST /api/chat-messages<br/>Authorization: Bearer <token>

    GN->>CTRL: route to controller
    CTRL->>AUTH: @login_required 验证 token
    AUTH->>DB: 查询 Account
    DB-->>AUTH: Account + current_tenant
    AUTH-->>CTRL: user context

    CTRL->>CTRL: Pydantic 解析请求体
    CTRL->>SVC: conversation_service.create_message(...)

    SVC->>DB: INSERT Message (status=sending)
    SVC->>GEN: app_generator.generate(...)

    GEN->>DB: SELECT App, AppConfig (加载应用配置)
    GEN->>RAG: retrieval.search(query) (知识库检索)
    RAG->>DB: SELECT Segment WHERE dataset_id=...
    RAG-->>GEN: relevant_context[]

    GEN->>LLM: model_manager.invoke(messages, tools)
    LLM-->>GEN: LLMResult (token stream)

    GEN->>DB: UPDATE Message (content=response)
    GEN-->>SVC: MessageResult

    SVC->>CELERY: dispatch annotation_task (异步)
    SVC-->>CTRL: Message object

    CTRL->>CTRL: fields/message_fields.py 序列化
    CTRL-->>CLIENT: HTTP 200 JSON
```

---

## 5. Controllers 层详解

### 7 个 Blueprint 对照表

```mermaid
graph TD
    subgraph Blueprints["7 个 Flask Blueprint"]
        B1["console/<br/>前缀: /console/api<br/>管理台 CRUD 操作<br/>Auth: token-based"]
        B2["service_api/<br/>前缀: /api<br/>服务 API (App Provider)<br/>Auth: API Key"]
        B3["web/<br/>前缀: (无)<br/>嵌入式 Web 端<br/>Auth: 条件化"]
        B4["inner_api/<br/>前缀: (无)<br/>内部服务间调用<br/>Auth: internal token"]
        B5["files/<br/>前缀: /files<br/>文件上传下载<br/>Auth: CSRF token"]
        B6["mcp/<br/>前缀: /mcp<br/>MCP Server 集成<br/>Auth: 自定义"]
        B7["trigger/<br/>前缀: (无)<br/>Webhook 接收<br/>Auth: custom headers"]
    end

    subgraph Registration["ext_blueprints.py 注册"]
        REG["app.register_blueprint(console_bp)<br/>app.register_blueprint(api_bp)<br/>app.register_blueprint(web_bp)<br/>..."]
    end

    Blueprints --> Registration
```

### Console Blueprint 内部结构（以 console 为例）

```mermaid
graph LR
    CONSOLE["controllers/console/"]

    CONSOLE --> APP_DIR["app/<br/>50+ 子模块"]
    CONSOLE --> DATASETS["datasets/<br/>知识库端点"]
    CONSOLE --> WORKSPACE["workspace/<br/>工作区管理"]
    CONSOLE --> AUTH_DIR["auth/<br/>认证端点"]
    CONSOLE --> BILLING["billing/<br/>计费操作"]

    APP_DIR --> APP_PY["app.py<br/>GET/POST /apps"]
    APP_DIR --> WF_PY["workflow.py<br/>草稿/发布"]
    APP_DIR --> CONV_PY["conversation.py<br/>对话管理"]
    APP_DIR --> MSG_PY["message.py<br/>消息操作"]
    APP_DIR --> MODEL_PY["model_config.py<br/>模型配置"]
```

### Controller 编写模式

```mermaid
graph TD
    subgraph Pattern["Controller Resource 模式 (Flask-RESTX)"]
        DEC1["@login_required"]
        DEC2["@account_initialization_required"]
        DEC3["@edit_permission_required"]
        DEC4["@cloud_billing_check"]

        METHOD["def get/post/patch/delete(self, ...)"]
        PARSE["Pydantic 解析请求体/参数"]
        CALL["调用 Service 方法"]
        SERIAL["fields/* DTO 序列化"]
        RESP["return HTTP response"]

        DEC1 --> DEC2 --> DEC3 --> DEC4 --> METHOD
        METHOD --> PARSE --> CALL --> SERIAL --> RESP
    end
```

---

## 6. Services 层详解

```mermaid
graph TD
    subgraph Core_Services["核心领域 Service"]
        AS["app_service.py<br/>App CRUD + 模板生成"]
        WS["workflow_service.py<br/>工作流编排"]
        AWS["async_workflow_service.py<br/>异步工作流队列"]
        CS["conversation_service.py<br/>对话历史/上下文"]
        MS["message_service.py<br/>消息持久化"]
        DS["dataset_service.py<br/>知识库操作"]
        WSP["workspace_service.py<br/>租户/工作区管理"]
    end

    subgraph Integration_Services["集成 Service"]
        MPS["model_provider_service.py<br/>LLM Provider 注册"]
        AES["api_based_extension_service.py"]
        PS["plugin/ 插件执行"]
        TS["tools/ 工具管理"]
    end

    subgraph Special_Services["专项 Service"]
        FS["feedback_service.py"]
        ANS["annotation_service.py"]
        TAGS["tag_service.py"]
        FIS["file_service.py"]
        OPS["ops_service.py 链路追踪"]
    end

    subgraph Auth_Services["认证 Service"]
        AUTH_S["auth/auth_service.py"]
        WA["auth/webapp_auth_service.py"]
        OAUTH["auth/oauth_server.py"]
    end

    subgraph Error["错误定义"]
        ERR["errors/app.py<br/>errors/workflow.py<br/>errors/..."]
    end
```

### Service 调用模式

```mermaid
sequenceDiagram
    participant SVC as AppService
    participant DB as SQLAlchemy DB
    participant EVT as Domain Event
    participant CELERY as Celery

    Note over SVC: services/app_service.py

    SVC->>SVC: 验证业务规则 (tenant_id, permission)
    SVC->>DB: db.session.add(App(...))
    SVC->>DB: db.session.commit()
    SVC->>EVT: app_was_created.send(app)
    Note over EVT: events/app_event.py (Blinker)
    SVC->>CELERY: async_task.delay(app_id)
    SVC-->>Caller: App 对象 (非 HTTP exception)
```

---

## 7. Core 层详解

### core/ 内部模块地图

```mermaid
graph TD
    CORE["core/"]

    CORE --> APP_DIR["app/<br/>App 生成 & 执行"]
    CORE --> WF_DIR["workflow/<br/>DAG 工作流引擎"]
    CORE --> RAG_DIR["rag/<br/>知识库检索"]
    CORE --> LLM["model_manager.py<br/>LLM 统一调用"]
    CORE --> PROV["provider_manager.py<br/>Provider 注册中心"]
    CORE --> PROMPT["prompt/<br/>Prompt 解析渲染"]
    CORE --> TOOLS["tools/<br/>工具执行"]
    CORE --> PLUGIN["plugin/<br/>插件执行层"]
    CORE --> LLMGEN["llm_generator/<br/>代码/Prompt 生成"]
    CORE --> DB_DIR["db/<br/>数据库 Session 工厂"]
    CORE --> REPO_DIR["repositories/<br/>Repository 接口"]
    CORE --> HELPER["helper/<br/>SSRF Proxy, 工具"]
    CORE --> LOG_DIR["logging/<br/>结构化日志上下文"]
    CORE --> ERR_DIR["errors/<br/>Core 异常"]

    APP_DIR --> APPS["apps/<br/>Chat / Workflow / Completion"]
    APP_DIR --> PIPELINE["task_pipeline/<br/>RAG / LLM / FunctionCall"]
    APP_DIR --> LAYERS["layers/<br/>Pause / Trigger / TimeSlice"]
    APP_DIR --> ENTITIES["entities/<br/>AppConfig / InvokeDTO"]

    WF_DIR --> ENTRY["workflow_entry.py<br/>工作流入口"]
    WF_DIR --> NODE_FAC["node_factory.py<br/>Node 实例化"]
    WF_DIR --> NODES["nodes/<br/>20+ 节点类型"]
    WF_DIR --> VPOOL["variable_pool_initializer.py"]
```

### App 生成器策略模式

```mermaid
graph TD
    BASE["BaseAppGenerator<br/>core/app/apps/base_app_generator.py"]

    BASE --> CHAT["ChatAppGenerator<br/>core/app/apps/chat/"]
    BASE --> ADV_CHAT["AdvancedChatAppGenerator<br/>core/app/apps/advanced_chat/"]
    BASE --> COMP["CompletionAppGenerator<br/>core/app/apps/completion/"]
    BASE --> WF_GEN["WorkflowAppGenerator<br/>core/app/apps/workflow/"]

    CHAT --> PIPELINE["task_pipeline/<br/>RAG → LLM → Tool Call"]
    ADV_CHAT --> PIPELINE
    COMP --> PIPELINE
    WF_GEN --> DAG["DAG Execution<br/>core/workflow/workflow_entry.py"]
```

### Workflow DAG 执行流程

```mermaid
graph LR
    ENTRY["workflow_entry.py<br/>启动工作流"] --> POOL["variable_pool_initializer.py<br/>初始化变量池"]
    POOL --> FACTORY["node_factory.py<br/>根据 node_type 实例化"]

    FACTORY --> START["StartNode"]
    FACTORY --> LLM_NODE["LLMNode"]
    FACTORY --> HTTP["HttpRequestNode"]
    FACTORY --> CODE["CodeNode"]
    FACTORY --> COND["ConditionNode"]
    FACTORY --> ITER["IterationNode"]
    FACTORY --> LOOP["LoopNode"]
    FACTORY --> TOOL_NODE["ToolCallNode"]
    FACTORY --> MORE["...20+ 类型"]

    START -->|变量输出| LLM_NODE
    LLM_NODE -->|条件分支| COND
    COND -->|true 分支| HTTP
    COND -->|false 分支| CODE
    HTTP --> OUTPUTS["workflow_run_outputs.py<br/>提取最终输出"]
    CODE --> OUTPUTS
```

---

## 8. Models 层详解

### 核心 ORM 模型关系

```mermaid
erDiagram
    Tenant {
        string id PK
        string name
        string plan
        datetime created_at
    }

    Account {
        string id PK
        string name
        string email
        datetime created_at
    }

    TenantAccountJoin {
        string tenant_id FK
        string account_id FK
        string role
    }

    App {
        string id PK
        string tenant_id FK
        string name
        string mode
        string icon
        string description
        datetime created_at
    }

    Workflow {
        string id PK
        string tenant_id FK
        string app_id FK
        string version
        json graph
        json features
        string status
    }

    WorkflowRun {
        string id PK
        string workflow_id FK
        string status
        json inputs
        json outputs
        datetime started_at
        datetime finished_at
    }

    WorkflowNodeExecution {
        string id PK
        string workflow_run_id FK
        string node_id
        string node_type
        string status
        json inputs
        json outputs
    }

    Conversation {
        string id PK
        string app_id FK
        string from_account_id FK
        string status
        datetime created_at
    }

    Message {
        string id PK
        string conversation_id FK
        string query
        string answer
        string status
        datetime created_at
    }

    Dataset {
        string id PK
        string tenant_id FK
        string name
        string embedding_model
    }

    Document {
        string id PK
        string dataset_id FK
        string name
        string status
    }

    Segment {
        string id PK
        string document_id FK
        string content
        vector embedding
    }

    Tenant ||--o{ TenantAccountJoin : "has members"
    Account ||--o{ TenantAccountJoin : "belongs to"
    Tenant ||--o{ App : "owns"
    App ||--o{ Workflow : "has published"
    Workflow ||--o{ WorkflowRun : "has executions"
    WorkflowRun ||--o{ WorkflowNodeExecution : "has node runs"
    App ||--o{ Conversation : "has conversations"
    Conversation ||--o{ Message : "has messages"
    Tenant ||--o{ Dataset : "owns"
    Dataset ||--o{ Document : "contains"
    Document ||--o{ Segment : "split into"
```

### Model Base 继承结构

```mermaid
classDiagram
    class Base {
        <<DeclarativeBase>>
        +metadata
    }

    class TypeBase {
        <<MappedAsDataclass + DeclarativeBase>>
        +metadata
    }

    class DefaultFieldsMixin {
        +id: StringUUID (uuidv7)
        +created_at: datetime
        +updated_at: datetime
    }

    class App {
        +tenant_id: str
        +name: str
        +mode: AppMode
        +config: JSON
    }

    class Workflow {
        +app_id: str
        +graph: JSON
        +version: str
    }

    Base <|-- App
    Base <|-- Workflow
    DefaultFieldsMixin <|-- App
    DefaultFieldsMixin <|-- Workflow
```

---

## 9. Celery 异步任务架构

```mermaid
graph TD
    subgraph Producer["任务生产者"]
        SVC["Service 层<br/>services/async_workflow_service.py"]
        CTRL2["Controller<br/>POST /workflows/:id/run"]
    end

    subgraph Broker["Redis 消息队列"]
        Q_SAND["Queue: sandbox<br/>免费用户"]
        Q_TEAM["Queue: team<br/>付费团队"]
        Q_PRO["Queue: professional<br/>企业版"]
        Q_DEF["Queue: default<br/>后台作业"]
    end

    subgraph Workers["Celery Workers"]
        W1["Worker 1<br/>--queues=team,pro<br/>--concurrency=4"]
        W2["Worker 2<br/>--queues=sandbox,default<br/>--concurrency=2"]
    end

    subgraph Tasks["主要任务类别"]
        T1["async_workflow_tasks.py<br/>工作流执行"]
        T2["document_indexing_sync_task.py<br/>知识库索引"]
        T3["add_document_to_index_task.py<br/>向量化 embedding"]
        T4["delete_account_task.py<br/>账户清理"]
        T5["annotation/ 用户反馈处理"]
        T6["app_generate/ 应用生成任务"]
    end

    CTRL2 --> SVC
    SVC -->|route by tier| Q_SAND
    SVC -->|route by tier| Q_TEAM
    SVC -->|route by tier| Q_PRO
    SVC -->|background| Q_DEF

    Q_TEAM --> W1
    Q_PRO --> W1
    Q_SAND --> W2
    Q_DEF --> W2

    W1 --> T1
    W2 --> T2
    W1 --> T3
    W2 --> T4
```

### Celery Worker 执行上下文

```mermaid
sequenceDiagram
    participant QUEUE as Redis Queue
    participant WORKER as Celery Worker
    participant FLASK_CTX as Flask App Context
    participant TASK as Task Function
    participant DB as PostgreSQL

    QUEUE->>WORKER: 取出任务消息
    WORKER->>FLASK_CTX: with app.app_context():
    FLASK_CTX->>FLASK_CTX: init_request_context() (日志上下文)
    FLASK_CTX->>TASK: execute task function

    TASK->>DB: Session(db.engine) 创建 session
    TASK->>TASK: execute_workflow_professional(data)
    TASK->>DB: 查询 WorkflowRun
    TASK->>TASK: WorkflowAppGenerator().generate(...)
    TASK->>DB: UPDATE WorkflowRun (status, outputs)
    TASK->>DB: session.commit()

    TASK-->>WORKER: task result
    WORKER->>QUEUE: 更新 result backend (Redis)

    Note over WORKER: 失败时: self.retry(countdown=60 * 2^n)
```

---

## 10. 事件系统 (Domain Events)

```mermaid
graph LR
    subgraph Signals["信号定义 (Blinker)"]
        E1["app_was_created"]
        E2["app_was_updated"]
        E3["app_was_deleted"]
        E4["app_published_workflow_was_updated"]
        E5["app_draft_workflow_was_synced"]
        E6["dataset_was_created"]
        E7["message_was_created"]
        E8["tenant_was_created"]
    end

    subgraph Emitters["事件发射者 (Services)"]
        AS2["AppService.create_app()"]
        WS2["WorkflowService.publish_workflow()"]
        DS2["DatasetService.create_dataset()"]
    end

    subgraph Handlers["事件处理器 (event_handlers/)"]
        H1["sync_webhook_when_app_created.py"]
        H2["create_site_record_when_app_created.py"]
        H3["sync_workflow_schedule_when_app_published.py"]
        H4["update_app_triggers_when_published.py"]
        H5["delete_tool_parameters_cache_when_sync_draft.py"]
        H6["...11+ 其他处理器"]
    end

    AS2 -->|发射| E1
    WS2 -->|发射| E4
    DS2 -->|发射| E6

    E1 -->|@connect| H1
    E1 -->|@connect| H2
    E4 -->|@connect| H3
    E4 -->|@connect| H4
    E5 -->|@connect| H5
```

### 事件使用代码模式

```mermaid
sequenceDiagram
    participant S as AppService
    participant DB2 as DB Session
    participant SIG as app_was_created (Blinker Signal)
    participant H as create_site_record_handler

    S->>DB2: app = App(...); db.session.add(app)
    S->>DB2: db.session.commit()
    S->>SIG: app_was_created.send(app)
    Note over SIG: 同步调用所有订阅者
    SIG->>H: create_site_record(sender=app)
    H->>DB2: site = Site(app_id=app.id, ...)
    H->>DB2: db.session.add(site); commit()
    H-->>SIG: done
    SIG-->>S: all handlers done
    S-->>Caller: return app
```

---

## 11. Extensions 加载顺序

```mermaid
graph TD
    START["app_factory.py<br/>initialize_extensions()"]

    START --> E1["1. ext_timezone<br/>设置时区"]
    E1 --> E2["2. ext_logging<br/>结构化日志 (JSON)"]
    E2 --> E3["3. ext_warnings<br/>Python warnings"]
    E3 --> E4["4. ext_import_modules<br/>预加载模块"]
    E4 --> E5["5. ext_orjson<br/>快速 JSON 序列化"]
    E5 --> E6["6. ext_forward_refs<br/>Pydantic 前向引用"]
    E6 --> E7["7. ext_set_secretkey<br/>Flask secret key"]
    E7 --> E8["8. ext_compress<br/>响应 gzip 压缩"]
    E8 --> E9["9. ext_code_based_extension<br/>自定义代码运行器"]
    E9 --> E10["10. ext_database ★<br/>SQLAlchemy + gevent pool"]
    E10 --> E11["11. ext_app_metrics<br/>Prometheus 指标"]
    E11 --> E12["12. ext_migrate<br/>Alembic 迁移"]
    E12 --> E13["13. ext_redis ★<br/>Redis 客户端"]
    E13 --> E14["14. ext_storage<br/>S3/Local 文件存储"]
    E14 --> E15["15. ext_logstore<br/>日志持久化"]
    E15 --> E16["16. ext_celery ★<br/>Celery Worker"]
    E16 --> E17["17. ext_login ★<br/>Flask-Login 管理器"]
    E17 --> E18["18. ext_mail<br/>邮件发送"]
    E18 --> E19["19. ext_hosting_provider<br/>托管配置"]
    E19 --> E20["20. ext_sentry<br/>错误追踪"]
    E20 --> E21["21. ext_proxy_fix<br/>ProxyFix 中间件"]
    E21 --> E22["22. ext_blueprints ★<br/>注册 7 个 Blueprint"]
    E22 --> E23["23. ext_commands<br/>CLI 命令"]
    E23 --> E24["24. ext_fastopenapi<br/>OpenAPI/Swagger"]
    E24 --> E25["25. ext_otel<br/>OpenTelemetry 追踪"]
    E25 --> E26["26. ext_enterprise_telemetry<br/>企业版遥测"]
    E26 --> E27["27. ext_request_logging<br/>请求/响应日志"]
    E27 --> E28["28. ext_session_factory<br/>Session 管理"]
    E28 --> DONE["Flask App Ready ✓"]

    style E10 fill:#ff9,stroke:#f90
    style E13 fill:#ff9,stroke:#f90
    style E16 fill:#ff9,stroke:#f90
    style E17 fill:#ff9,stroke:#f90
    style E22 fill:#ff9,stroke:#f90
```

> ★ 标注为关键扩展，有依赖顺序要求

---

## 12. 多租户隔离机制

```mermaid
graph TD
    subgraph Request["HTTP 请求进入"]
        REQ["POST /console/api/apps"]
    end

    subgraph Auth["认证层"]
        LOGIN["@login_required<br/>Flask-Login 加载 Account"]
        TENANT["account.current_tenant<br/>= Tenant 对象"]
    end

    subgraph Service["Service 层查询"]
        FILTER["filters = [App.tenant_id == tenant_id]<br/>ALL 查询强制加租户过滤"]
    end

    subgraph DB["数据库层"]
        IDX["复合索引<br/>ix_app_tenant_id_created<br/>(tenant_id, created_at)"]
        ROWS["只返回该租户数据"]
    end

    subgraph Isolation["隔离保证"]
        T_A["租户 A 的数据"]
        T_B["租户 B 的数据"]
        WALL["物理行隔离<br/>(同一 DB, 不同 tenant_id)"]
    end

    REQ --> LOGIN
    LOGIN --> TENANT
    TENANT --> FILTER
    FILTER --> IDX
    IDX --> ROWS

    T_A --- WALL
    T_B --- WALL

    style WALL fill:#fcc,stroke:#f00
```

### 租户上下文传递链

```mermaid
graph LR
    TOKEN["Request Header<br/>Authorization: Bearer token"] -->|Flask-Login| ACCOUNT["Account<br/>account.current_tenant_id"]
    ACCOUNT -->|Controller 传入| SVC_CALL["service.get_apps(tenant_id=current_tenant_id)"]
    SVC_CALL -->|自动过滤| QUERY["SELECT * FROM app<br/>WHERE tenant_id = :tid"]
    QUERY --> RESULT["只返回本租户数据"]
```

---

## 13. Repository 模式

```mermaid
graph LR
    subgraph Interface["抽象接口 (core/repositories/)"]
        IFACE["APIWorkflowRunRepository<br/>(Abstract Base Class)"]
    end

    subgraph Impl["具体实现 (repositories/)"]
        SQLA["SQLAlchemyAPIWorkflowRunRepository"]
    end

    subgraph Factory["工厂 (repositories/factory.py)"]
        FAC2["DifyAPIRepositoryFactory<br/>.create_api_workflow_run_repository(session_maker)"]
    end

    subgraph Consumer["消费者 (services/)"]
        SVC2["WorkflowRunService<br/>依赖 APIWorkflowRunRepository 接口"]
    end

    IFACE --> SQLA
    FAC2 -->|注入| SVC2
    FAC2 -->|实例化| SQLA
    SVC2 -->|调用接口方法| IFACE
```

---

## 14. 设计模式汇总

```mermaid
mindmap
  root((Dify API 设计模式))
    应用架构
      分层架构 Controller→Service→Core→Model
      领域驱动设计 DDD
        实体 App Workflow Account
        值对象 AppMode MessageStatus
        聚合根 App 聚合 Workflow Conversation
        领域事件 Blinker Signals
        领域服务 AppService WorkflowService
    数据访问
      Repository 模式
        抽象接口 core/repositories
        SQLAlchemy 实现 repositories/sqlalchemy_*
        工厂注入 repositories/factory.py
      ORM 映射 SQLAlchemy 2.0 Mapped
    创建模式
      工厂模式 AppGenerators NodeFactory
      建造者模式 AppConfig 分步组装
      应用工厂 app_factory.py create_app
    行为模式
      策略模式 ChatGen WorkflowGen CompletionGen
      模板方法 BaseAppGenerator._execute_pipeline
      观察者模式 Blinker 信号系统
      命令模式 Celery 异步任务
    架构模式
      CQRS-lite 写操作触发事件
      多租户 tenant_id 行级隔离
      依赖注入 构造函数注入 Repository
      中间件链 Layers pause trigger timeslice
```

---

## 快速学习路径建议

| 阶段 | 目标 | 推荐阅读文件 |
|------|------|------------|
| **入门** | 理解项目启动 | `app_factory.py`, `dify_app.py` |
| **HTTP 流程** | 理解请求路由 | `extensions/ext_blueprints.py`, `controllers/console/app/app.py` |
| **业务逻辑** | 理解 Service 层 | `services/app_service.py`, `services/workflow_service.py` |
| **核心引擎** | 理解 App 执行 | `core/app/apps/chat/app_generator.py` |
| **工作流** | 理解 DAG 执行 | `core/workflow/workflow_entry.py`, `core/workflow/node_factory.py` |
| **数据模型** | 理解 ORM 设计 | `models/base.py`, `models/model.py` (重点 App, Workflow) |
| **异步架构** | 理解 Celery 任务 | `tasks/async_workflow_tasks.py`, `extensions/ext_celery.py` |
| **事件系统** | 理解解耦设计 | `events/app_event.py`, `events/event_handlers/` |
