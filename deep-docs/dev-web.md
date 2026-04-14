# Web 端本地开发调试

## 前置条件

docker compose 已启动（提供后端 API）：

```bash
cd docker
docker compose up -d
```

## 第一步：安装依赖

```bash
cd web
pnpm install
```

## 第二步：配置环境变量

```bash
cp .env.example .env.local
```

`.env.local` 中前端请求默认打到 `localhost:5001`，由 Hono 代理转发到 nginx。
需要手动设置代理转发目标（docker compose 的 api 未暴露 5001 端口，只能走 nginx:80）：

```bash
# 找到这两行，填入本地 nginx 地址
HONO_CONSOLE_API_PROXY_TARGET=http://localhost:80
HONO_PUBLIC_API_PROXY_TARGET=http://localhost:80
```

## 第三步：启动 Hono 代理

另开一个终端：

```bash
pnpm dev:proxy
```

看到 `[dev-hono-proxy] listening on http://127.0.0.1:5001` 表示代理已就绪。

## 第四步：启动开发服务器

```bash
pnpm dev
```

访问 `http://localhost:3000`，前端热更新生效。

## 开发模式架构

```
浏览器 → Next.js dev server :3000（热更新）
               ↓ API 请求 localhost:5001
         Hono 代理（pnpm dev:proxy）
               ↓
         docker compose nginx :80
               ↓
         api 容器 / worker / postgres / redis / weaviate ...
```

## 其他常用命令

```bash
# 类型检查
pnpm type-check:tsgo

# Lint 自动修复
pnpm lint:fix

# 运行测试
pnpm test

# 启动 Storybook（组件开发）
pnpm storybook        # 访问 http://localhost:6006

# 检测死代码/未使用依赖
pnpm knip
```
