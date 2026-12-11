 # Woodpecker：代码审核 · 检查 · 打包 · 发布镜像

> 接续：[[Forgejo-Woodpecker 配置与使用说明]]  
> 目标：在本机 Forgejo（`192.168.22.24:3000`）+ Woodpecker（`192.168.22.24:8000`）上，用流水线完成 **PR 审核检查 → 构建测试 → 打 Docker 包 → 推到 Forgejo 容器镜像仓库**。  
> 语法按 Woodpecker **v3**（`steps` / `when` / `from_secret`）。

---

## 目录

1. [推荐流水线阶段](#一推荐流水线阶段)
2. [仓库与 Secret 准备](#二仓库与-secret-准备)
3. [Forgejo 容器镜像仓库](#三forgejo-容器镜像仓库)
4. [PR 审核与质量检查](#四pr-审核与质量检查)
5. [打包（构建镜像）](#五打包构建镜像)
6. [发布到镜像仓库](#六发布到镜像仓库)
7. [完整示例流水线](#七完整示例流水线)
8. [多文件拆分（.woodpecker/）](#八多文件拆分woodpecker)
9. [标签与版本策略](#九标签与版本策略)
10. [安全边界](#十安全边界)
11. [排错](#十一排错)
12. [检查清单](#十二检查清单)

---

## 一、推荐流水线阶段

| 阶段 | 触发 | 做什么 | 是否推镜像 |
|------|------|--------|------------|
| **审核 / 检查** | `pull_request` | lint、单测、静态检查、可选安全扫描 | 否（可 `dry_run` 试构建） |
| **集成构建** | `push` 到主分支 | 同上 + 构建镜像 | 可选推 `:sha` / `:main` |
| **发布** | `tag` / `release` | 构建并推正式版本标签 | 是（`:v1.2.3`、`:latest`） |

事件对应关系（Woodpecker）：

| `when.event` | 含义 |
|--------------|------|
| `pull_request` | PR 打开或新提交 |
| `push` | 分支推送 |
| `tag` | 打 Git tag |
| `manual` | 控制台手动跑 |
| `cron` | 定时 |

原则：**PR 只检查不发布**；**推镜像只在可信事件**（默认分支 push / tag），避免 fork PR 拿到推送密钥。

---

## 二、仓库与 Secret 准备

### 2.1 启用仓库

1. Forgejo 有代码仓库  
2. Woodpecker → 启用该仓库（Webhook 一般自动创建）  
3. 仓库根目录放 `.woodpecker.yml`，或使用 `.woodpecker/*.yml`

### 2.2 创建 Forgejo 访问令牌（推包用）

在 Forgejo：用户头像 → **设置** → **应用** → **生成令牌**。

建议权限至少包含：

- `read:repository` / `write:repository`（按需要）
- **`write:package`**（推容器镜像必需）
- 若只要推包：`read:package` + `write:package` 即可

> 开启 2FA 或 OAuth 登录时，`docker login` **必须用 token**，不能用登录密码。

### 2.3 在 Woodpecker 里存 Secret

仓库 → **Settings** → **Secrets** → 新增，例如：

| Secret 名 | 内容 | 建议限制 |
|-----------|------|----------|
| `registry_username` | Forgejo 用户名 | 限制给 `woodpeckerci/plugin-docker-buildx` |
| `registry_password` | 上一步的 Personal Access Token | 同上；事件仅 `push` / `tag`（**不要**默认开给 `pull_request`） |

UI 里也可用 `from_secret` 语法引用：

```yaml
settings:
  username:
    from_secret: registry_username
  password:
    from_secret: registry_password
```

环境变量写法：

```yaml
environment:
  REGISTRY_PASSWORD:
    from_secret: registry_password
commands:
  - echo "$${REGISTRY_PASSWORD}" | docker login ...   # 注意 $$ 转义
```

---

## 三、Forgejo 容器镜像仓库

本环境 **没有单独的 Harbor/Docker Registry 服务**，直接用 Forgejo 自带 OCI 仓库。

### 3.1 命名约定

```text
{registry}/{owner}/{image}:{tag}
```

本机示例：

```text
192.168.22.24:3000/maotuandog/myapp:1.0.0
```

| 段 | 说明 |
|----|------|
| `registry` | Forgejo 域名/IP:端口 → `192.168.22.24:3000` |
| `owner` | 用户或组织（小写） |
| `image` | 镜像名；可与仓库同名以便自动关联 Packages |
| `tag` | 标签，大小写不敏感 |

手动关联 Packages：镜像名与仓库同名，或加 OCI 标签：

```dockerfile
LABEL org.opencontainers.image.source=http://192.168.22.24:3000/maotuandog/myapp
```

### 3.2 本机手动验证推送

因当前是 **HTTP 无 TLS**，Docker 守护进程需允许 insecure registry。

编辑宿主 `/etc/docker/daemon.json`（没有就新建）：

```json
{
  "insecure-registries": ["192.168.22.24:3000"]
}
```

然后：

```bash
systemctl restart docker
# 注意：会重启容器；cicd 栈随后需确认仍在跑
cd /opt/cicd && docker compose ps
```

登录并推送：

```bash
echo '<token>' | docker login 192.168.22.24:3000 -u maotuandog --password-stdin
docker build -t 192.168.22.24:3000/maotuandog/myapp:test .
docker push 192.168.22.24:3000/maotuandog/myapp:test
docker pull 192.168.22.24:3000/maotuandog/myapp:test
```

Forgejo 网页：**用户/组织 → Packages**，或仓库的 **软件包** 页签。

### 3.3 CI Agent 侧注意

当前 `woodpecker-agent` 挂了宿主 `/var/run/docker.sock`，构建实际走 **宿主 Docker**。  
因此 `insecure-registries` 配在 **宿主 Docker** 即可，不必单独配进每个 step 容器（使用 `plugin-docker-buildx` + privileged / sock 时同理）。

---

## 四、PR 审核与质量检查

### 4.1 目标

在 Merge Request / Pull Request 上自动跑，结果回写到 Woodpecker（Forgejo 上可看 commit/PR 状态，取决于 forge 集成）。

典型检查：

- 格式 / Lint
- 单元测试
- 依赖与许可证（可选）
- 镜像能否构建（`dry_run`，不推送）

### 4.2 示例：lint + test（按语言替换）

**Go：**

```yaml
when:
  - event: pull_request

steps:
  - name: lint
    image: golangci/golangci-lint:v1.64
    commands:
      - golangci-lint run ./...

  - name: test
    image: golang:1.23
    commands:
      - go test ./...
```

**Node：**

```yaml
when:
  - event: pull_request

steps:
  - name: lint-test
    image: node:22-alpine
    commands:
      - npm ci
      - npm run lint
      - npm test
```

**Python：**

```yaml
when:
  - event: pull_request

steps:
  - name: lint-test
    image: python:3.12-slim
    commands:
      - pip install -r requirements.txt -r requirements-dev.txt
      - ruff check .
      - pytest -q
```

### 4.3 PR 上只试构建、不推镜像

```yaml
  - name: docker-build-check
    image: woodpeckerci/plugin-docker-buildx
    privileged: true
    settings:
      registry: 192.168.22.24:3000
      repo: 192.168.22.24:3000/maotuandog/myapp
      dockerfile: Dockerfile
      dry_run: true
      tags: pr-${CI_COMMIT_PULL_REQUEST}
    when:
      event: pull_request
```

### 4.4 代码审核流程（人 + 机）

建议约定：

1. 开发者开 PR → Woodpecker 自动跑检查  
2. 检查全绿后，人工 Review（Forgejo PR）  
3. 合并到默认分支 → 触发构建 / 推 `:main` 或 `:sha`  
4. 打 tag → 触发正式发布推 `:vX.Y.Z`

可选：用 `depends_on` 做「检查过了才构建」；默认 steps **顺序执行**，前一步失败后面不跑。

---

## 五、打包（构建镜像）

### 5.1 仓库内 Dockerfile

根目录或 `deploy/Dockerfile`，保持可复现：

```dockerfile
FROM alpine:3.20
WORKDIR /app
COPY bin/myapp /app/myapp
LABEL org.opencontainers.image.source=http://192.168.22.24:3000/maotuandog/myapp
ENTRYPOINT ["/app/myapp"]
```

### 5.2 推荐插件：`plugin-docker-buildx`

```yaml
  - name: build
    image: woodpeckerci/plugin-docker-buildx
    privileged: true
    settings:
      registry: 192.168.22.24:3000
      repo: 192.168.22.24:3000/maotuandog/myapp
      dockerfile: Dockerfile
      tags: ${CI_COMMIT_SHA}
      dry_run: true          # 只打包不推时打开
```

常用 settings：

| 字段 | 说明 |
|------|------|
| `repo` | 完整镜像名（可含 registry） |
| `registry` | 登录用的仓库地址 |
| `dockerfile` | 默认 `Dockerfile` |
| `tags` / `tag` | 标签，支持列表 |
| `platforms` | 如 `linux/amd64`；多架构需 buildx |
| `build_args` | 构建参数 |
| `dry_run` | `true` 则构建但不 push |
| `username` / `password` | 推送鉴权（`from_secret`） |

### 5.3 备选：直接用 docker CLI（已挂 sock）

仅在插件不便时使用；需要仓库开启 **Privileged** 或 volume 挂载 sock（本 Agent 已挂 sock，step 仍要声明 volume）：

```yaml
  - name: build-cli
    image: docker:27
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
    commands:
      - docker build -t 192.168.22.24:3000/maotuandog/myapp:${CI_COMMIT_SHA} .
```

推送时再 `docker login` + `docker push`（密码用 secret + `$$` 转义）。

---

## 六、发布到镜像仓库

### 6.1 推送到 Forgejo Packages

```yaml
  - name: publish
    image: woodpeckerci/plugin-docker-buildx
    privileged: true
    settings:
      registry: 192.168.22.24:3000
      repo: 192.168.22.24:3000/maotuandog/myapp
      dockerfile: Dockerfile
      tags:
        - ${CI_COMMIT_TAG}
        - latest
      username:
        from_secret: registry_username
      password:
        from_secret: registry_password
    when:
      event: tag
```

### 6.2 主分支持续交付（可选）

```yaml
  - name: publish-main
    image: woodpeckerci/plugin-docker-buildx
    privileged: true
    settings:
      registry: 192.168.22.24:3000
      repo: 192.168.22.24:3000/maotuandog/myapp
      tags:
        - main
        - sha-${CI_COMMIT_SHA}
      username:
        from_secret: registry_username
      password:
        from_secret: registry_password
    when:
      event: push
      branch: main   # 或 master，与仓库默认分支一致
```

### 6.3 业务侧拉取

```bash
docker login 192.168.22.24:3000
docker pull 192.168.22.24:3000/maotuandog/myapp:v1.0.0
```

部署清单里写死 tag（生产避免长期只依赖 `latest`）。

---

## 七、完整示例流水线

将下列保存为仓库根目录 `.woodpecker.yml`，按实际语言改检查步骤，按实际 owner/镜像名改 `repo`。

```yaml
# .woodpecker.yml
# Forgejo: http://192.168.22.24:3000
# Registry: 192.168.22.24:3000/<owner>/<image>

variables:
  - &registry 192.168.22.24:3000
  - &image 192.168.22.24:3000/maotuandog/myapp
  - &buildx woodpeckerci/plugin-docker-buildx

when:
  - event: [pull_request, tag]
  - event: push
    branch: main

steps:
  # ---------- 1. 代码检查（PR + 主分支 + tag 都跑）----------
  - name: test
    image: golang:1.23
    commands:
      - go test ./...
    when:
      event: [pull_request, push, tag]

  # ---------- 2. PR：只构建不推送 ----------
  - name: build-pr
    image: *buildx
    privileged: true
    settings:
      registry: *registry
      repo: *image
      dockerfile: Dockerfile
      dry_run: true
      tags: pr
    when:
      event: pull_request

  # ---------- 3. 主分支：推 main + sha ----------
  - name: publish-main
    image: *buildx
    privileged: true
    settings:
      registry: *registry
      repo: *image
      dockerfile: Dockerfile
      tags:
        - main
        - sha-${CI_COMMIT_SHA}
      username:
        from_secret: registry_username
      password:
        from_secret: registry_password
    when:
      event: push
      branch: main

  # ---------- 4. Tag：正式发布 ----------
  - name: publish-tag
    image: *buildx
    privileged: true
    settings:
      registry: *registry
      repo: *image
      dockerfile: Dockerfile
      tags:
        - ${CI_COMMIT_TAG}
        - latest
      username:
        from_secret: registry_username
      password:
        from_secret: registry_password
    when:
      event: tag
```

发布操作示例：

```bash
git tag v1.0.0
git push origin v1.0.0
# Woodpecker 收到 tag 事件 → publish-tag →
# 192.168.22.24:3000/maotuandog/myapp:v1.0.0
# 192.168.22.24:3000/maotuandog/myapp:latest
```

---

## 八、多文件拆分（`.woodpecker/`）

仓库变大后建议拆分：

```text
.woodpecker/
  check.yml      # lint / test
  publish.yml    # 构建推镜像
```

每个文件是独立 workflow，可用各自的 `when`。  
注意：拆分后 **不会**自动「check 成功才 publish」，要用分支保护 / 只在 tag 发布 / 或单文件内顺序步骤来约束。

---

## 九、标签与版本策略

| 场景 | 推荐 tag |
|------|----------|
| PR 验证 | 不推，或仅内部 `pr-<id>`（且 secret 谨慎） |
| 主分支 | `main`、`sha-<commit>` |
| 正式版 | Git tag `vX.Y.Z` → 镜像同名；可再推 `latest` |
| 预发布 | `vX.Y.Z-rc.1`，不要覆盖 `latest` |

变量常用：

| 变量 | 含义 |
|------|------|
| `CI_COMMIT_SHA` | 完整 commit |
| `CI_COMMIT_TAG` | tag 名（tag 事件） |
| `CI_COMMIT_BRANCH` | 分支名 |
| `CI_COMMIT_PULL_REQUEST` | PR 编号 |
| `CI_REPO` / `CI_REPO_OWNER` | 仓库与 owner |

---

## 十、安全边界

1. **推镜像 Secret 不要对 `pull_request` 开放**（尤其是公开可 fork 的库）。  
2. Secret 尽量 **限制插件镜像** 为 `woodpeckerci/plugin-docker-buildx`。  
3. `privileged: true` 仅给构建插件步骤；不要给任意 `commands` 步骤。  
4. 生产拉取用不可变 tag（版本号 / digest），少用浮动的 `latest`。  
5. Token 最小权限：`write:package`；泄露后立刻在 Forgejo 吊销。  
6. 日志中避免 `echo` 明文 token；插件 settings + `from_secret` 由 Woodpecker 脱敏。

---

## 十一、排错

### 11.1 `http: server gave HTTP response to HTTPS client`

宿主 Docker 未把 `192.168.22.24:3000` 列入 `insecure-registries`，按 [3.2](#32-本机手动验证推送) 配置并重启 Docker。

### 11.2 `denied` / `unauthorized` 推送失败

- Token 是否过期、是否含 `write:package`  
- `registry_username` 是否为 Forgejo 用户名  
- 镜像路径 `{owner}` 是否有权写该用户/组织的包  
- Secret 是否未注入（事件过滤掉了 `pull_request` 等）

### 11.3 构建成功但 Packages 里看不到

- 是否其实开了 `dry_run: true`  
- 镜像名是否 push 到正确 owner  
- 浏览器打开：`http://192.168.22.24:3000/maotuandog/-/packages`

### 11.4 PR 检查没跑

- 仓库是否在 Woodpecker 启用  
- Forgejo Webhook 投递是否成功  
- `.woodpecker.yml` 的 `when.event` 是否包含 `pull_request`  
- 默认分支名是否与 `branch: main` 一致

### 11.5 `privileged` 被拒

仓库或全局禁止了特权流水线。管理员在 Woodpecker 仓库设置中允许 privileged，或改用已挂载 docker.sock 的 CLI 方案（仍要注意安全）。

### 11.6 Agent 拉基础镜像慢 / 失败

Agent 走宿主网络与代理。内网可配镜像加速；排查时注意本机 `http_proxy` 是否误伤内网 registry（对 `192.168.22.24` 设 `NO_PROXY`）。

---

## 十二、检查清单

**一次性基础设施**

- [ ] 宿主 Docker 已配置 `insecure-registries: ["192.168.22.24:3000"]` 并重启  
- [ ] 手动 `docker login` + `docker push` 成功  
- [ ] Woodpecker 已启用目标仓库  
- [ ] 已建 `registry_username` / `registry_password` Secret（事件不含 PR）

**每个业务仓库**

- [ ] 有 `Dockerfile`  
- [ ] 有 `.woodpecker.yml`（检查 + 按事件发布）  
- [ ] PR：lint/test（及可选 dry_run 构建）  
- [ ] `main` push：推 `main` / `sha-*`（若需要）  
- [ ] `tag`：推 `vX.Y.Z`（及可选 `latest`）  
- [ ] `repo` 使用 `192.168.22.24:3000/<owner>/<image>`  
- [ ] 生产部署清单使用版本 tag，不单靠 `latest`

**发布日**

```bash
git checkout main
git pull
git tag v1.2.3
git push origin v1.2.3
# 打开 http://192.168.22.24:8000 看流水线
# 打开 Forgejo Packages 确认镜像
docker pull 192.168.22.24:3000/<owner>/<image>:v1.2.3
```

---

## 附：若改用外部 Harbor / 其它 Registry

只需改三处：

1. Secret 换成该仓库账号  
2. `settings.registry` / `repo` 前缀换成 Harbor 地址  
3. 若 Harbor 是 HTTPS 且证书可信，可去掉对应 `insecure-registries`

流水线阶段划分（检查 → 打包 → 按事件发布）保持不变。
