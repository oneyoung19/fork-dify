# Web 端路由架构

Next.js App Router，基于 `web/app/` 目录的文件系统路由。
括号目录 `(xxx)` 是 Route Group，**不影响 URL**，仅用于共享 Layout。

---

## 总览

```
/                        → 根页面，loading 后跳转 /apps
├── (commonLayout)       → 主控制台（需登录，带顶部导航栏）
│   ├── /apps
│   ├── /app/[appId]/...
│   ├── /datasets/...
│   ├── /explore/...
│   ├── /plugins
│   ├── /tools
│   └── /education-apply
├── (shareLayout)        → 公开分享页（无导航栏，Token 鉴权）
│   ├── /chat/[token]
│   ├── /chatbot/[token]
│   ├── /completion/[token]
│   ├── /workflow/[token]
│   ├── /webapp-signin/...
│   └── /webapp-reset-password/...
├── (humanInputLayout)   → 工作流人工输入表单
│   └── /form/[token]
├── /signin/...          → 控制台登录
├── /signup/...          → 控制台注册
├── /forgot-password
├── /reset-password/...
├── /activate
├── /install             → 首次安装初始化
├── /init
├── /oauth-callback
└── /account/...         → 账户设置
```

---

## 根页面

| URL | 文件 | 说明 |
|---|---|---|
| `/` | `app/page.tsx` | 显示 Loading，点击跳转 `/apps` |
| `/install` | `app/install/page.tsx` | 首次部署初始化向导 |
| `/init` | `app/init/page.tsx` | 系统初始化 |
| `/oauth-callback` | `app/oauth-callback/page.tsx` | OAuth 第三方登录回调处理 |

---

## 认证相关

### 控制台账号

| URL | 说明 |
|---|---|
| `/signin` | 登录页（邮箱+密码 / SSO） |
| `/signin/check-code` | 邮箱验证码确认 |
| `/signin/invite-settings` | 邀请注册补充信息 |
| `/signup` | 注册页 |
| `/signup/check-code` | 注册验证码确认 |
| `/signup/set-password` | 设置密码 |
| `/forgot-password` | 忘记密码入口 |
| `/reset-password` | 重置密码 |
| `/reset-password/check-code` | 重置验证码确认 |
| `/reset-password/set-password` | 设置新密码 |
| `/activate` | 邮件邀请激活账号 |

---

## (commonLayout) — 主控制台

**Layout**：`app/(commonLayout)/layout.tsx`

包含：顶部导航栏（Header）、AppContextProvider、ProviderContextProvider、ModalContextProvider、登录态守卫（RoleRouteGuard）。

### 应用列表

| URL | 说明 |
|---|---|
| `/apps` | 应用列表主页 |

### 应用详情 `(appDetailLayout)`

嵌套 Layout：`app/(commonLayout)/app/(appDetailLayout)/[appId]/layout.tsx`

| URL | 说明 |
|---|---|
| `/app/[appId]/overview` | 应用概览（流量、API Key、访问链接） |
| `/app/[appId]/configuration` | 应用配置（Prompt、模型、变量） |
| `/app/[appId]/workflow` | 工作流编辑器 |
| `/app/[appId]/develop` | API 开发文档 |
| `/app/[appId]/logs` | 对话/运行日志 |
| `/app/[appId]/annotations` | 标注管理 |

### 知识库

嵌套 Layout：`app/(commonLayout)/datasets/(datasetDetailLayout)/[datasetId]/layout.tsx`

| URL | 说明 |
|---|---|
| `/datasets` | 知识库列表 |
| `/datasets/create` | 新建知识库 |
| `/datasets/create-from-pipeline` | 从 Pipeline 创建知识库 |
| `/datasets/connect` | 连接外部知识库 |
| `/datasets/[datasetId]/documents` | 文档列表 |
| `/datasets/[datasetId]/documents/create` | 上传文档 |
| `/datasets/[datasetId]/documents/create-from-pipeline` | 从 Pipeline 添加文档 |
| `/datasets/[datasetId]/documents/[documentId]` | 文档详情（分段列表） |
| `/datasets/[datasetId]/documents/[documentId]/settings` | 文档设置 |
| `/datasets/[datasetId]/hitTesting` | 召回测试 |
| `/datasets/[datasetId]/settings` | 知识库设置 |
| `/datasets/[datasetId]/api` | 知识库 API 文档 |
| `/datasets/[datasetId]/pipeline` | RAG Pipeline 配置 |

