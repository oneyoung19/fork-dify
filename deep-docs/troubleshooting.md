# 常见问题排查

## 问题一：PrivkeyNotFoundError — 本地 Flask 找不到 RSA 私钥

### 错误日志

```
File "api/core/provider_manager.py", line 886, in _get_and_decrypt_credentials
    self.decoding_rsa_key, self.decoding_cipher_rsa = encrypter.get_decrypt_decoding(tenant_id)
File "api/core/helper/encrypter.py", line 40, in get_decrypt_decoding
    return rsa.get_decrypt_decoding(tenant_id)
File "api/libs/rsa.py", line 58, in get_decrypt_decoding
    raise PrivkeyNotFoundError(f"Private key not found, tenant_id: {tenant_id}")
```

触发时机：访问任何需要解密 Provider 凭证的接口（如知识库列表、模型配置等）。

### 根本原因

Dify 为每个 tenant 生成一对 RSA 密钥，私钥存储在 `OPENDAL_FS_ROOT`（默认 `api/storage/`）下的 `privkeys/{tenant_id}/private.pem`。

错误的初始化流程：

```
docker compose up -d         ← 启了完整 docker compose（含 api 容器）
访问 /install 走 setup       ← tenant 由 api 容器创建，私钥写入 docker/volumes/app/storage/
之后切换到本地 Flask          ← Flask 找 api/storage/privkeys/，目录为空 → 报错
```

正确的本地开发流程（README 设计意图）：

```
./dev/start-docker-compose   ← 只启 middleware（postgres/redis/weaviate 等）
./dev/start-api              ← 本地 Flask 跑 migration 后启动
访问 /install 走 setup       ← tenant 由本地 Flask 创建，私钥写入 api/storage/
```

### 解决方案

#### 方案一：重置（推荐，干净）

清掉旧数据，重新按正确流程初始化。

**注意**：`docker compose down -v` 只删除 named volume，对 bind mount 目录（`./volumes/`）无效，数据仍留在宿主机磁盘上。必须手动删除目录。

```bash
cd docker

# 停掉容器
docker compose --env-file middleware.env -f docker-compose.middleware.yaml -p dify down

# 手动删除 bind mount 数据目录（这才是真正清除数据）
rm -rf volumes/db/data
rm -rf volumes/app/storage
rm -rf volumes/weaviate
rm -rf volumes/redis/data

# 重新只启 middleware
docker compose --env-file middleware.env -f docker-compose.middleware.yaml -p dify up -d

# 本地启 Flask（自动跑 migration）
cd ..
./dev/start-api

# 访问 http://localhost:3000/install 重新走一遍 setup
# setup 完成后私钥写入 api/storage/，后续正常
```

#### 方案二：复制私钥（快速修复，保留现有数据）

```bash
mkdir -p api/storage
cp -r docker/volumes/app/storage/privkeys api/storage/
```

#### 方案三：重新生成密钥对（保留数据库，但已有 Provider 凭证失效）

适用于还没有配置过模型 Provider 的情况：

```bash
cd api
uv run flask shell
```

```python
from models.account import Tenant
from libs.rsa import generate_key_pair
from extensions.ext_database import db

tenant = Tenant.query.first()
new_pubkey = generate_key_pair(tenant.id)  # 私钥写入 api/storage/
tenant.encrypt_public_key = new_pubkey
db.session.commit()
```

---

## 问题二：middleware compose 启动时 Redis 端口冲突

### 错误

```
Error response from daemon: failed to set up container networking: driver failed programming
external connectivity on endpoint dify-redis-1:
Bind for 0.0.0.0:6379 failed: port is already allocated
```

### 原因

本机 6379 端口已被其他项目的 Redis 容器占用。

### 解决

修改 `docker/middleware.env`：

```
EXPOSE_REDIS_PORT=6380
```

同时在 `api/.env` 中修改：

```
REDIS_PORT=6380
```

`CELERY_BROKER_URL` 中的 `${REDIS_PORT}` 保持不变——python-dotenv 默认开启变量插值，会自动展开为 6380。只改 `REDIS_PORT` 一处即可。

然后重新启动 Redis：

```bash
cd docker
docker compose --env-file middleware.env -f docker-compose.middleware.yaml -p dify up -d redis
```
