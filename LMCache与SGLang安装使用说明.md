# LMCache + SGLang 安装配置与使用说明

> 机器：`maotuan-ASUS-TUF-Gaming-A15`（RTX 3050 Laptop **4GB**）  
> 更新时间：2026-12-11  
> 已验证版本：`lmcache 0.5.9`、`sglang 1.0.0`、`torch 2.14.1+cu130`（SGLang 侧）  
> 模型：`/root/models/Qwen2.5-3B-Instruct-AWQ`

---

## 0. 一句话原则

**LMCache 和 SGLang 各只跑一份。**  
启动前先查端口；重复启动会导致端口占用 / sock 冲突 / GPU OOM。

```bash
ss -lntp | grep -E '30000|5556|8081'
nvidia-smi
```

- 若端口已在听且 `/v1/models` 返回 200 → **直接用，不要再启动**
- 本机 `8080` 被 `headscale` 占用 → LMCache HTTP 用 **8081**
- 本机有 `http_proxy=127.0.0.1:7897`（mihomo）→ 访问本机服务必须去代理

---

## 一、架构与目录

```text
客户端 (curl --noproxy '*')
        │
        ▼
   LiteLLM :4000          ← 对外入口（见 LiteLLM网关安装使用说明.md）
        │
        ▼
   SGLang :30000
        │  MP (gRPC)
        ▼
 LMCache server :5556
        │
        └─ HTTP /metrics :8081
           FD channel: /dev/shm/lmcache_fd_5556.sock
```

> 整栈一键启动：`/opt/litellm/start-stack.sh`（LMCache → SGLang → LiteLLM）

| 路径 | 作用 |
|------|------|
| `/opt/llm-cache/` | LMCache 工作目录 |
| `/opt/llm-cache/.venv/` | LMCache 虚拟环境 |
| `/opt/llm-cache/lmcache.yaml` | SGLang 连接用的 MP 配置 |
| `/opt/llm-cache/start-server.sh` | 启动 LMCache |
| `/root/sglang-env/.venv/` | SGLang 虚拟环境（需同时安装 `lmcache` 客户端） |
| `/root/sglang-env/start-server.sh` | 启动 SGLang（已处理 PATH / 去代理） |
| `/root/models/Qwen2.5-3B-Instruct-AWQ` | 示例模型 |
| `/tmp/lmcache-server.log` | LMCache 后台日志（建议） |
| `/tmp/sglang-server.log` | SGLang 后台日志（建议） |

---

## 二、安装

### 1. 系统依赖

```bash
apt-get install -y ninja-build   # awq_marlin JIT 需要 ninja
# 本机用 uv 管理 Python 包
```

### 2. 安装 LMCache（`/opt/llm-cache`）

```bash
mkdir -p /opt/llm-cache && cd /opt/llm-cache
uv venv .venv --python 3.12
source .venv/bin/activate
uv pip install -U 'lmcache>=0.5.9' torch --python .venv/bin/python
```

已有环境时升级：

```bash
uv pip install -U 'lmcache>=0.5.9' --python /opt/llm-cache/.venv/bin/python
```

> **注意：** `lmcache 0.4.x` 在本机 cu13 Torch 上会报 `libcudart.so.12` / ABI 不匹配，请用 **≥0.5.9**。

### 3. 安装 SGLang，并在同一环境装 LMCache 客户端

```bash
# SGLang 环境（若已存在可跳过）
mkdir -p /root/sglang-env && cd /root/sglang-env
# ... 按你现有方式安装 sglang ...

# 关键：SGLang 进程也要能 import lmcache
uv pip install -U 'lmcache>=0.5.9' --python /root/sglang-env/.venv/bin/python

# 验证
/root/sglang-env/.venv/bin/python -c \
  "from lmcache.integration.sglang.unified_lmcache_mp_connector import UnifiedLMCacheMPConnector; print('OK')"
```

若缺此步，启动会报：`ModuleNotFoundError: No module named 'lmcache'`。

---

## 三、配置

### 1. `/opt/llm-cache/lmcache.yaml`

```yaml
# SGLang 连接独立 lmcache server（MP 模式必填）
mp_host: 127.0.0.1
mp_port: 5556
chunk_size: 256
local_cpu: true
max_local_cpu_size: 4.0
```

