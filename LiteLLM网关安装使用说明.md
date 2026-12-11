# LiteLLM 网关：安装 · 配置 · 使用

> 作用：在本机 **SGLang + LMCache** 前面加一层 OpenAI 兼容网关（模型别名、鉴权、Admin UI、虚拟 Key）  
> 更新时间：2026-12-11  
> 版本：`litellm`（proxy + extra_proxy）  
> 安装目录：`/opt/litellm`  
> 上游推理：SGLang `127.0.0.1:30000` · 模型 `/root/models/Qwen2.5-3B-Instruct-AWQ`

---

## 1. 架构与端口

```text
客户端 / OpenAI SDK / curl
        │  Bearer sk-local-litellm
        ▼
   LiteLLM :4000          ← 对外统一入口 + Admin UI /ui
        │
   litellm-db :5433       ← Postgres（Keys / Spend / UI 必需）
        │
        ▼ 转发 OpenAI 兼容请求
   SGLang  :30000
        │
        ▼
   LMCache :5556 / metrics :8081
```

| 端口 | 服务 | 说明 |
|------|------|------|
| **4000** | LiteLLM | 监听 `0.0.0.0:4000`；局域网 UI：`http://192.168.22.24:4000/ui` |
| **5433** | Postgres（`litellm-db`） | Admin UI / 虚拟 Key / Spend |
| 30000 | SGLang | 上游推理，一般只本机访问 |
| 5556 / 8081 | LMCache | KV 缓存与指标 |

**启动顺序（必须）：** `litellm-db` → LMCache → SGLang → LiteLLM

---

## 2. 目录与文件

| 路径 | 作用 |
|------|------|
| `/opt/litellm/` | LiteLLM 根目录与 venv |
| `/opt/litellm/config.yaml` | 模型路由、master_key、database_url、callbacks |
| `/opt/litellm/cache_salt_callback.py` | 按虚拟 Key 强制注入 `cache_salt` |
| `/opt/litellm/start-server.sh` | 只启动 LiteLLM（去代理、补 Prisma） |
| `/opt/litellm/start-stack.sh` | 一键：db → LMCache → SGLang → LiteLLM |
| `/opt/llm-cache/` | LMCache 与 `lmcache.yaml` |
| `/root/sglang-env/start-server.sh` | SGLang 启动脚本 |
| `/tmp/litellm-server.log` | LiteLLM 日志 |
| Docker 卷 `litellm-pgdata` | Postgres 数据持久化 |

---

## 3. 安装

### 3.1 依赖

- Python 3.12（`uv` 管理 venv）
- Docker（跑 `litellm-db`）
- 上游已装好：SGLang + LMCache（见相关文档）

### 3.2 安装 LiteLLM（含 Admin UI 依赖）

```bash
mkdir -p /opt/litellm && cd /opt/litellm
uv venv .venv --python 3.12
uv pip install --python .venv/bin/python 'litellm[proxy]' 'litellm[extra_proxy]'
```

- `litellm[proxy]`：代理服务本身  
- `litellm[extra_proxy]`：Prisma / Admin UI 连库所需  

### 3.3 创建 Postgres（Admin UI 必需）

没有数据库时，UI 会显示 **`Not connected to DB!`**，且无法管理虚拟 Key。

```bash
docker run -d --name litellm-db \
  --restart unless-stopped \
  -e POSTGRES_USER=litellm \
  -e POSTGRES_PASSWORD=litellm_local \
  -e POSTGRES_DB=litellm \
  -p 127.0.0.1:5433:5432 \
  -v litellm-pgdata:/var/lib/postgresql/data \
  postgres:16-alpine

# 已有容器时
docker start litellm-db
docker exec litellm-db pg_isready -U litellm -d litellm
```

连接串（本机）：

```text
postgresql://litellm:litellm_local@127.0.0.1:5433/litellm
```

### 3.4 生成 Prisma Client（首次或升级后）

```bash
cd /opt/litellm
source .venv/bin/activate
export DATABASE_URL='postgresql://litellm:litellm_local@127.0.0.1:5433/litellm'
prisma generate --schema .venv/lib/python3.12/site-packages/litellm/proxy/schema.prisma
```

`start-server.sh` 在 client 缺失时会尝试自动 `prisma generate`；手动执行更稳妥。首次连库时 LiteLLM 会自动 `migrate deploy`。

---

## 4. 配置说明（`config.yaml`）

当前关键配置摘要：

```yaml
model_list:
  - model_name: qwen2.5-3b          # 推荐客户端使用的别名
    litellm_params:
      model: openai//root/models/Qwen2.5-3B-Instruct-AWQ
      api_base: http://127.0.0.1:30000/v1
      api_key: none
      timeout: 300
      drop_params: true

  - model_name: /root/models/Qwen2.5-3B-Instruct-AWQ  # 与上游 id 一致，可透传
    litellm_params:
      model: openai//root/models/Qwen2.5-3B-Instruct-AWQ
      api_base: http://127.0.0.1:30000/v1
      api_key: none
      timeout: 300
      drop_params: true

litellm_settings:
  drop_params: true
  request_timeout: 300
  set_verbose: false

general_settings:
  master_key: sk-local-litellm
  database_url: postgresql://litellm:litellm_local@127.0.0.1:5433/litellm
  disable_spend_logs: true
```

