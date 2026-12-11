# Woodpecker：`.woodpecker.yml` 配置与 DCP 打包原理

> 仓库：`http://192.168.22.24:3000/maotuandog/dcp.git` 分支 `V5.0.14`  
> 相关：[[DCP V5.0.14 镜像打包说明]] · [[Forgejo-Woodpecker 配置与使用说明]]  
> 与 Desktop 客户端打包无关

---

## 目录

1. [整体在干什么](#一整体在干什么)
2. [打包原理（两层容器）](#二打包原理两层容器)
3. [`.woodpecker.yml` 逐项说明](#三woodpeckeryml-逐项说明)
4. [为什么会有 `apk` 命令](#四为什么会有-apk-命令)
5. [仓库信任与宿主依赖](#五仓库信任与宿主依赖)
6. [触发与排错](#六触发与排错)

---

## 一、整体在干什么

流水线目标：

1. 从 Forgejo 拉 `V5.0.14` 代码（含 `resources/`、`dcp/`、`Dockerfile.*`、`build.sh`）
2. 在 CI 里调用 `build.sh`，基于 Harbor 基础镜像打出：
   - `aif_nginx_dcp`
   - `aif_dcp`
3. 默认把产物推回 Harbor：`192.168.22.24/jpsoft/...`

| 产物 | Dockerfile | 基础镜像 |
|------|------------|----------|
| `aif_nginx_dcp` | `Dockerfile.nginx.dcp` | `…/jpsoft/aif_nginx_base:latest` |
| `aif_dcp` | `Dockerfile.dcp` | `…/jpsoft/aif_tomcat_base:latest` |

业务内容：

- Nginx 镜像：`COPY resources → /usr/local/nginx/static/DCP/`
- Tomcat 镜像：`COPY dcp → /usr/local/tomcat9065/webapps/DCP/`

---

## 二、打包原理（两层容器）

容易混淆的一点：**流水线步骤容器 ≠ 最终业务镜像**。

```
┌──────────────── Woodpecker Agent（宿主 Docker）────────────────┐
│                                                                │
│  ① 步骤容器 image: docker:27-cli                               │
│     - 只提供 docker / sh 环境                                  │
│     - 通过挂载 /var/run/docker.sock 操作「宿主」Docker         │
│     - 运行：apk add bash → bash build.sh                       │
│                                                                │
│  ② build.sh 在宿主 Docker 上执行 docker build / push           │
│     FROM 192.168.22.24/jpsoft/aif_nginx_base:latest            │
│     FROM 192.168.22.24/jpsoft/aif_tomcat_base:latest           │
│     → 生成 aif_nginx_dcp / aif_dcp                             │
│     → docker push 回 Harbor                                    │
└────────────────────────────────────────────────────────────────┘
```

要点：

1. **步骤容器**用官方 `docker:27-cli`，为了里面有 `docker` 客户端。
2. 真正构建发生在 **Agent 所在机器的 Docker 引擎**（sock 挂载），所以能复用宿主已 login 的 Harbor、已配置的 `insecure-registries`。
3. **业务镜像**仍按 Dockerfile 的 `FROM` 基于 `aif_*_base`，与步骤容器的 Alpine 无关。

本地手动等价：

```bash
docker login 192.168.22.24 -u admin -p '***'
bash build.sh . V5.0.14
```

CI 只是把上述过程放到 push/tag 时自动跑。

---

## 三、`.woodpecker.yml` 逐项说明

当前文件结构（节选）：

```yaml
when:
  - event: push
    branch: V5.0.14
  - event: tag
  - event: manual

steps:
  - name: build-images
    image: docker:27-cli
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - /root/.docker/config.json:/root/.docker/config.json:ro
    environment:
      REGISTRY: 192.168.22.24
      HARBOR_PROJECT: jpsoft
      PUSH_TO_HARBOR: "true"
    commands:
      - apk add --no-cache bash
      - |
        set -euo pipefail
        VERSION="${CI_COMMIT_BRANCH:-V5.0.14}"
        ...
        bash ./build.sh . "${VERSION}" dcp
```

### 3.1 `when` — 何时跑

| 条件 | 含义 |
|------|------|
| `push` + `branch: V5.0.14` | 往该分支推送时构建 |
| `tag` | 打 tag 时构建 |
| `manual` | Woodpecker 控制台手动触发 |

其它分支默认不跑这套 DCP 打包。

### 3.2 `steps[].image` — 步骤运行环境

`docker:27-cli`：官方精简镜像，带 Docker CLI，**基于 Alpine Linux**。  
它不是 `aif_nginx_base` / `aif_tomcat_base`；后者只在 `docker build` 的 Dockerfile 里出现。

### 3.3 `volumes` — 为什么要挂卷

| 挂载 | 作用 |
|------|------|
| `/var/run/docker.sock` | 让步骤里的 `docker` 命令打到宿主引擎，才能 `build`/`push` |
| `/root/.docker/config.json` | 复用宿主对 Harbor 的 `docker login`，免配 Woodpecker Secret |

仓库必须在 Woodpecker 开启 **Trusted → Volumes**，否则报：

`Insufficient trust level to use volumes`

本环境已对 `maotuandog/dcp` 开启：`trusted.volumes=true`。

### 3.4 `environment` — 传给 `build.sh`

与 `build.sh` 约定一致：

| 变量 | 默认/含义 |
|------|-----------|
| `REGISTRY` | Harbor 地址 `192.168.22.24` |
| `HARBOR_PROJECT` | 项目 `jpsoft` |
| `PUSH_TO_HARBOR` | `true` 时打包后 push |

### 3.5 `commands` — 步骤里实际执行的命令

1. `apk add --no-cache bash`：给 Alpine 步骤容器装 bash（见下一节）。
2. 计算版本号（分支名或 tag）。
3. `bash ./build.sh . "${VERSION}" dcp`：真正打包 + 推送。

注意 YAML 里写成 `$${VAR}`：Woodpecker 会先做一层变量替换，`$$` 转成 `$`，避免被预处理吃掉，最终进 shell 仍是 `${VAR}`。

### 3.6 与 `build.sh` / Dockerfile 的分工

| 层 | 文件 | 职责 |
|----|------|------|
| CI 编排 | `.woodpecker.yml` | 何时跑、用什么步骤镜像、挂什么卷 |
| 打包逻辑 | `build.sh` | pull base、`docker build`、tag、push Harbor |
| 镜像定义 | `Dockerfile.nginx.dcp` / `Dockerfile.dcp` | `FROM` 哪个 base、`COPY` 哪些目录 |

改「拷到哪、基于谁」→ 改 Dockerfile。  
改「要不要推 Harbor、版本怎么取」→ 改 `build.sh` / `.woodpecker.yml`。

---

## 四、为什么会有 `apk` 命令

**因为步骤容器 `docker:27-cli` 是 Alpine，包管理器就是 `apk`，不是 `apt`。**

| 问题 | 说明 |
|------|------|
| 为何不是 apt？ | Debian/Ubuntu 才用 apt；Alpine 用 apk |
| 为何要装 bash？ | `build.sh` 第一行是 `#!/bin/bash`，且用了 `set -euo pipefail`、数组等 bash 特性；Alpine 默认只有 `sh`（ash），直接 `bash ./build.sh` 会失败 |
| `--no-cache` | 不写 apk 缓存层，步骤容器更干净、体积更小 |
| 和业务镜像有关吗？ | **无关**。`apk` 只影响短暂的 CI 步骤容器；`aif_dcp` / `aif_nginx_dcp` 仍基于你们的 `aif_*_base` |

对照：

```text
apk          → 装在 docker:27-cli（Alpine 步骤容器）里
docker build → 按 Dockerfile 生成业务镜像（FROM aif_*_base）
```

若把 `image` 改成 Ubuntu（例如 `docker:27-cli` 的 debian 变体或不挂 sock 的其它方案），才会变成 `apt-get`。当前方案用官方 Alpine 版 CLI 镜像 + sock，最常见，所以日志里会出现 `apk`。

---

## 五、仓库信任与宿主依赖

### 5.1 Woodpecker 仓库设置

`maotuandog/dcp` 需要：

- 已 Active
- Trusted：**Volumes = true**（必须）
- Network 建议 true（本环境已开）

### 5.2 宿主（Agent 机器）需要

1. Docker `insecure-registries` 含 `192.168.22.24`（Harbor 仅 HTTP）
2. 已执行：`docker login 192.168.22.24`
3. 存在 `/root/.docker/config.json`（Agent 以 root 跑、挂这份文件）
4. 能访问 Forgejo 与 Harbor

### 5.3 为何不用 Woodpecker Secret 存 Harbor 密码

也可以用 `from_secret: harbor_user/password`。当前为减少 Secret 配置，改为挂载宿主 login 文件。两种等价；Secret 方式更适合多机 Agent、不想共享宿主导航凭证的场景。

---

## 六、触发与排错

### 触发

```bash
git push origin V5.0.14
# 或打 tag / 在 Woodpecker UI 手动跑
```

查看：http://192.168.22.24:8000

### 常见错误

| 报错 | 原因 | 处理 |
|------|------|------|
| `Insufficient trust level to use volumes` | 未信任 Volumes | 仓库 Settings → Trusted → Volumes |
| `secret "harbor_user" not found` | YAML 仍 `from_secret` 且未建 Secret | 改用挂载 config.json，或补 Secret |
| `http: server gave HTTP response to HTTPS client` | 宿主未配 insecure-registries | 配 `192.168.22.24` 后重启 Docker |
| `bash: not found` | 忘了 `apk add bash` | 保留该命令 |
| Webhook 失败 / 不触发 | Forgejo `ALLOWED_HOST_LIST` 未含 private | 需 `external,loopback,private`；URL 建议 `http://woodpecker-server:8000/api/hook?...` |

### 本地只验证脚本（不跑 CI）

```bash
PUSH_TO_HARBOR=true bash build.sh . V5.0.14
# 或
PUSH_TO_HARBOR=false bash build.sh . V5.0.14
```

---

## 附：一张图记住 `apk`

```text
.woodpecker.yml
  └─ step image = docker:27-cli   ← Alpine
        └─ apk add bash           ← 给这个 Alpine 装 bash
              └─ bash build.sh
                    └─ docker build -f Dockerfile.dcp
                          └─ FROM aif_tomcat_base   ← 业务镜像，与 apk 无关
```