> 仅有 `chunk_size/local_cpu` 不够；SGLang 1.0 需要 `mp_host` / `mp_port`。

### 2. `/opt/llm-cache/start-server.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /opt/llm-cache
source .venv/bin/activate
export LD_LIBRARY_PATH="/opt/llm-cache/.venv/lib/python3.12/site-packages/torch/lib:$(echo /opt/llm-cache/.venv/lib/python3.12/site-packages/nvidia/*/lib | tr ' ' ':'):${LD_LIBRARY_PATH:-}"
exec lmcache server \
  --host 127.0.0.1 --port 5556 \
  --http-host 127.0.0.1 --http-port 8081 \
  --l1-size-gb 4 --eviction-policy LRU \
  "$@"
```

```bash
chmod +x /opt/llm-cache/start-server.sh
```

### 3. `/root/sglang-env/start-server.sh`

```bash
#!/usr/bin/env bash
set -euo pipefail
cd /root/sglang-env
source .venv/bin/activate
export PATH="/root/sglang-env/.venv/bin:${PATH}"
export LD_LIBRARY_PATH="/root/sglang-env/.venv/lib/python3.12/site-packages/torch/lib:$(echo /root/sglang-env/.venv/lib/python3.12/site-packages/nvidia/*/lib | tr ' ' ':'):${LD_LIBRARY_PATH:-}"
export CUDA_HOME="${CUDA_HOME:-/root/sglang-env/.venv/lib/python3.12/site-packages/nvidia/cu13}"

# 关键：禁止本地 warmup / 健康检查走 mihomo 代理，否则会 502 后自杀
unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY all_proxy no_proxy NO_PROXY
export no_proxy='*'
export NO_PROXY='*'

exec sglang serve \
  --model-path /root/models/Qwen2.5-3B-Instruct-AWQ \
  --quantization awq_marlin \
  --attention-backend triton \
  --context-length 2048 \
  --mem-fraction-static 0.65 \
  --cuda-graph-backend-decode disabled \
  --cuda-graph-backend-prefill disabled \
  --sampling-backend pytorch \
  --enable-lmcache \
  --lmcache-config-file /opt/llm-cache/lmcache.yaml \
  --host 127.0.0.1 --port 30000 \
  "$@"
```

```bash
chmod +x /root/sglang-env/start-server.sh
```

关键参数说明：

| 参数 | 作用 |
|------|------|
| `--enable-lmcache` | 启用 LMCache 树缓存 |
| `--lmcache-config-file` | 指向上面的 yaml |
| `--sampling-backend pytorch` | 避开 FlashInfer sampling JIT（nvcc 13.5 vs runtime 13.0） |
| `--mem-fraction-static 0.65` | 4GB 卡保守取值 |
| cuda-graph `disabled` | 降低显存与编译压力 |

---

## 四、使用（启动 / 停止 / 验证）

### 1. 开机后标准启动（顺序固定）

```bash
# 0) 先看是否已在跑
ss -lntp | grep -E '30000|5556|8081' || true

# 1) LMCache
nohup /opt/llm-cache/start-server.sh > /tmp/lmcache-server.log 2>&1 &
sleep 5
ss -lntp | grep -E '5556|8081'
curl --noproxy '*' -sS -o /dev/null -w "lm:%{http_code}\n" http://127.0.0.1:8081/metrics

# 2) SGLang
nohup /root/sglang-env/start-server.sh > /tmp/sglang-server.log 2>&1 &

# 等模型就绪（约 40–90s）
for i in $(seq 1 60); do
  code=$(curl --noproxy '*' -sS -m 2 -o /dev/null -w '%{http_code}' http://127.0.0.1:30000/v1/models || echo 000)
  [ "$code" = "200" ] && echo READY && break
  sleep 2
done
```

> 这两个服务**没有做成 systemd**，关机/重启后需手工再启。

### 2. 干净重启（必须先停再起）

```bash
pkill -f 'sglang serve' || true
pkill -f 'lmcache server' || true
rm -f /dev/shm/lmcache_fd_5556.sock
sleep 2
nvidia-smi   # 确认显存已释放

nohup /opt/llm-cache/start-server.sh > /tmp/lmcache-server.log 2>&1 &
sleep 5
nohup /root/sglang-env/start-server.sh > /tmp/sglang-server.log 2>&1 &
```

### 3. 接口验证

```bash
# 模型列表
curl --noproxy '*' -sS http://127.0.0.1:30000/v1/models

# Chat
curl --noproxy '*' -sS -X POST http://127.0.0.1:30000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "/root/models/Qwen2.5-3B-Instruct-AWQ",
    "messages": [{"role": "user", "content": "你好，请用一句话介绍自己"}],
    "max_tokens": 128,
    "stream": false
  }'