### 4.1 关键项

| 项 | 含义 |
|----|------|
| `model_name` | 对外暴露的模型名；客户端填这个 |
| `model: openai/...` | 走 OpenAI 兼容上游；路径型 id 写成 `openai//root/...` 以保留前导 `/` |
| `api_base` | SGLang 的 `/v1` 根 |
| `api_key: none` | 本机上游无鉴权 |
| `drop_params` | 丢掉上游不认识的 OpenAI 扩展字段，减少 400 |
| `master_key` | 管理密钥；API Bearer 与 UI 登录密码都是它 |
| `database_url` | Admin UI / Keys 数据库 |
| `disable_spend_logs` | 本机关闭远程 spend 追踪 |

### 4.2 环境变量（启动脚本）

| 变量 | 默认 | 作用 |
|------|------|------|
| `LITELLM_MASTER_KEY` | `sk-local-litellm` | 可覆盖 config 中的 master key |
| `DATABASE_URL` | 指向 `127.0.0.1:5433/litellm` | Prisma / 连库 |
| 代理相关 | 脚本内 `unset` + `NO_PROXY=*` | 禁止走 mihomo，否则本机健康检查易 502 |

### 4.3 改配置后

```bash
pkill -f 'litellm --config' || true
nohup /opt/litellm/start-server.sh > /tmp/litellm-server.log 2>&1 &
```

---

## 5. 启动与停止

### 5.1 一键整栈（推荐）

```bash
/opt/litellm/start-stack.sh
```

脚本会检查并按需启动：`litellm-db` → LMCache → SGLang → LiteLLM。

### 5.2 分步

```bash
# 0) DB
docker start litellm-db

# 1) LMCache
nohup /opt/llm-cache/start-server.sh > /tmp/lmcache-server.log 2>&1 &

# 2) SGLang（等 /v1/models 返回 200，再稍等 warmup）
nohup /root/sglang-env/start-server.sh > /tmp/sglang-server.log 2>&1 &

# 3) LiteLLM
nohup /opt/litellm/start-server.sh > /tmp/litellm-server.log 2>&1 &
```

### 5.3 停止

```bash
pkill -f 'litellm --config' || true
pkill -f 'sglang serve' || true
pkill -f 'lmcache server' || true
rm -f /dev/shm/lmcache_fd_5556.sock
# 可选：停库（一般可常开）
# docker stop litellm-db
```

### 5.4 健康检查

```bash
# 端口
ss -lntp | grep -E '4000|5433|30000|5556|8081'

# LiteLLM 模型列表
curl --noproxy '*' -sS http://127.0.0.1:4000/v1/models \
  -H "Authorization: Bearer sk-local-litellm"

# DB 是否真正可用（应返回 JSON，而不是 Not connected）
curl --noproxy '*' -sS 'http://127.0.0.1:4000/user/list?page=1&page_size=5' \
  -H "Authorization: Bearer sk-local-litellm"
```

---

## 6. 使用

### 6.1 Admin UI

- 地址：`http://127.0.0.1:4000/ui`
- 登录密码 / API Key：**`sk-local-litellm`**（即 `master_key`，无单独用户名密码）
- 用途：查看模型、创建虚拟 Key、团队/用户、Spend 等  
- 前提：`litellm-db` 已启动且 `database_url` 正确

### 6.2 curl

```bash
# 列模型
curl --noproxy '*' -sS http://127.0.0.1:4000/v1/models \
  -H "Authorization: Bearer sk-local-litellm"

# Chat（需 SGLang 已就绪）
curl --noproxy '*' -sS http://127.0.0.1:4000/v1/chat/completions \
  -H "Authorization: Bearer sk-local-litellm" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen2.5-3b",
    "messages": [{"role": "user", "content": "你好，用一句话介绍自己"}],
    "max_tokens": 128
  }'
```

### 6.3 OpenAI Python SDK

```python
from openai import OpenAI

client = OpenAI(
    base_url="http://127.0.0.1:4000/v1",
    api_key="sk-local-litellm",
)

r = client.chat.completions.create(
    model="qwen2.5-3b",
    messages=[{"role": "user", "content": "你好"}],
)
print(r.choices[0].message.content)
```

### 6.4 推荐客户端参数

| 参数 | 值 |
|------|-----|
| Base URL | `http://127.0.0.1:4000/v1` |
| API Key | 虚拟 Key（或 master `sk-local-litellm`） |
| Model | `qwen2.5-3b` |

### 6.5 多租户 `cache_salt`（网关强制注入 · fail-closed）

双层隔离：**Team / Virtual Key = 控制面**；**`cache_salt` = 数据面 KV 命名空间**。两者独立，统一管理。

