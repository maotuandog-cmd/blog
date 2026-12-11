# LiteLLM `cache_salt` 租户 KV 隔离：背景 · 设计 · 实现 · 测试

> 更新时间：2026-12-11  
> 环境：LiteLLM `:4000` → SGLang `:30000` → LMCache `:5556`  
> 模型：Qwen2.5-3B-Instruct-AWQ  
> 关联：`LiteLLM网关安装使用说明.md` · `SGLang-LMCache租户隔离分析.md`

---

## 1. 背景

本机已部署统一推理栈：

```text
客户端
  → LiteLLM（鉴权 / 虚拟 Key / 预算）
    → SGLang（推理）
      → LMCache（前缀 KV 缓存，L1 DRAM）
```

LMCache / SGLang 的前缀 KV 默认按 **token 内容** 命中。多业务、多客户共用同一 `:30000` + 同一 LMCache 时：

- 租户 A 的长 system prompt / RAG 前缀进入缓存后，租户 B 若带上相同前缀，可能直接命中 A 的 KV；
- 这不等于把原文返给 B，但在合规与隔离语境下，**跨租户复用隐状态通常不可接受**；
- LiteLLM 官方多租户模型（Team / Virtual Key / Customer）主要解决 **谁能调、花多少钱**（控制面），**不自动隔离 KV 命名空间**（数据面）。

因此需要在网关层补上「按租户强制注入缓存命名空间」的能力。

---

## 2. 目的

| 目标 | 说明 |
|------|------|
| KV 不串租户 | 不同租户即使 prompt 完全相同，也不得命中对方 LMCache / 前缀 KV |
| 客户端不可伪造 | 禁止靠请求体 / Header 指定他人 `cache_salt` |
| 与控制面解耦 | Team / Key 管授权计费；`cache_salt` 管缓存命名空间 |
| 共享算力 | 仍共用 GPU / SGLang / LMCache 进程，只隔离 namespace |
| fail-closed | Key/Team 缺少租户元数据时拒绝请求，不回退公共 salt |

非目标：不改造 SGLang / LMCache 源码；不替代 LiteLLM Team 预算与权限；不自动隔离 Postgres / 日志 / 会话等其它存储。

---

## 3. 设计

### 3.1 双层隔离

```text
┌─────────────────────────────────────────────┐
│ 控制面（LiteLLM OSS）                        │
│  Team = 租户主身份                           │
│  Virtual Key / Service Account = 应用凭证     │
│  Internal User / Customer = 人与终端用户      │
│  → 鉴权、模型权限、预算、限流、Spend          │
└──────────────────┬──────────────────────────┘
                   │ metadata.cache_salt / tenant_id
                   ▼
┌─────────────────────────────────────────────┐
│ 数据面（cache_salt_callback）                │
│  强制注入可信任 cache_salt                    │
│  覆盖并丢弃客户端自带值                       │
│  → SGLang / LMCache 独立 KV Namespace        │
└─────────────────────────────────────────────┘
                   │
                   ▼
         共享 GPU · 共享模型权重 · 不共享租户缓存命名空间
```

**原则：不要把 `cache_salt` 塞进 LiteLLM 身份模型本身。**  
Team 负责授权与计费；`cache_salt` 负责缓存命名空间——独立实现、统一管理。

### 3.2 身份与字段映射

| 业务概念 | LiteLLM / 元数据 |
|----------|------------------|
| 企业租户 | Team（开源顶层） |
| 环境（prod/staging） | 建议独立 Team，或独立 `cache_salt` |
| 应用 | Virtual Key / Service Account |
| 缓存隔离标识 | Key 或 Team `metadata.cache_salt`（推荐不透明 `tnt_…`） |
| 租户业务 ID | `metadata.tenant_id`（可派生 salt） |

### 3.3 请求数据流

```text
客户端（只带 Authorization: Bearer sk-xxx）
        │
        ▼
LiteLLM 虚拟 Key 鉴权
        │
        ▼
读取 Key / Team metadata
        │
        ▼
cache_salt_callback（async_pre_call_hook）
  1. 丢弃客户端 cache_salt / extra_body.cache_salt
  2. 解析可信任 salt；缺失则 400 拒绝
  3. 写入 data.cache_salt + extra_body.cache_salt
        │
        ▼
SGLang（认 cache_salt 字段）
        │
        ▼
LMCache build_cache_salt() → 独立 namespace
```

### 3.4 Salt 解析规则（fail-closed）

1. Key / Team `metadata.cache_salt`（平台下发的不透明值，优先）  
2. 否则 Key / Team `metadata.tenant_id` → 稳定派生 `tnt_<sha256(litellm-tenant:id)[:24]>`  
3. **都没有 → 拒绝**（不再回退 `team_id` / `key_alias` / `tenant:master` / 公共命名空间）

同 `cache_salt`（或同 `tenant_id` 派生结果）的多个 Key **共享**命名空间；不同租户 **隔离**。

---

## 4. 实现细节

### 4.1 文件

