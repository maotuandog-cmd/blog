# WireGuard 使用指南

## 1. 概述

WireGuard 是一种现代、轻量、高性能的 VPN 协议，运行在内核态（Linux），加密强度高，配置相对简单。适合用来搭建站点到站点（Site-to-Site）或点到点的安全网络。

**典型适用场景**：
- 多地点服务器安全互通
- 远程安全访问内网机器（SSH、RDP 等）
- 替代传统 OpenVPN / IPSec

---

## 2. 基本架构建议

### 推荐拓扑：Hub-Spoke（中心辐射）

```text
Spoke A1 ──┐
Spoke A2 ──┼── Hub（有公网 IP 的 VPS） ── Spoke B
Spoke A3 ──┘
```

- **Hub**：一台有固定公网 IP 的服务器（如阿里云）
- **Spoke**：其他需要接入的机器
- 所有 Spoke 主动连接 Hub，通过 Hub 互相访问

这种架构最符合“部分节点没有公网 IP 或无法直连”的场景。

---

## 3. 配置要点

### 3.1 安装

**Ubuntu / Debian**
```bash
sudo apt update
sudo apt install -y wireguard
```

**Rocky Linux / RHEL**
```bash
sudo dnf install -y epel-release
sudo dnf install -y wireguard-tools
```

### 3.2 密钥生成（每台机器执行）

```bash
wg genkey | tee privatekey | wg pubkey > publickey
```

- `privatekey`：自己保管，写入配置文件
- `publickey`：需要交给对端配置

### 3.3 Hub 配置示例（`/etc/wireguard/wg0.conf`）

```ini
[Interface]
Address = 10.10.0.1/24
ListenPort = 51820
PrivateKey = <Hub私钥>
PostUp = sysctl -w net.ipv4.ip_forward=1
PostDown = sysctl -w net.ipv4.ip_forward=0

[Peer]
# Spoke A1
PublicKey = <A1公钥>
AllowedIPs = 10.10.0.11/32

[Peer]
# Spoke B
PublicKey = <B公钥>
AllowedIPs = 10.10.0.21/32
```

### 3.4 Spoke 配置示例

```ini
[Interface]
Address = 10.10.0.11/24
PrivateKey = <本机私钥>

[Peer]
PublicKey = <Hub公钥>
Endpoint = <Hub公网IP>:51820
AllowedIPs = 10.10.0.0/24
PersistentKeepalive = 25
```

### 3.5 启用与开机自启

```bash
sudo systemctl enable --now wg-quick@wg0
```

### 3.6 关键注意事项

- Hub 上必须开启 `net.ipv4.ip_forward=1`
- 每个 Peer 的 `AllowedIPs` 必须精确对应客户端的地址（通常用 `/32`）
- 云服务器安全组需放行 UDP 51820
- `PersistentKeepalive = 25` 建议在 NAT 环境下开启

---

## 4. 性能表现

| 项目 | 表现 |
|------|------|
| 带宽 | 高，通常可达到链路带宽的 80%～95% |
| 延迟 | 低，加密开销小 |
| CPU 占用 | 低 |
| 多客户端 | 中小规模（几十台以内）表现优秀 |
| 实际体验 | SSH 几乎无感，RDP 在 3～5 Mbps 以上较流畅 |

**适用带宽建议**（仅 SSH + 偶尔 RDP）：
- 3 Mbps：基本够用
- 10 Mbps 及以上：体验更舒适

---

## 5. 安全与风险

### 5.1 优点

- 使用现代加密套件（Noise 协议框架）
- 代码量小，审计相对容易
- 默认不响应无效数据包，扫描暴露面较小

### 5.2 潜在风险与应对

| 风险 | 等级 | 说明与建议 |
|------|------|------------|
| 私钥泄露 | 高 | 私钥等同于身份认证，严格保管，不要入库 |
| Hub 被攻破 | 中 | 中心节点权限丢失会影响整个虚拟网络，需做好系统加固 |
| AllowedIPs 配置过宽 | 中 | 避免随意使用 `0.0.0.0/0`，只放行必要网段 |
| 长期不更新 | 低 | 保持系统和 WireGuard 工具更新 |
| 密钥长期不轮换 | 低 | 可根据安全要求定期更换密钥对 |

### 5.3 加固建议

1. Hub 只开放必要的 UDP 端口
2. 各节点系统保持更新
3. 对 `wg0` 接口可额外配置防火墙规则
4. 定期检查 `wg show` 是否有异常连接
5. 私钥文件权限设为 `600`

---

## 6. 同类工具对比

| 工具 | 性能 | 配置难度 | 安全性 | 适用场景 | 备注 |
|------|------|----------|--------|----------|------|
| **WireGuard** | 极高 | 中 | 很高 | 长期稳定组网、高性能需求 | 推荐首选 |
| **Tailscale** | 高 | 极低 | 很高 | 快速组网、少运维 | 基于 WireGuard，有控制面 |
| **Headscale** | 高 | 中 | 很高 | 想自建 Tailscale 控制端 | 开源控制面 |
| **OpenVPN** | 中 | 高 | 高 | 传统环境、需要 TCP | 较重，性能一般 |
| **IPSec (strongSwan)** | 中高 | 高 | 高 | 企业级、兼容性要求高 | 配置复杂 |
| **frp** | 中 | 低 | 中 | 临时穿透、端口映射 | 不是真正的 VPN |
| **ligolo-ng** | 中 | 低 | 中 | 渗透测试隧道 | 偏红队用途 |
| **ZeroTier** | 高 | 低 | 高 | 类似 Tailscale 的组网 | 有官方控制面 |
| **Netbird** | 高 | 低 | 高 | 现代组网方案 | 基于 WireGuard |

### 简要选择建议

- **想要高性能 + 完全自己掌控** → WireGuard
- **想要快速上线、少配置** → Tailscale / Netbird
- **需要兼容老旧设备或必须用 TCP** → OpenVPN
- **只是临时打通几个端口** → frp
- **渗透测试场景** → ligolo-ng 等专用工具

---

## 7. 常用维护命令

```bash
# 查看状态
sudo wg show

# 重启接口
sudo systemctl restart wg-quick@wg0

# 查看日志
journalctl -u wg-quick@wg0 -e

# 临时关闭
sudo wg-quick down wg0
```

---

## 8. 总结

| 维度 | 评价 |
|------|------|
| 性能 | 优秀 |
| 安全性 | 高（注意密钥与 Hub 主机安全） |
| 配置复杂度 | 中等 |
| 资源占用 | 低 |
| 推荐指数 | ★★★★★（中小规模安全组网） |

WireGuard 适合作为长期、稳定、安全的虚拟网络方案。在仅用于 SSH 和偶尔远程桌面的场景下，资源消耗很低，现有低配云服务器即可满足需求。
