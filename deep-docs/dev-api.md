# API 端本地开发调试

本地直接运行 Flask，只用 docker compose 跑基础设施（postgres/redis/weaviate 等），代码改动无需重新 build 镜像。

## 第一步：启动中间件

```bash
cd docker
cp middleware.env.example middleware.env
docker compose --env-file middleware.env -f docker-compose.middleware.yaml -p dify up -d
```

启动的服务：postgres、redis、weaviate、sandbox、ssrf_proxy、plugin_daemon

## 第二步：配置环境变量

```bash
cd api
cp .env.example .env
```

生成 SECRET_KEY（必填）：

```bash
echo "SECRET_KEY=$(openssl rand -base64 42)" >> .env
```

其余配置默认指向 localhost，无需修改。

**注意**：如果本机 6379 端口已被其他 Redis 占用，需在 `middleware.env` 中修改：
```
EXPOSE_REDIS_PORT=6380
```
同时在 `api/.env` 中加上：
```
REDIS_PORT=6380
```

## 第三步：数据库迁移

```bash
uv run --project api flask db upgrade
```

## 第四步：启动 API

```bash
uv run --project api flask run --host 0.0.0.0 --port 5001 --debug
```

访问 `http://localhost:5001/health` 验证是否正常。

## 第五步（可选）：启动 Celery Worker

异步任务（文档索引、workflow 执行等）需要 worker，另开终端执行：

```bash
uv run --project api celery -A app.celery worker -P gevent -c 1 \
  -Q dataset,generation,mail,ops_trace,app_deletion --loglevel INFO
```

## 开发模式架构

```
代码编辑 → flask run :5001（热更新）
               ↓
         docker compose middleware
         (postgres :5432 / redis :6379 / weaviate :8080 / sandbox :8194 ...)
```

## IDE 断点调试（VS Code）

创建 `api/.vscode/launch.json`：

```json
{
  "configurations": [
    {
      "name": "Flask API",
      "type": "debugpy",
      "request": "launch",
      "module": "flask",
      "env": {
        "FLASK_APP": "app.py",
        "FLASK_DEBUG": "1"
      },
      "args": ["run", "--host=0.0.0.0", "--port=5001", "--no-debugger"],
      "jinja": true
    }
  ]
}
```

F5 启动后即可在代码中打断点。

## 常用命令

```bash
# 格式化
make format

# Lint（含自动修复）
make lint

# 类型检查
make type-check

# 运行测试
make test TARGET_TESTS=./tests/<target>
```