| 路径 | 作用 |
|------|------|
| `/opt/litellm/cache_salt_callback.py` | `CustomLogger.async_pre_call_hook` 注入 / 拒绝 |
| `/opt/litellm/config.yaml` | `litellm_settings.callbacks` 注册实例 |
| `/opt/litellm/gen_cache_salt.sh` | 生成 `tnt_$(openssl rand -hex 16)` |
| `/opt/litellm/test_cache_salt_isolation.py` | 隔离验收脚本 |
| `/opt/litellm/config.yaml` → `database_url` | Admin UI / 虚拟 Key 依赖 Postgres |

### 4.2 回调要点

- 仅对 `acompletion` / `completion` / text / anthropic 等对话类 `call_type` 生效；`/v1/models` 等不受影响。  
- 先 `_strip_client_salt`，再解析；解析失败返回错误字符串，由 LiteLLM 转为 **400**。  
- 同时写入顶层 `cache_salt` 与 `extra_body.cache_salt`，降低 `drop_params` 导致透传丢失的风险。  
- 日志：`cache_salt injected ...` / `cache_salt missing (fail-closed) ...`。

### 4.3 配置注册

```yaml
litellm_settings:
  callbacks:
    - cache_salt_callback.proxy_handler_instance
```

### 4.4 运维用法（摘要）

```bash
SALT=$(/opt/litellm/gen_cache_salt.sh)
curl --noproxy '*' -sS http://127.0.0.1:4000/key/generate \
  -H "Authorization: Bearer sk-local-litellm" \
  -H "Content-Type: application/json" \
  -d "{\"key_alias\":\"acme-prod-app\",\"models\":[\"qwen2.5-3b\"],\
       \"metadata\":{\"tenant_id\":\"acme\",\"cache_salt\":\"$SALT\",\"environment\":\"prod\"}}"
```

客户端只需虚拟 Key，**不要**传 `cache_salt`。

---

## 5. 测试

### 5.1 环境前提

- `litellm-db` `:5433`、LiteLLM `:4000`、SGLang `:30000`、LMCache `:5556` 已启动  
- 本机请求必须绕过代理（`curl --noproxy '*'`；测试脚本使用 `ProxyHandler({})`）

### 5.2 执行

```bash
unset http_proxy https_proxy HTTP_PROXY HTTPS_PROXY ALL_PROXY all_proxy
export no_proxy='*' NO_PROXY='*'
/opt/litellm/.venv/bin/python /opt/litellm/test_cache_salt_isolation.py
```

### 5.3 用例与结果（2026-12-11）

| # | 用例 | 结果 | 观察 |
|---|------|------|------|
| 1 | LiteLLM `/v1/models` | PASS | 200 |
| 2 | master 无 metadata → fail-closed | PASS | 400 + `cache_salt required` |
| 3 | 创建 A/B 租户 Key（不透明 salt） | PASS | — |
| 4 | A1 冷请求 | PASS | SGLang `#cached-token: 0` |
| 5 | A1 热请求 | PASS | `#cached-token: 1132` |
| 6 | A2 同 salt 共享 A1 缓存 | PASS | `#cached-token: 1132` |
| 7 | B1 同 prompt 不复用 A 的 KV | PASS | B 首次 `#cached-token: 0`（A 热参考 1132） |
| 8 | B1 在自命名空间热命中 | PASS | `#cached-token: 1132` |
| 9 | 仅 `tenant_id` 的 Key | PASS | 200（派生 `tnt_…`） |
| 10 | 流式请求 | PASS | stream chunks > 0 |
| 11 | 同租户并发 4 路 | PASS | 全 200 |
| 12 | 撤销 Key 后拒绝 | PASS | 401 `token_not_found_in_db` |

**结论：12/12 通过。** 控制面鉴权与数据面命名空间隔离均按设计工作。

命中判据说明：当前路径下 OpenAI `usage.prompt_tokens_details.cached_tokens` 常为 `null`，验收以 SGLang 日志 `#cached-token` 为准（与此前 LMCache 联调一致）。

---

## 6. 测试性能分析

### 6.1 延迟对照（同机复测，约 1916 prompt tokens，`max_tokens=8`）

| 场景 | 端到端延迟 | 相对 |
|------|------------|------|
| 租户 A 冷 | **1.201 s** | 基准 |
| 租户 A 热（同 salt） | **0.420 s** | **约 2.9×** |
| 租户 B 冷（同 prompt、不同 salt） | **1.108 s** | 与 A 冷同量级 |
| 租户 B 热（B 自命名空间） | **0.348 s** | **约 3.2×** |

近期日志片段中，跨租户首次为 `0`，租户内复用可达 `1915` 量级 cached token，与延迟下降一致。

### 6.2 解读

1. **隔离没有消灭缓存收益**  
   每个租户在自己的 namespace 内仍可冷→热加速（本次约 **2.9–3.2×**），与历史单租户长前缀约 3–3.5× 同量级。

2. **隔离的代价是「跨租户无法蹭缓存」**  
   B 面对与 A 相同的长前缀仍走冷路径（~1.1 s），这是正确行为：安全优先于全局命中率。

3. **同租户多 Key 可共享**  
   相同 `cache_salt` 的应用 Key 共享命名空间，避免同一企业多应用重复预热。

