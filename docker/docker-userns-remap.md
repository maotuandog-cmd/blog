# Docker User Namespace Remapping（用户命名空间重映射）

## 1. 概述

**User Namespace Remapping**（`userns-remap`）是 Docker 提供的一项安全特性，用于将容器内的用户（包括 root）映射到宿主机上的**非特权高位 UID/GID**。

即使容器内进程以 root 身份运行，在宿主机上也只是一个普通的高位 UID，不具备宿主机 root 权限，从而有效降低容器逃逸后的危害。

> **注意**：启用 `userns-remap` 后，Docker 守护进程本身仍然以 root 运行。如果希望守护进程也非 root，需要使用 Rootless 模式。

## 2. 工作原理

### 2.1 核心机制

Linux 的 User Namespace 允许在容器内看到的 UID/GID 与宿主机实际 UID/GID 不同。

Docker 通过 `/etc/subuid` 和 `/etc/subgid` 文件为指定用户分配一段**从属 UID/GID 范围**（subordinate IDs）。

示例（`/etc/subuid`）：

```
dockremap:231072:65536
```

含义：
- 用户 `dockremap` 被分配从 `231072` 开始的 65536 个 UID
- 容器内的 UID `0`（root）→ 宿主机 UID `231072`
- 容器内的 UID `1` → 宿主机 UID `231073`
- 以此类推

### 2.2 映射关系示意

| 容器内 UID | 宿主机实际 UID | 宿主机权限 |
|------------|----------------|------------|
| 0 (root)   | 231072         | 无特权     |
| 1          | 231073         | 无特权     |
| 1000       | 232072         | 无特权     |

容器内进程如果尝试逃逸，在宿主机上只是一个不存在的普通高位 UID，无法获得宿主机权限。

## 3. 启用方法

### 3.1 修改 Docker 配置

编辑 `/etc/docker/daemon.json`：

```json
{
  "userns-remap": "default"
}
```

- `"default"`：Docker 自动创建 `dockremap` 用户并配置映射
- 也可以指定已有用户，例如 `"userns-remap": "testuser"` 或 `"testuser:testuser"`

### 3.2 重启 Docker

```bash
systemctl restart docker
```

### 3.3 验证配置

```bash
# 查看 dockremap 用户
id dockremap

# 查看映射范围
grep dockremap /etc/subuid
grep dockremap /etc/subgid

# 查看存储目录（示例）
ls -ld /var/lib/docker/231072.231072/
```

启用后，原有镜像和容器层会被隔离到新的子目录中，之前的镜像需要重新拉取。

## 4. 对容器的影响

### 4.1 默认行为

启用后，**所有新容器**默认都使用用户命名空间隔离。

### 4.2 对单个容器禁用

某些场景需要关闭（例如特权容器）：

```bash
docker run --userns=host ...
```

> 注意：即使使用 `--userns=host`，镜像层的文件所有权仍然是重映射后的 UID，可能导致容器内 `sudo`、setuid 程序等行为异常。

## 5. 已知限制

以下功能与 `userns-remap` **不兼容**：

| 功能 | 说明 |
|------|------|
| `--pid=host` | 共享宿主机 PID 命名空间 |
| `--network=host` | 共享宿主机网络命名空间 |
| `--privileged` | 特权模式（需同时加 `--userns=host`） |
| 部分外部存储驱动 | 不支持用户映射的 volume driver |
| `mknod` | 容器内 root 也无法创建设备节点 |

### 其他注意事项

- **绑定挂载（bind mount）**：宿主机目录的权限需要提前调整，否则容器内可能无法读写。
- **启用时机**：建议在新安装的 Docker 上启用。已有数据会被隔离，关闭该功能后也无法直接访问之前创建的资源。
- **范围不能重叠**：`/etc/subuid` 和 `/etc/subgid` 中的范围不能重叠，否则可能产生安全问题。

## 6. 安全价值与风险

### 6.1 安全价值

- 容器内 root ≠ 宿主机 root
- 大幅降低容器逃逸后的影响
- 符合最小权限原则
- 对防御特权提升类攻击有明显帮助

### 6.2 潜在风险与代价

| 风险/代价 | 说明 |
|-----------|------|
| 兼容性问题 | 部分需要真实 root 权限或宿主命名空间的容器无法正常运行 |
| 文件权限复杂 | bind mount、卷的权限需要手动协调 |
| 调试困难 | 宿主机上看到的 UID 与容器内不一致，排障时容易混淆 |
| 存储隔离 | 启用后原有镜像/容器不可直接使用 |
| 性能影响 | 极小，通常可忽略 |

## 7. 与 Rootless 模式对比

| 对比项 | userns-remap | Rootless 模式 |
|--------|------------------|---------------|
| Docker 守护进程运行身份 | **root** | **普通用户** |
| 容器内 root 映射 | 映射到宿主机高位非特权 UID | 映射到宿主机高位非特权 UID |
| 安装方式 | 修改 `daemon.json` 后重启 | 需要单独安装 rootless 组件（`dockerd-rootless-setuptool.sh`） |
| 网络实现 | 使用正常桥接网络 | 默认使用 `slirp4netns` 或 `lxc-user-nic`（用户态网络） |
| 端口映射 < 1024 | 支持 | 默认不支持（需额外配置） |
| 性能 | 接近原生 | 网络性能略低（用户态网络栈） |
| 存储驱动 | 支持 overlay2 等 | 支持，但有部分限制 |
| `--privileged` | 不支持（除非 `--userns=host`） | 不支持 |
| host 网络 / PID | 不支持 | 不支持 |
| cgroup 支持 | 完整 | 需要额外配置（cgroup v2 + systemd 等） |
| 安全性 | 容器逃逸后无宿主机 root | **守护进程 + 容器都无 root**，安全性更高 |
| 适用场景 | 想快速加固现有 rootful Docker | 对安全要求极高、可接受一定限制的环境 |
| 迁移成本 | 较低 | 较高（需重装或迁移） |

### 简要选择建议

- **只想让容器内 root 变成非特权用户**，同时尽量保持兼容性和性能 → 使用 **userns-remap**。
- **希望连 Docker 守护进程都不以 root 运行**，追求更高隔离 → 使用 **Rootless 模式**。
- 两者可以结合理解：Rootless 模式本质上也依赖用户命名空间，但把守护进程也放进了非 root 环境。

## 8. 适用场景建议

| 场景 | userns-remap | Rootless |
|------|----------------|----------|
| 多租户环境、公有云 | 强烈推荐 | 推荐（如可接受网络限制） |
| 运行不可信镜像 | 推荐 | 强烈推荐 |
| 内部服务、完全可控镜像 | 可选 | 可选 |
| 需要 `--privileged` 或 host 网络 | 不适合 | 不适合 |
| 对网络性能敏感 | 更合适 | 需评估 |
| 快速在现有环境加固 | 更合适 | 迁移成本高 |

## 9. 总结

| 项目 | userns-remap | Rootless |
|------|----------------|----------|
| 守护进程权限 | root | 普通用户 |
| 容器 root 权限 | 非特权高位 UID | 非特权高位 UID |
| 配置难度 | 低 | 中高 |
| 兼容性 | 较好 | 限制较多 |
| 安全等级 | 高 | 更高 |
| 推荐场景 | 大多数生产加固 | 高安全要求场景 |

User Namespace Remapping 是 Docker 安全加固中非常有效且易于落地的一项措施。  
如果安全要求进一步提高，可在此基础上评估迁移到 Rootless 模式。

