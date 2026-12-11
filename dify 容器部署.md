**Dify Docker Compose 部署与沙箱网络配置指南**

```markdown
# Dify Docker Compose 部署与沙箱网络配置指南

> 适用于官方 Docker Compose 部署方式（推荐）  
> 文档整理时间：2026-11

---

## 一、Docker Compose 快速部署

### 1. 前置要求

| 项目 | 要求 |
|------|------|
| CPU | ≥ 2 核 |
| 内存 | ≥ 4 GiB |
| 软件 | Docker + Docker Compose ≥ 2.35.0、Git、OpenSSL |

检查 Compose 版本：
```bash
docker compose version
```

### 2. 部署步骤

```bash
# 1. 克隆指定版本（推荐使用 Release 标签，而非 main 分支）
git clone --branch <version> --depth 1 https://github.com/langgenius/dify.git
cd dify/docker

# 2. 复制配置文件
cp .env.example .env

# 3. 生成并设置沙箱令牌（必须）
openssl rand -hex 32
# 将输出的值填入 .env 中的 DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN
```

编辑 `.env`，填入生成的令牌：
```env
DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN=刚才生成的值
```

启动服务：
```bash
docker compose up -d
docker compose ps --all
```

### 3. 访问

- 初始化：`http://localhost/install`
- 正常访问：`http://localhost`
- 默认端口：`80`（可在 `.env` 中修改 `EXPOSE_NGINX_PORT`）

### 4. 重要配置说明

| 配置项 | 是否必须修改 | 说明 |
|--------|--------------|------|
| `DIFY_AGENT_LOCAL_SANDBOX_AUTH_TOKEN` | **必须** | 用 `openssl rand -hex 32` 生成 |
| `SECRET_KEY` | **不要手动设置** | 留空，首次启动自动生成并持久化 |
| `DB_PASSWORD` / `REDIS_PASSWORD` | 生产建议修改 | 默认开发密码较弱 |
| `COMPOSE_PROFILES` | 按需 | 默认 `weaviate,postgresql,collaboration` |
| `EXPOSE_NGINX_PORT` | 按需 | 端口冲突时修改 |

---

## 二、允许沙箱访问外部 HTTP

沙箱（代码节点）默认通过 SSRF 代理（Squid）出站，会拦截私有 IP 并限制端口。

### 1. 确认网络已开启

在 `docker/.env` 中确认：
```env
SANDBOX_ENABLE_NETWORK=true
SANDBOX_HTTP_PROXY=http://ssrf_proxy:3128
SANDBOX_HTTPS_PROXY=http://ssrf_proxy:3128
```

### 2. 允许更多端口（推荐）

编辑 `docker/ssrf_proxy/squid.conf.template`，取消以下行的注释：

```conf
# 修改前
# acl SSL_ports port 1025-65535

# 修改后
acl SSL_ports port 1025-65535
```

重启：
```bash
docker compose restart ssrf_proxy
# 或
docker compose up -d
```

### 3. 允许访问私有 IP / 内网

在 `docker/.env` 中添加：
```env
# 允许的私有 IP 或网段（逗号分隔）
SSRF_PROXY_ALLOW_PRIVATE_IPS=192.168.1.100,10.0.0.0/8,172.16.0.0/12

# 或按域名允许
SSRF_PROXY_ALLOW_PRIVATE_DOMAINS=internal.example.com,api.local
```

然后执行 `docker compose up -d`。

### 4. 访问宿主机服务

代码中**不要使用** `localhost` 或 `127.0.0.1`，应使用：

| 环境 | 推荐地址 |
|------|----------|
| macOS / Windows | `http://host.docker.internal:端口` |
| Linux | 宿主机局域网 IP（如 `http://192.168.1.10:端口`） |

示例：
```python
import requests
resp = requests.get("http://host.docker.internal:8000/api")
print(resp.status_code)
```

### 5. （可选）将沙箱加入默认网络

编辑 `docker/docker-compose.yaml`，找到 `sandbox` 服务：

```yaml
sandbox:
  networks:
    - ssrf_proxy_network
    - default          # 添加此行
```

然后执行：
```bash
docker compose up -d
```

> 注意：此操作会降低网络隔离性，仅建议在受控环境使用。

### 6. 验证沙箱网络

在代码节点中测试：
```python
import requests
print(requests.get("https://httpbin.org/get").status_code)
```

返回 `200` 即表示外部 HTTP 访问成功。

---

## 三、常用运维命令

```bash
# 查看服务状态
docker compose ps --all

# 查看日志
docker compose logs -f api
docker compose logs -f sandbox
docker compose logs -f ssrf_proxy

# 应用配置变更（修改 .env 后必须用 up -d）
docker compose up -d

# 停止服务
docker compose down

# 重启单个服务
docker compose restart ssrf_proxy
```

---

## 四、安全建议

- 生产环境务必修改默认的 `DB_PASSWORD`、`REDIS_PASSWORD`、沙箱相关密钥
- 放宽沙箱网络权限会增加 SSRF 风险，建议只开放必要的 IP 和端口
- 对外服务建议配置 HTTPS 和反向代理
- 定期检查 `ssrf_proxy` 和 `sandbox` 日志

---

## 参考链接

- 官方 Docker Compose 文档：https://docs.dify.ai/zh/self-host/deploy/quick-start/docker-compose
- 环境变量说明：https://docs.dify.ai/zh/self-host/deploy/configuration/environments
- GitHub 仓库：https://github.com/langgenius/dify
```

---

文件已整理完成，可直接复制使用，或告诉我需要补充/调整的内容。