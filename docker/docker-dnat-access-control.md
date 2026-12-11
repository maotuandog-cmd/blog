# Docker 端口映射（DNAT）外部访问控制

## 1. 问题描述

在使用 Docker 时，通过 `-p` 参数将容器端口映射到宿主机后，默认情况下**外部网络可以直接访问这些映射端口**。

即使宿主机防火墙（iptables / firewalld / ufw）只放行了 80、443 等端口，Docker 映射出来的其他端口（如 8080、3306、6379 等）仍然可能被外部直接访问。

### 典型现象

- 防火墙策略只允许 80/443
- 使用 `docker run -p 8080:80` 或 `docker run -p 3306:3306` 后
- 外部仍能直接访问宿主机的 8080、3306 端口
- 容器之间通信、宿主机本地访问正常

## 2. 问题原因

### 2.1 Docker 的端口映射实现方式

Docker 使用 **iptables DNAT** 实现端口映射：

1. 外部数据包到达宿主机
2. 在 `nat` 表的 `PREROUTING` 链中，Docker 将目标地址和端口改写为容器内部 IP 和端口（DNAT）
3. 数据包随后进入 `filter` 表的 `FORWARD` 链进行转发
4. 最终到达容器

### 2.2 为什么普通防火墙规则拦不住

| 规则位置 | 能否拦截 Docker 映射端口 | 原因 |
|----------|--------------------------|------|
| `INPUT` 链 | 不能 | 流量被 DNAT 后走 `FORWARD` 路径，不经过 `INPUT` |
| `FORWARD` 链末尾 | 效果不稳定 | Docker 会在 `FORWARD` 链前面插入自己的规则 |
| `DOCKER` 链 | 不推荐直接修改 | Docker 会动态管理，重启容器可能被覆盖 |
| **`DOCKER-USER` 链** | **可以** | Docker 官方预留的用户自定义链，优先级最高 |

Docker 在启动时会创建 `DOCKER-USER` 链，并确保它在 Docker 自身规则之前被执行。因此，**限制外部访问 Docker 映射端口的正确位置是 `DOCKER-USER` 链**。

## 3. 解决方式

### 3.1 目标

- 外部只能访问明确允许的端口（如 80、443）
- 其他 Docker 映射端口外部无法直接访问
- 不影响容器之间通信
- 不影响宿主机本地访问
- 不影响容器主动出站访问

### 3.2 推荐规则

```bash
# 将 eth0 替换为实际的外网网卡名称（可通过 ip a 或 ip route 查看）

# 1. 放行已建立的连接和相关连接（必须放在最前面）
iptables -I DOCKER-USER -m state --state RELATED,ESTABLISHED -j ACCEPT

# 2. 允许外部访问指定的映射端口（宿主机端口）
iptables -I DOCKER-USER -i eth0 -p tcp -m multiport --dports 80,443 -j ACCEPT

# 3. 拒绝外部访问其他所有流量（包括其他 Docker 映射端口）
iptables -I DOCKER-USER -i eth0 -j DROP
```

### 3.3 规则执行后检查

```bash
iptables -L DOCKER-USER -n -v --line-numbers
```

期望顺序大致为：

1. ACCEPT RELATED,ESTABLISHED
2. ACCEPT tcp dports 80,443（来自 eth0）
3. DROP（来自 eth0）

### 3.4 规则持久化

iptables 规则在重启后会丢失，推荐使用以下方式之一持久化：

**方式一：iptables-persistent（Debian/Ubuntu）**

```bash
apt install iptables-persistent
netfilter-persistent save
```

**方式二：自定义脚本 + systemd**

将规则写入脚本，在 Docker 服务启动后执行。

## 4. 涉及原理

### 4.1 数据包路径（外部访问映射端口）

```
外部客户端
    ↓
宿主机网卡（eth0）
    ↓
nat/PREROUTING（Docker DNAT：宿主机IP:映射端口 → 容器IP:容器端口）
    ↓
filter/FORWARD
    ↓
DOCKER-USER（用户规则在此生效）  ← 我们添加规则的位置
    ↓
DOCKER-FORWARD / DOCKER
    ↓
容器
```

### 4.2 DOCKER-USER 链的特点

- Docker 自动创建
- 在 Docker 自身过滤规则之前执行
- 适合添加自定义访问控制策略
- 不会被 `docker restart` 容器时覆盖（但 Docker 引擎重启后链会重建，规则需重新加载）

### 4.3 为什么加 `-i eth0`

- 只匹配从外网网卡进入的流量
- 容器间通信（通常走 docker0 或自定义网桥）不受影响
- 宿主机本地访问（走 lo 或本地路由）不受影响

### 4.4 RELATED,ESTABLISHED 的作用

- 允许已建立连接的回包通过
- 保证容器主动访问外网（拉取镜像、调用 API 等）时，返回流量不被 DROP 规则误伤

## 5. 可能的风险与注意事项

### 5.1 规则顺序错误

如果 DROP 规则排在 ACCEPT 之前，可能导致 80/443 也被拒绝。  
**务必使用 `-L --line-numbers` 检查最终顺序。**

### 5.2 未放行 ESTABLISHED,RELATED

容器出站访问外网时，回包可能被丢弃，导致容器无法正常联网。

### 5.3 网卡名称错误

云服务器、虚拟机的外网网卡不一定叫 `eth0`（可能是 `ens3`、`eth1`、`enp0s3` 等）。规则加错网卡会导致不生效或误伤。

### 5.4 规则未持久化