客户端**不要**自己带 `cache_salt`（会被丢弃并覆盖）。  
钩子：`/opt/litellm/cache_salt_callback.py`（`litellm_settings.callbacks`）

**解析规则（fail-closed）：**

1. Key 或 Team 的 `metadata.cache_salt`（推荐：平台生成的不透明值）  
2. 否则 Key/Team 的 `metadata.tenant_id` → 稳定派生 `tnt_<sha256前24位>`  
3. **都没有 → 拒绝请求**（不回退公共 / master / key_alias salt）

生成不透明 salt：

```bash
/opt/litellm/gen_cache_salt.sh
# 例：tnt_a1b2c3d4e5f6...
```

**创建带租户的虚拟 Key：**

```bash
SALT=$(/opt/litellm/gen_cache_salt.sh)

# 推荐：显式不透明 cache_salt + tenant_id
curl --noproxy '*' -sS http://127.0.0.1:4000/key/generate \
  -H "Authorization: Bearer sk-local-litellm" \
  -H "Content-Type: application/json" \
  -d "{
    \"key_alias\": \"acme-prod-app\",
    \"models\": [\"qwen2.5-3b\"],
    \"metadata\": {\"tenant_id\": \"acme\", \"cache_salt\": \"$SALT\", \"environment\": \"prod\"}
  }"

# 也可只写 tenant_id（网关派生不透明 salt；同 tenant_id 的 Key 共享命名空间）
curl --noproxy '*' -sS http://127.0.0.1:4000/key/generate \
  -H "Authorization: Bearer sk-local-litellm" \
  -H "Content-Type: application/json" \
  -d '{
    "key_alias": "beta-prod-app",
    "models": ["qwen2.5-3b"],
    "metadata": {"tenant_id": "beta"}
  }'
```

Admin UI：创建 Key 时 metadata 至少填 `cache_salt` 或 `tenant_id`。  
用 master key 直接 chat 且无 metadata 会被拒绝——请发带租户 metadata 的虚拟 Key。

**隔离验收脚本（需 LMCache + SGLang + LiteLLM 已起）：**

```bash
unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY all_proxy
export no_proxy='*' NO_PROXY='*'
/opt/litellm/.venv/bin/python /opt/litellm/test_cache_salt_isolation.py
```

覆盖：fail-closed、同 salt 共享命中、跨租户同 prompt 不命中、流式、并发、Key 撤销。

---

## 7. 常见问题

| 现象 | 原因 / 处理 |
|------|-------------|
| UI：`Not connected to DB!` | 未起 `litellm-db`，或未配 `database_url`，或未装 `litellm[extra_proxy]` / 未 `prisma generate` |
| 启动日志：`prisma CLI is neither on PATH` | `uv pip install 'litellm[extra_proxy]'` |
| 启动失败：`Client hasn't been generated` | 执行第 3.4 节 `prisma generate` |
| curl / SDK 502、连不上 | 本机流量被代理劫持 → 用 `curl --noproxy '*'`；确认启动脚本已 unset 代理 |
| Chat 失败但 `/models` 正常 | LiteLLM 只是网关；检查 SGLang `:30000` 是否在跑 |
| 首次请求很慢 | SGLang / Triton 预热；整栈起来后多等十几秒再压测 |
| 改 `master_key` 后进不去 UI | 用新 key 登录；旧虚拟 Key 策略按业务自行轮换 |

---

## 8. 安全与运维建议

1. 当前绑定 `127.0.0.1`，仅本机访问；对外暴露前务必改强 `master_key` / `POSTGRES_PASSWORD`，并评估防火墙。  
2. 多租户：发虚拟 Key 并在 metadata 写 `tenant_id` / `cache_salt`；网关会强制注入（见 6.5，以及租户分析文档）。  
3. LiteLLM **不提供算力**，GPU 与显存仍在 SGLang；停推理服务时先停依赖它的客户端流量。  
4. 日志：`/tmp/litellm-server.log`、`/tmp/sglang-server.log`、`/tmp/lmcache-server.log`；库日志：`docker logs litellm-db`。

---

## 9. 相关文档

- `LMCache与SGLang安装使用说明.md` — 上游推理与缓存安装  
- `SGLang-LMCache租户隔离分析.md` — 多用户 / `cache_salt` / 多 GPU  
- `LiteLLM-cache_salt租户KV隔离设计与测试.md` — 本次改造背景、设计、实现、验收与性能  

---

## 10. 快速对照卡

```text
UI:      http://192.168.22.24:4000/ui   (亦支持 /ui/lens/)
API:     http://192.168.22.24:4000/v1
Model:   qwen2.5-3b
Key:     sk-local-litellm
Listen:  0.0.0.0:4000  (LITELLM_HOST / PROXY_BASE_URL 可改)
DB:      docker start litellm-db   # 127.0.0.1:5433
Stack:   /opt/litellm/start-stack.sh
Config:  /opt/litellm/config.yaml
```
