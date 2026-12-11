# DCP V5.0.14 镜像打包说明

> 仓库：`http://192.168.22.24:3000/maotuandog/dcp.git` 分支 `V5.0.14`  
> 与 Desktop / Woodpecker deb 打包无关  
> 流水线原理与 `apk` 说明：[[Woodpecker DCP 流水线配置与打包原理]]

---

## 基础镜像（Harbor）

| 用途 | 镜像 |
|------|------|
| Nginx | `192.168.22.24/jpsoft/aif_nginx_base:latest` |
| Tomcat | `192.168.22.24/jpsoft/aif_tomcat_base:latest` |

Harbor 仅 HTTP:80，推送/构建机需：

```json
{ "insecure-registries": ["192.168.22.24", "192.168.22.24:80"] }
```

---

## 仓库内文件

| 文件 | 作用 |
|------|------|
| `Dockerfile.nginx.dcp` | `FROM .../aif_nginx_base` → `COPY resources` |
| `Dockerfile.dcp` | `FROM .../aif_tomcat_base` → `COPY dcp` |
| `build.sh` | 本地一键打包 |
| `.woodpecker.yml` | CI：分支 `V5.0.14` push/tag/manual |
| `docs/packaging-V5.0.14.md` | 说明 |

---

## 本地打包（默认推 Harbor）

```bash
git clone -b V5.0.14 http://192.168.22.24:3000/maotuandog/dcp.git
cd dcp
docker login 192.168.22.24 -u admin -p '***'
bash build.sh . V5.0.14
```

本地产物：`aif_nginx_dcp` / `aif_dcp`（`V5.0.14` + `latest`）  
Harbor：`192.168.22.24/jpsoft/aif_nginx_dcp`、`…/aif_dcp`（同标签）

只打包不推送：`PUSH_TO_HARBOR=false bash build.sh . V5.0.14`

---

## CI 注意

Woodpecker 需：

1. 启用仓库 `maotuandog/dcp`
2. 允许 **Volumes**（挂 docker.sock）
3. Secrets：`harbor_user` / `harbor_password`