4. **网关钩子开销可忽略**  
   fail-closed / 注入为内存 metadata 解析 + 字段写入；延迟差主要来自 prefill 是否命中 KV，而非 LiteLLM 回调。

5. **适用条件**  
   - 前缀足够长（相对 `chunk_size=256`）才有明显 LMCache 收益；  
   - 短 prompt 上看不到大加速，但不影响隔离正确性；  
   - 显存与 L1 仍是共享资源：隔离的是命名空间，不是 GPU 配额（配额仍靠 LiteLLM 限流/预算）。

### 6.3 与「全局共享缓存」对比

| 策略 | 跨租户命中 | 单租户热加速 | 合规 |
|------|------------|--------------|------|
| 无 salt / 公共命名空间 | 可能串用 | 最高（全局复用） | 差 |
| 按租户 `cache_salt`（本方案） | 不串用 | 租户内仍高 | 好 |
| 每租户独立 SGLang/LMCache | 不串用 | 高 | 最好，成本最高 |

本方案在 **共享算力** 前提下取得可验收的 KV 隔离，是开源 LiteLLM + SGLang + LMCache 栈上的务实折中。

### 6.4 规模压测：30 / 200 租户（串行 cold→warm）

条件：同前缀长 system（约 1.4k cached token 量级）、`max_tokens=4`、半数显式 `cache_salt` / 半数仅 `tenant_id` 派生；串行请求（非并发 QPS）。

| 指标 | 30 租户 | 200 租户 |
|------|---------|----------|
| unique_salts | 30/30 | 200/200 |
| cold/warm 失败 | 0 | 0 |
| Key 创建 | — | 6.3 s 总 / 均 25 ms |
| cold 均延迟 | ~0.765 s | 0.835 s（p95 0.889） |
| warm 均延迟 | ~0.223 s | 0.246 s（p95 0.331） |
| 加速比 | ~3.43× | **3.39×** |
| cold cached | 0 | 0（max 0） |
| warm cached | ~1343 | **1413**（min 1413） |
| 新租户隔离 | 是 | 是（cached=0） |
| 分位趋势 | — | Q0–Q3 cold/warm 几乎平坦（无随租户数爬升） |

资源（200 租户跑完后，本机 RTX 3050 4GB / 45Gi RAM）：

| 项 | Before | After |
|----|--------|-------|
| 系统内存 used | ~23 Gi | ~24 Gi |
| GPU used | ~2962 MiB | ~2964 MiB |
| LMCache L1 | ~2.04 GB | **~3.35 GB（usage_ratio ≈ 0.78）** |
| metrics 中 distinct `tnt_*` | — | 241（含历史盐） |

**瓶颈结论**

1. **控制面 / 钩子不是瓶颈**  
   200 Key 创建 ~6 s；分位延迟不随租户序号恶化；gateway `cache_salt` 注入开销相对 prefill 可忽略。

2. **真正瓶颈是共享 L1 容量 → 驱逐**  
   200 个独立 namespace 各写一份长前缀后，L1 升至约 78%。复访最早/中间租户时 `cached=0`、延迟回到冷路径（~0.85 s）；仅最近租户仍热（1413 / 0.23 s）。即：**租户数↑ → 每租户一份 KV → L1 挤出旧 namespace → 早期租户「看起来像冷启动」**。这不是隔离逻辑故障，是容量耗尽后的正常 LRU/驱逐行为。

3. **GPU 显存不是 200-tenant 的主矛盾**  
   本压测串行且共享单模型实例，VRAM 几乎不变；并发 QPS / 多用户同时 decode 时瓶颈会转向 4GB 显存与调度，需另测。

4. **缓解方向**  
   - 加大 LMCache `--l1-size-gb`（本机 DRAM 仍有余量）；  
   - 缩短每租户常驻前缀或提高跨应用同 `cache_salt` 复用（同企业多 Key 共享）；  
   - 热租户优先 / TTL；强合规且大前缀场景再拆池。

原始结果：`/tmp/tenant200_bench.json`。

---

## 7. 后续可选增强

1. `tenant_registry` 表：统一 `tenant_id ↔ litellm_team_id ↔ cache_salt ↔ environment`  
2. Team 级统一下发 `cache_salt`，成员 Key 只继承  
3. 指标按 `cache_salt` 聚合命中率 / 延迟  
4. 强合规场景再拆独立 LMCache / GPU 池  
5. 按 L1 usage_ratio / 租户数规划 `--l1-size-gb`，避免大规模租户下早期 namespace 被驱逐  

---

## 8. 快速对照

```text
设计：控制面 Team/Key  +  数据面 cache_salt（独立）
实现：/opt/litellm/cache_salt_callback.py（fail-closed）
生成：/opt/litellm/gen_cache_salt.sh
验收：/opt/litellm/test_cache_salt_isolation.py → 12/12 PASS
性能：租户内热路径约 2.9–3.4×；跨租户同 prompt 保持冷启动
规模：200 租户隔离 PASS、加速 ~3.4×；瓶颈在 L1 驱逐而非网关/盐数量
```