### 探索 & 插件 & 工具

| URL | 说明 |
|---|---|
| `/explore/apps` | 探索应用市场 |
| `/explore/installed/[appId]` | 已安装应用详情 |
| `/plugins` | 插件管理页 |
| `/tools` | 工具列表页 |

### 其他

| URL | 说明 |
|---|---|
| `/education-apply` | 教育计划申请页 |

---

## (shareLayout) — 公开分享页

**Layout**：`app/(shareLayout)/layout.tsx`

无控制台导航栏，包含 WebAppStoreProvider，通过 URL 中的 `[token]` 鉴权，供最终用户访问已发布的应用。

| URL | 说明 |
|---|---|
| `/chat/[token]` | 对话型应用分享页 |
| `/chatbot/[token]` | Chatbot 嵌入页 |
| `/completion/[token]` | 文本生成型应用分享页 |
| `/workflow/[token]` | 工作流应用分享页 |
| `/webapp-signin` | WebApp 访客登录（密码保护的应用） |
| `/webapp-signin/check-code` | WebApp 登录验证码确认 |
| `/webapp-reset-password` | WebApp 密码重置 |
| `/webapp-reset-password/check-code` | WebApp 重置验证码确认 |
| `/webapp-reset-password/set-password` | WebApp 设置新密码 |

---

## (humanInputLayout) — 工作流人工输入

| URL | 说明 |
|---|---|
| `/form/[token]` | 工作流节点中的"人工输入"表单页，Token 标识具体的等待节点 |

---

## account — 账户设置

| URL | 说明 |
|---|---|
| `/account` | 账户设置页（个人信息、语言、密码等） |
| `/account/oauth/authorize` | OAuth 应用授权页（第三方应用申请访问权限） |

---

## Layout 嵌套关系

```
app/layout.tsx                          # 根 Layout（HTML/body、全局 Provider）
│
├── app/(commonLayout)/layout.tsx       # 控制台 Layout（Header + Auth Guard）
│   ├── app/(commonLayout)/app/
│   │   └── (appDetailLayout)/layout.tsx  # 应用详情侧边栏 + Tab 导航
│   └── app/(commonLayout)/datasets/
│       └── (datasetDetailLayout)/layout.tsx  # 知识库详情侧边栏 + Tab 导航
│
├── app/(shareLayout)/layout.tsx        # 分享页 Layout（WebAppStoreProvider）
│   └── (webapp-signin)/layout.tsx      # WebApp 登录嵌套 Layout
│
├── app/(humanInputLayout)/             # 人工输入 Layout
│
├── app/signin/layout.tsx               # 登录页 Layout
├── app/signup/layout.tsx               # 注册页 Layout
├── app/reset-password/layout.tsx       # 重置密码 Layout
│
└── app/account/
    ├── (commonLayout)/layout.tsx       # 账户设置 Layout（带 Header）
    └── oauth/authorize/layout.tsx      # OAuth 授权 Layout
```

---

## 关键设计说明

### Route Group 的作用
`(commonLayout)`、`(shareLayout)`、`(humanInputLayout)` 等括号目录让不同模块共享各自的 Layout，而不污染 URL 结构。例如 `/apps` 和 `/datasets` 都使用同一个控制台 Layout，但 URL 里没有 `commonLayout` 这段。

### Token 鉴权路由
`(shareLayout)` 下的路由通过 URL 中的 `[token]` 参数鉴权，不依赖 session，支持直接分享链接给未登录用户访问已发布的应用。

### 双重登录系统
- `/signin` — 控制台账号登录（开发者/管理员）
- `/webapp-signin` — WebApp 访客登录（最终用户，访问设了密码保护的分享应用）
