# Forgejo + Woodpecker 配置与使用说明

> 部署目录：`/opt/cicd`  
> 组成：Forgejo（代码托管）+ Woodpecker Server/Agent（CI）  
> 当前环境：内网 HTTP（无 TLS），主机 `192.168.22.24`  
> 相关：[[docker-compose 使用说明]] · [[Woodpecker 审核检查打包发布镜像]]

---

## 目录

1. [架构与端口](#一架构与端口)
2. [目录与文件](#二目录与文件)
3. [环境变量说明](#三环境变量说明)
4. [首次部署步骤](#四首次部署步骤)
5. [OAuth 登录配置](#五oauth-登录配置)
6. [日常运维命令](#六日常运维命令)
7. [在仓库里跑流水线](#七在仓库里跑流水线)
8. [常见故障排查](#八常见故障排查)
9. [配置检查清单](#九配置检查清单)

---

## 一、架构与端口

```
浏览器
  │
  ├─ http://192.168.22.24:3000  → Forgejo（Git / OAuth）
  │                                    │
  │                         OAuth 授权回调
  │                                    ▼
  └─ http://192.168.22.24:8000  → Woodpecker Server
                                       │ gRPC :9000（容器网内）
                                       ▼
                                 Woodpecker Agent
                                       │
                                 Docker sock → 跑流水线容器
```

| 服务 | 对外地址 | 容器内 |
|------|----------|--------|
| Forgejo HTTP | `http://192.168.22.24:3000` | `3000` |
| Forgejo SSH | `192.168.22.24:222` | `22` |
| Woodpecker UI/API | `http://192.168.22.24:8000` | `8000` |
| Woodpecker gRPC | 不对宿主暴露 | `9000`（仅 Agent 连 Server） |

数据持久化：

| 路径 | 用途 |
|------|------|
| `/opt/cicd/forgejo-data` | Forgejo 配置、会话等（本机 DB 在外部 Postgres） |
| `/opt/cicd/woodpecker-data` | Woodpecker SQLite 等 |

> Forgejo 数据库当前指向外部 Postgres：`192.168.22.24:54320` / 库名 `gitea`（见容器内 `app.ini`）。

---

## 二、目录与文件

```
/opt/cicd/
├── .env                 # 域名、OAuth、Agent 密钥（勿提交公开仓库）
├── docker-compose.yml   # 三个服务定义
├── forgejo-data/        # Forgejo 数据卷
└── woodpecker-data/     # Woodpecker 数据卷
```

Compose 服务名：

- `forgejo`
- `woodpecker-server`
- `woodpecker-agent`

网络：自定义 bridge `cicd`。

---

## 三、环境变量说明

`.env` 由 Compose 插值进 `woodpecker-server` / `agent`：

| 变量 | 作用 | 当前约定 |
|------|------|----------|
| `FORGEJO_DOMAIN` | Forgejo 对外 host:port | `192.168.22.24:3000` |
| `WOODPECKER_DOMAIN` | Woodpecker 对外 host:port | `192.168.22.24:8000` |
| `WOODPECKER_ADMIN` | Woodpecker 管理员（须等于 Forgejo 用户名） | 如 `maotuandog` |
| `FORGEJO_CLIENT` | Forgejo OAuth 应用 Client ID | 与 Forgejo 应用一致 |
| `FORGEJO_SECRET` | Forgejo OAuth 应用 Client Secret | 与 Forgejo 应用一致 |
| `WOODPECKER_AGENT_SECRET` | Server ↔ Agent 共享密钥 | 两端相同的长随机串 |

`docker-compose.yml` 中关键映射（注意协议为 **http**）：

```yaml
WOODPECKER_HOST=http://${WOODPECKER_DOMAIN}
WOODPECKER_FORGEJO_URL=http://${FORGEJO_DOMAIN}
WOODPECKER_FORGEJO_CLIENT=${FORGEJO_CLIENT}
WOODPECKER_FORGEJO_SECRET=${FORGEJO_SECRET}
WOODPECKER_AGENT_SECRET=${WOODPECKER_AGENT_SECRET}
```

Forgejo 侧在 Compose 里写死的关键项：

```yaml
FORGEJO__server__ROOT_URL=http://192.168.22.24:3000/
FORGEJO__server__DOMAIN=192.168.22.24
FORGEJO__server__SSH_DOMAIN=192.168.22.24
FORGEJO__server__SSH_PORT=222
FORGEJO__service__DISABLE_REGISTRATION=true
FORGEJO__webhook__ALLOWED_HOST_LIST=external,loopback,private
```

> Webhook 必须能打到 Woodpecker。内网 IP（如 `192.168.x.x`）或 compose 服务名（`woodpecker-server`）都属于 **private**，`ALLOWED_HOST_LIST` 若只有 `external,loopback` 会被拒绝，流水线不会触发。推荐 Webhook URL 使用容器网：`http://woodpecker-server:8000/api/hook?...`。

**硬性约定（内网无证书时）：**

1. `WOODPECKER_DOMAIN` 必须是 **8000**，不能写成 Forgejo 的 3000。
2. `WOODPECKER_HOST` / `WOODPECKER_FORGEJO_URL` 与 Forgejo `ROOT_URL` 协议必须一致（当前全是 `http`）。
3. OAuth 回调 URI 必须精确等于：`http://<WOODPECKER_DOMAIN>/authorize`。

---

## 四、首次部署步骤

### 4.1 启动 Forgejo

```bash
cd /opt/cicd
# 先只起 Forgejo，完成安装与建用户后再配 OAuth
docker compose up -d forgejo
```

浏览器打开：`http://192.168.22.24:3000`  
按安装向导完成（本机已装好则可跳过）。创建管理员用户，记住**用户名**（后面填 `WOODPECKER_ADMIN`）。

### 4.2 创建 OAuth 应用

在 Forgejo：

1. 用户头像 → **设置** → **应用** → **OAuth2 应用程序** → 创建
2. 名称：如 `woodpecker`
3. **重定向 URI**（必须一字不差）：

```text
http://192.168.22.24:8000/authorize
```

4. 创建后复制 **Client ID**、**Client Secret**

### 4.3 填写 `.env`

```bash
cd /opt/cicd
$EDITOR .env
```

示例（密钥请用自己生成的，不要照抄文档里的占位）：

```env
FORGEJO_DOMAIN=192.168.22.24:3000
WOODPECKER_DOMAIN=192.168.22.24:8000
WOODPECKER_ADMIN=你的Forgejo用户名

FORGEJO_CLIENT=<Client ID>
FORGEJO_SECRET=<Client Secret>
WOODPECKER_AGENT_SECRET=<openssl rand -hex 32>
```

生成 Agent 密钥：

```bash
openssl rand -hex 32
```

### 4.4 启动 Woodpecker

```bash
cd /opt/cicd
docker compose up -d
docker compose ps
```

### 4.5 登录验证

1. 打开 `http://192.168.22.24:8000`
2. 点登录 → 应跳到 Forgejo：`http://192.168.22.24:3000/login/oauth/authorize?...`
3. 在 Forgejo 授权后回跳到 `http://192.168.22.24:8000/authorize`
4. 进入 Woodpecker 控制台

快速检查跳转是否正确（本机若开了 HTTP 代理，先关掉或设 `NO_PROXY`）：

```bash
export NO_PROXY='*' http_proxy= https_proxy=
curl -sI http://127.0.0.1:8000/authorize | grep -i Location
# 期望：
# Location: http://192.168.22.24:3000/login/oauth/authorize?client_id=...&redirect_uri=http%3A%2F%2F192.168.22.24%3A8000%2Fauthorize&...
```

---

## 五、OAuth 登录配置

Woodpecker 用 Forgejo 作唯一登录源（`WOODPECKER_FORGEJO=true`，`WOODPECKER_OPEN=false`）。

### 5.1 三处必须对齐

| 位置 | 值 |
|------|----|
| `.env` → `WOODPECKER_DOMAIN` | `192.168.22.24:8000` |
| Compose → `WOODPECKER_HOST` | `http://192.168.22.24:8000` |
| Forgejo OAuth 重定向 URI | `http://192.168.22.24:8000/authorize` |
| Compose → `WOODPECKER_FORGEJO_URL` | `http://192.168.22.24:3000` |
| Forgejo `ROOT_URL` | `http://192.168.22.24:3000/` |

### 5.2 改域名 / 换 IP 时

1. 改 `.env` 里两个 `*_DOMAIN`
2. 改 `docker-compose.yml` 里 Forgejo 的 `ROOT_URL` / `DOMAIN` / `SSH_DOMAIN`
3. 在 Forgejo 里改 OAuth 重定向 URI
4. 重建服务：

```bash
cd /opt/cicd
docker compose up -d --force-recreate
```

### 5.3 轮换 OAuth Secret

在 Forgejo 重新生成 Client Secret 后，更新 `.env` 的 `FORGEJO_SECRET`，再：

```bash
docker compose up -d --force-recreate woodpecker-server
```

### 5.4 管理员

`WOODPECKER_ADMIN` 必须是 **Forgejo 里真实存在的用户名**。  
本环境用户为 `maotuandog`（不是随意写的 `admin`）。可填多个，逗号分隔。

---

## 六、日常运维命令

```bash
cd /opt/cicd

# 状态
docker compose ps

# 日志
docker compose logs -f --tail=100 woodpecker-server
docker compose logs -f --tail=100 woodpecker-agent
docker compose logs -f --tail=100 forgejo

# 改 .env 或 compose 后重建
docker compose up -d --force-recreate woodpecker-server woodpecker-agent

# 看容器内实际生效的环境变量
docker inspect woodpecker-server --format '{{range .Config.Env}}{{println .}}{{end}}' \
  | grep -E 'WOODPECKER_HOST|FORGEJO'
```

备份建议：

- 备份 `/opt/cicd/.env`（权限收紧：`chmod 600`）
- 备份 `/opt/cicd/woodpecker-data`
- 备份 Forgejo 数据卷 + Postgres `gitea` 库

---

## 七、在仓库里跑流水线

### 7.1 激活仓库

1. Forgejo 建好仓库并 push 代码
2. Woodpecker 登录后 **Add repository** / 启用该仓库
3. 确认 Forgejo 仓库的 Webhook 指向 Woodpecker（一般启用仓库时自动创建）

### 7.2 流水线文件

默认在仓库根目录：`.woodpecker.yml`（或 `.woodpecker/` 目录）。

最小示例：

```yaml
when:
  - event: push
    branch: main

steps:
  - name: hello
    image: alpine:3.20
    commands:
      - echo "hello from woodpecker"
      - uname -a
```

Agent 已挂载宿主 `/var/run/docker.sock`，步骤镜像由 Agent 拉取并运行。  
并行度：`WOODPECKER_MAX_WORKFLOWS=2`。

后续 **PR 检查 / 打包 / 推 Forgejo 镜像仓库** 见 [[Woodpecker 审核检查打包发布镜像]]。

### 7.3 SSH Clone（可选）

Forgejo SSH 映射为宿主 **222**：

```bash
git clone ssh://git@192.168.22.24:222/<user>/<repo>.git
```

---

## 八、常见故障排查

### 8.1 点登录跳不过去 / 浏览器打不开授权页

**现象：** Location 变成 `https://192.168.22.24:3000/...` 或端口是 3000 的 `/authorize`。

**原因：**

- `WOODPECKER_DOMAIN` 误写成 Forgejo 地址（`:3000`）
- Compose 里写成了 `https://`，但服务只提供 HTTP

**处理：** 按 [第五节](#五oauth-登录配置) 改回 `http` + `:8000`，重建 `woodpecker-server`。

### 8.2 Forgejo 报 redirect_uri 不匹配

OAuth 应用里的 Redirect URI 必须与 Woodpecker 发出的完全一致，包括协议和端口：

```text
http://192.168.22.24:8000/authorize
```

### 8.3 登录成功但不是管理员

检查 `WOODPECKER_ADMIN` 是否等于 Forgejo 用户名（大小写敏感按 Forgejo 实际为准）。改完重建 Server。

### 8.4 Agent 不接任务

```bash
docker compose logs --tail=50 woodpecker-agent
```

确认 Server / Agent 的 `WOODPECKER_AGENT_SECRET` 一致；Agent 连的是 `woodpecker-server:9000`（compose 网络内）。

### 8.5 curl 本机 8000 返回 502

本机若启用了 `http_proxy=http://127.0.0.1:7897` 之类代理，访问内网 IP/localhost 会被代理劫持。排查时：

```bash
export NO_PROXY='*' http_proxy= https_proxy= HTTP_PROXY= HTTPS_PROXY=
```

### 8.6 Webhook 触发不到

Forgejo 已设置 `ALLOWED_HOST_LIST=external,loopback`，允许回调到内网 Woodpecker。若仍失败，查 Forgejo 仓库 Webhook 投递记录，确认 URL 是否为 Woodpecker 可达地址。

---

## 九、配置检查清单

改配置或重装后，按表核对：

- [ ] Forgejo 可打开：`http://192.168.22.24:3000`
- [ ] Woodpecker 可打开：`http://192.168.22.24:8000`
- [ ] `.env`：`WOODPECKER_DOMAIN=192.168.22.24:8000`
- [ ] Compose：`WOODPECKER_HOST=http://...:8000`（不是 https）
- [ ] Compose：`WOODPECKER_FORGEJO_URL=http://...:3000`
- [ ] Forgejo `ROOT_URL=http://192.168.22.24:3000/`
- [ ] OAuth Redirect URI = `http://192.168.22.24:8000/authorize`
- [ ] `.env` 中 Client ID/Secret 与 Forgejo 应用一致
- [ ] `WOODPECKER_ADMIN` = Forgejo 真实用户名
- [ ] `WOODPECKER_AGENT_SECRET` 两端相同
- [ ] `/authorize` 的 `Location` 指向 `http://...:3000/login/oauth/authorize` 且 `redirect_uri` 为 `http://...:8000/authorize`

---

## 附：换机 / 上 HTTPS 时注意

上反向代理（Nginx/Caddy）并启用 TLS 后：

1. 两个 `*_DOMAIN` 改为域名（可省略端口）
2. `WOODPECKER_HOST`、`WOODPECKER_FORGEJO_URL`、Forgejo `ROOT_URL`、OAuth Redirect URI **全部改为 `https://`**
3. 证书与反代 WebSocket/gRPC（若对外暴露）按代理文档单独配置
4. 重建三个服务并更新 OAuth 应用

在仍无证书的内网 IP 场景下，保持全文 **http** 即可。