服务器或 Docker 重启后规则丢失，外部又可以访问所有映射端口。

### 5.5 与 firewalld / ufw 共存问题

- firewalld 和 ufw 也会操作 iptables/nftables
- 可能出现规则冲突或被覆盖
- 建议在使用 firewalld 时，优先考虑 `firewall-cmd --direct` 或确认最终生效的是 iptables 规则
- 生产环境建议统一用一种防火墙管理方式

### 5.6 IPv6 未同步限制

如果启用了 IPv6，仅设置 IPv4 的 iptables 规则不够，还需要对应配置 `ip6tables` 的 `DOCKER-USER` 链，否则外部可通过 IPv6 绕过。

### 5.7 动态端口映射场景

如果使用 `-p 随机端口:容器端口` 或编排工具动态分配宿主机端口，基于 `--dports` 的白名单方式维护成本较高，可考虑：

- 仅对已知需要暴露的服务做端口映射
- 结合源 IP 白名单（`-s`）进一步限制
- 使用反向代理（Nginx/Traefik）统一入口，减少直接映射

### 5.8 性能影响

`DOCKER-USER` 链规则数量过多或使用复杂匹配（如大量 `conntrack` 模块）时，可能对高并发转发性能产生轻微影响。正常几条规则可忽略。

## 6. 验证方法

### 6.1 外部访问测试

```bash
# 从外部机器测试（应成功）
curl http://宿主机公网IP:80

# 从外部机器测试其他映射端口（应失败/超时）
curl http://宿主机公网IP:8080
nc -zv 宿主机公网IP 3306
```

### 6.2 本地访问测试

```bash
# 在宿主机上执行（应成功）
curl http://127.0.0.1:8080
curl http://宿主机内网IP:8080
```

### 6.3 容器间访问测试

进入一个容器，访问另一个容器的服务（应成功）。

## 7. 总结

| 项目 | 说明 |
|------|------|
| 根本原因 | Docker 通过 DNAT + FORWARD 实现端口映射，绕过传统 INPUT 链防火墙规则 |
| 解决位置 | `DOCKER-USER` 链 |
| 核心思路 | 只允许外网网卡访问白名单端口，其余 DROP |
| 关键规则 | RELATED,ESTABLISHED 放行 + 指定端口 ACCEPT + 外网网卡 DROP |
| 主要风险 | 规则顺序、未持久化、网卡名错误、IPv6 遗漏、与 firewalld 冲突 |

通过在 `DOCKER-USER` 链中合理设置规则，可以在不影响容器正常通信的前提下，有效限制外部对非授权 Docker 映射端口的直接访问。



## 8 没有iptables持久化时的处理方式
如果没有 `iptables-persistent`、`netfilter-persistent` 这类工具，可以用下面几种方式让规则在重启后仍然生效。

### 方法一：systemd 服务（推荐）

创建一个服务，在 Docker 启动之后自动加载规则。

1. 把规则写成脚本：

```bash
sudo tee /usr/local/bin/docker-user-rules.sh > /dev/null << 'EOF'
#!/bin/bash
# 等待 docker 链创建完成
sleep 5

# 清空旧规则（可选，避免重复添加）
iptables -F DOCKER-USER 2>/dev/null

# 添加规则（按你的实际需求修改）
iptables -I DOCKER-USER -m state --state RELATED,ESTABLISHED -j ACCEPT
iptables -I DOCKER-USER -i eth0 -p tcp -m multiport --dports 80,443 -j ACCEPT
iptables -I DOCKER-USER -i eth0 -j DROP
EOF

sudo chmod +x /usr/local/bin/docker-user-rules.sh
```

2. 创建 systemd 服务：

```bash
sudo tee /etc/systemd/system/docker-user-rules.service > /dev/null << 'EOF'
[Unit]
Description=Apply Docker DOCKER-USER iptables rules
After=docker.service
Requires=docker.service

[Service]
Type=oneshot
ExecStart=/usr/local/bin/docker-user-rules.sh
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
EOF
```

3. 启用并启动：

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now docker-user-rules.service
```

### 方法二：利用 Docker 的 `--iptables=false` + 自己全管（不推荐新手）

关闭 Docker 自动管理 iptables，然后完全自己写规则。  
这种方式容易把容器网络搞坏，一般不建议，除非你很清楚自己在做什么。

### 方法三：rc.local（老系统可用）

如果系统还支持 `/etc/rc.local`：

```bash
# 在 exit 0 之前加入
sleep 10
/usr/local/bin/docker-user-rules.sh
```

然后确保 `rc-local.service` 是启用状态。

### 方法四：cron 定时检查（兜底）

```bash
# 每分钟检查一次，如果规则不存在就重新添加
* * * * * /usr/local/bin/docker-user-rules.sh >/dev/null 2>&1
```

这种方式简单粗暴，但能工作。

### 建议优先级

| 方法 | 推荐度 | 说明 |
|------|--------|------|
| systemd 服务 | 高 | 干净、可控、跟 Docker 启动顺序绑定 |
| cron | 中 | 实现快，适合临时用 |
| rc.local | 低 | 老系统才考虑 |
| 关闭 Docker iptables | 低 | 容易出问题 |

### 额外注意

- 把脚本里的 `eth0` 换成你真实的外网网卡。
- 如果机器有 IPv6，记得同步写一套 `ip6tables` 规则。
- 测试时可以先手动执行脚本，确认规则生效后再做成服务。

需要的话我可以根据你当前的系统（Ubuntu / CentOS / Debian 等）和网卡情况，给你一份可以直接复制使用的完整脚本。