# LMCache 指标（看 L1 / hit）
curl --noproxy '*' -sS http://127.0.0.1:8081/metrics | grep -E 'l1_memory_usage|lookup_hit'
```

成功标志示例：

- `/v1/models` → **200**
- chat → **200**，有 assistant 文本
- 日志含：`UnifiedLMCacheMPConnector initialized succeed`
- 长前缀二次请求日志可出现较大 `#cached-token`
- metrics 中 `lmcache_mp_l1_memory_usage_bytes` > 0、`lookup_hit_*` 有计数

### 4. 日常运维命令

```bash
pgrep -af 'lmcache server|sglang serve'
ss -lntp | grep -E '30000|5556|8081'
nvidia-smi
tail -f /tmp/sglang-server.log
tail -f /tmp/lmcache-server.log
```

---

## 五、常见故障速查

### 1. 重复启动 LMCache

**现象：**

- `another process serves the fd channel /dev/shm/lmcache_fd_5556.sock`
- `Failed to bind to address 127.0.0.1:5556`

**处理：** 不要再启。要用新实例就先 `pkill -f 'lmcache server'` 并删除 sock，再启动。

### 2. 重复启动 SGLang → CUDA OOM

**现象：**

- `Tried to allocate 20.00 MiB ... Process XXX has 2.56 GiB memory in use`
- `avail mem=0.84 GB` 之类异常偏低

**处理：** 4GB 卡只能跑一份。先停旧 SGLang，等 `nvidia-smi` 显存下来再启。

### 3. 代理导致 502 / SGLang 自杀

**现象：**

- curl 空 body + 502
- 或日志：`Initialization failed. warmup error ... Response [502]` 后进程退出

**处理：**

- 客户端：`curl --noproxy '*'`
- 服务端：必须用含 `unset http_proxy ...` 的 `start-server.sh`

### 4. `ModuleNotFoundError: lmcache`

LMCache 只装在 `/opt/llm-cache` 不够，还要装进 `/root/sglang-env`。

### 5. `FileNotFoundError: ninja`

```bash
apt-get install -y ninja-build
```

并用 `start-server.sh`（保证 `PATH` 含 venv）。

### 6. FlashInfer sampling 崩溃

日志含 `CUDA compiler and CUDA toolkit headers are incompatible`。  
保持 `--sampling-backend pytorch`（启动脚本已写死）。

### 7. 旧 lmcache 0.4.x 与 cu13 不兼容

升级到 ≥0.5.9，勿用 `libcudart.so.13` 伪装成 `.12`。

---

## 六、最小检查清单

- [ ] `ninja-build` 已装  
- [ ] `/opt/llm-cache`：`lmcache ≥ 0.5.9`  
- [ ] `/root/sglang-env`：也能 `import` LMCache sglang connector  
- [ ] `lmcache.yaml` 含 `mp_host` / `mp_port`  
- [ ] HTTP 用 **8081**（避开 headscale 的 8080）  
- [ ] 启动脚本已去代理、带 `pytorch` sampling  
- [ ] 启动前查端口，避免双开  
- [ ] 客户端用 `curl --noproxy '*'`  
- [ ] 重启机器后按「先 LMCache → 再 SGLang」手工拉起  

---

## 七、参考

- LMCache：https://docs.lmcache.ai  
- 配置项：https://docs.lmcache.ai/api_reference/configurations.html  
- SGLang 内置说明：  
  `/root/sglang-env/.venv/lib/python3.12/site-packages/sglang/srt/mem_cache/storage/lmcache/README.md`  
- 官方示例 yaml：  
  `.../lmcache/example_config_mp.yaml`
