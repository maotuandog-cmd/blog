# 02 · TCP 与传输选型（蒸馏）

> 原文簇：06–17（连接 / 可靠 / 流控 / 拥塞 / BBR / 调优 / 诊断 / 现代扩展 / UDP / 可靠 UDP / SCTP / **选型**）  
> 索引入口：[网络工程](https://quant67.com/post/network/index.html) · 选型深文：[17 传输层选型](https://quant67.com/post/network/17-transport-selection/transport-selection.html)  
> 蒸馏 **2026-11-10** · 地图：[[00-总览与学习路线]] · 速查：[[98-决策树速查]]

## 1. 本簇回答什么

TCP 内部状态如何变成线上症状；拥塞与流控差在哪；何时该离开 TCP。

**不写**：拥塞控制论文推导全书；攻击型 SYN Flood 利用步骤（只保留防御坐标）。

## 2. TCP 状态机：值班高频

| 状态/现象 | 含义 | 优先动作 |
|-----------|------|----------|
| `TIME_WAIT` 多 | 主动关闭方正常残留 | 短连接过多？改连接复用；慎改 `tcp_tw_*` |
| `CLOSE_WAIT` 多 | **本端没 close** | 查应用泄漏，不是“调内核” |
| `SYN_RECV` 堆 | 半连接队列压力 | backlog / syn cookie / 对端扫描 |
| RST | 对端或中间盒拒绝/重置 | 分层找谁发的 RST |
| Send-Q / Recv-Q > 0 | 发送堵 / 应用读慢 | `ss -ti` 看 cwnd、rtt、retrans |

口诀：**CLOSE_WAIT 先怪应用；TIME_WAIT 先怪连接模式。**

## 3. 可靠、流控、拥塞（三件套）

```text
可靠传输：序号 + ACK + 重传（丢了要补）
流量控制：对端接收窗口 rwnd（别灌爆对端）
拥塞控制：本端 cwnd（别灌爆路径）
有效发送 ≈ min(cwnd, rwnd, 应用数据)
```

- 经典路径：慢启动 → 拥塞避免（AIMD）→ 丢包反应。  
- Linux 默认常见 **CUBIC**；长肥管道 / 浅缓冲可评估 **BBR**（以实测为准）。  
- 丢包时 TCP 单流 **队头阻塞**；HTTP/2 多流仍共享一条 TCP → 丢包可拖死整连接。

## 4. 调优方法论（先测后改）

三层约束：

1. `net.ipv4.tcp_*` 默认  
2. `net.core.*_max` 上限  
3. `setsockopt` 应用覆盖（仍受上限约束；设了 `SO_RCVBUF` 可能关掉自动调优）

流程：**基线（iperf3 / wrk / ss -s）→ 假设瓶颈 → 改一个旋钮 → 对比 → 回滚无效项。**

高频旋钮族（名称以本机 `sysctl` 为准）：缓冲区 `tcp_rmem/wmem` + `rmem_max/wmem_max`；队列 `somaxconn` / backlog；超时与 keepalive；`TCP_NODELAY`（小消息延迟）。

深读：[11 TCP 调优](https://quant67.com/post/network/11-tcp-tuning/tcp-tuning.html) · [12 TCP 诊断](https://quant67.com/post/network/12-tcp-diagnostics/tcp-diagnostics.html)

## 5. 传输选型四维

一句话：**TCP 安全牌 · UDP 自由度 · QUIC 低延迟+强制加密 · SCTP 多流多宿主但难部署。**

| 维度 | TCP | UDP | QUIC | SCTP |
|------|-----|-----|------|------|
| 建连（含加密） | TCP+TLS1.3 ≈ 2.5 RTT 量级 | 0 | **1 RTT**（0-RTT 可恢复） | 偏高 + 生态差 |
| 丢包影响 | 单流 HoL | 应用自定 | 流隔离 | 流隔离 |
| 可靠性 | 内置 | 自建 | 内置 | 内置 |
| 部署 | 最好 | 好（需自研） | 变好中（UDP/443 等） | NAT/防火墙差 |

### 场景捷径

| 场景 | 倾向 |
|------|------|
| Web / 通用 API | TCP（HTTP/1.1·2）或 QUIC（HTTP/3） |
| 实时游戏 / 可丢帧媒体 | UDP + 自研或可靠 UDP 框架 |
| 微服务内网 RPC | TCP + gRPC/HTTP2 常见；极端延迟再评 QUIC |
| 电信/特定多宿主 | 才认真看 SCTP |
| 移动弱网短连接 | 优先评估 QUIC |

扩展原文：[quic-part1](https://quant67.com/post/network/quic-part1/quic-part1.html) · [83 QUIC 生态](https://quant67.com/post/network/83-quic-ecosystem/quic-ecosystem.html)

## 6. 推荐原文子集

| 目的 | 篇目 |
|------|------|
| 握手/状态/TIME_WAIT | **06** |
| 重传语义 | 07 |
| 窗口 | 08 |
| CUBIC 系 | 09 → **10 BBR** |
| 调参/诊断 | **11、12** |
| 选型收束 | **17** |

## 7. 检查清单

- [ ] 能解释 cwnd vs rwnd  
- [ ] 看到 CLOSE_WAIT 知道查应用  
- [ ] 能说清 HTTP/2 为何仍受 TCP HoL 影响  
- [ ] 选型时同时问：延迟、可靠、部署、运维成本  

下一篇：[[03-DNS工程]]
