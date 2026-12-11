# Docker Engine 安全机制总结

> 基于官方文档：[Docker Engine security](https://docs.docker.com/engine/security/)

Docker 安全性主要从以下四个维度考虑：

1. 内核本身的安全性及其对命名空间（Namespaces）和控制组（Cgroups）的支持
2. Docker 守护进程的攻击面
3. 容器配置中的潜在漏洞（默认配置或用户自定义）
4. 内核安全加固特性与容器的交互

---

## 1. 内核命名空间（Kernel Namespaces）

Docker 启动容器时会为其创建一组独立的命名空间，这是最基础的隔离手段。

- 容器内的进程无法看到或影响其他容器及宿主机的进程。
- 每个容器拥有独立的网络栈，默认不能直接访问其他容器的套接字或网卡。
- 容器之间可通过桥接网络相互通信（类似连接到同一台交换机的物理机），必要时可进一步限制。

命名空间技术自内核 2.6.15–2.6.26（2008 年）引入，设计借鉴了更早的 OpenVZ（2005 年），已经过长期生产环境验证，成熟度较高。

---

## 2. 控制组（Control Groups, cgroups）

cgroups 负责资源的计量与限制：

- 限制容器可使用的 CPU、内存、磁盘 I/O 等资源。
- 防止单个容器耗尽宿主机资源导致拒绝服务（DoS）。
- 在多租户环境（公有云/私有云 PaaS）中尤为重要，保障整体稳定性。

cgroups 代码始于 2006 年，于内核 2.6.24 合入，同样经过长期验证。

---

## 3. Docker 守护进程攻击面

Docker 守护进程默认以 root 身份运行（除非使用 Rootless 模式），因此需要特别注意：

### 主要风险

- 只有受信任的用户才能控制 Docker 守护进程。
- 容器可以挂载宿主机任意目录（包括 `/`），从而修改宿主机文件系统。
- 通过 API 动态创建容器时，必须严格校验参数，防止恶意构造。

### 防护措施

| 措施 | 说明 |
|------|------|
| 使用 Unix Socket | 默认通过 `/var/run/docker.sock` 通信，可借助文件系统权限控制访问 |
| 禁止未认证的 TCP 暴露 | 直接暴露 HTTP API 而不启用 TLS 会导致守护进程启动失败 |
| 启用 TLS | 如需远程访问 API，必须使用 HTTPS + 证书，并限制来源网络 |
| 优先使用 SSH | 可通过 `DOCKER_HOST=ssh://user@host` 或 SSH 隧道访问 |
| 镜像安全 | 镜像按内容哈希存储（Docker 1.10+），拉取时在 chroot 环境中解压 |

**建议**：在服务器上尽量只运行 Docker，其他服务放入容器中管理；保留必要的管理工具（如 SSH）即可。

---

## 4. Linux 内核能力（Capabilities）

Docker 默认采用**白名单**方式，只保留容器运行所需的最小能力集，其余全部丢弃。

### 典型被丢弃的能力

- 禁止挂载文件系统
- 禁止原始套接字（防止数据包伪造）
- 禁止创建设备节点、修改文件所有者、设置不可变属性等
- 禁止加载内核模块

即使攻击者在容器内获得 root，也难以对宿主机造成严重破坏。

**最佳实践**：进一步移除不需要的能力，仅保留应用明确需要的部分。可通过 `--cap-drop` 和 `--cap-add` 调整。

---

## 5. Docker Content Trust（内容信任）

Docker Engine 支持仅运行经过签名的镜像。

- 可在 `daemon.json` 中配置 trust pinning，只允许使用指定根密钥签名的仓库。
- 提供比单纯 CLI 更强的镜像签名强制校验能力。

---

## 6. 其他内核安全特性

Docker 默认启用 Capabilities，但不会干扰其他安全模块，可以叠加使用：

| 技术 | 说明 |
|------|------|
| **AppArmor** | Docker 自带模板，可直接使用 |
| **SELinux** | Red Hat 系发行版提供对应策略 |
| **GRSEC / PaX** | 增强内核安全检查与地址随机化，系统级生效 |
| **User Namespace** | Docker 1.10+ 支持，可将容器内 root 映射到宿主机非特权用户（`userns-remap`），默认不开启 |
| 自定义策略 | 可使用任意访问控制机制编写自己的策略 |

这些机制可与第三方工具结合，进一步加固容器，而无需修改 Docker 本身。

---

## 7. 结论与建议

- Docker 容器在默认配置下已经具备较好的安全性，尤其是容器内以非特权用户运行时。
- 可通过启用 AppArmor、SELinux、GRSEC、User Namespace 等方式增加额外防护层。
- 核心原则：
  1. 最小权限（Capabilities + 非 root 用户）
  2. 严格控制守护进程访问
  3. 叠加内核安全模块
  4. 仅运行可信/已签名镜像

---

## 参考

- [Docker Engine security 官方文档](https://docs.docker.com/engine/security/)
- [User namespace remapping](https://docs.docker.com/engine/security/userns-remap/)
- [Rootless mode](https://docs.docker.com/engine/security/rootless/)
