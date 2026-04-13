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

默认配置已指向本地后端，无需修改：

```
NEXT_PUBLIC_API_PREFIX=http://localhost/console/api
NEXT_PUBLIC_PUBLIC_API_PREFIX=http://localhost/api
```

> 后端走 nginx（:80），如果 docker compose 的 api 直接暴露了 5001 端口也可以用 `http://localhost:5001/console/api`。

## 第三步：启动开发服务器

```bash
pnpm dev
```

访问 `http://localhost:3000`，前端热更新生效。

## 开发模式架构

```
代码编辑 → Next.js dev server :3000（热更新）
               ↓
         docker compose nginx :80
               ↓
         api :5001 / worker / postgres / redis / weaviate ...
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
