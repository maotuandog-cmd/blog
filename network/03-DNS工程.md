# 03 · DNS 工程（蒸馏）

> 原文簇：18–23（协议 / 解析链 / 性能 / DNSSEC / 加密 DNS / **排障**）  
> 排障深文：[23 DNS 故障排查](https://quant67.com/post/network/23-dns-troubleshooting/dns-troubleshooting.html)  
> 蒸馏 **2026-11-10** · [[00-总览与学习路线]]

## 1. 本簇回答什么

DNS 是应用层“隐形 RTT”；缓存层级与 TTL 策略如何影响可用性；超时、SERVFAIL、劫持如何分层拆。

**不写**：权威区文件语法全书；攻击利用细节。

## 2. 解析链路坐标

```text
应用 → stub（/etc/resolv.conf、nscd/systemd-resolved）
     → 递归解析器（公司 DNS / 公网 1.1.1.1 等）
     → 权威（TLD → 域名权威）
```

| 层级 | 常见故障表象 |
|------|----------------|
| stub / 本机缓存 | 单机异常、改 hosts 生效慢 |
| 递归 | 大面积超时、SERVFAIL |
| 权威 | 仅该域名失败、NS 不一致 |
| 路径/防火墙 | 53/UDP 不通；TCP 53 未放行导致截断失败 |

## 3. 工程旋钮

- **TTL**：短 TTL 利于切换、利于打满递归；长 TTL 利于缓存命中、不利于应急切流。  
- 预取 / 本地缓存：降尾延迟，但要接受陈旧窗口。  
- DNSSEC：信任链完整才有意义；验签失败表现为解析失败，需区分“坏链”与“中间盒捣包”。  
- DoH/DoT/DoQ：加密通道与运维可见性的权衡；企业环境要明确出口策略。

## 4. 排障最小路径

1. 对比：`dig @127.0.0.53` vs `@递归` vs `@权威`  
2. 看响应码：NXDOMAIN / SERVFAIL / REFUSED / 超时  
3. 查是否只有 IPv6/AAAA 路径坏（双栈常见坑）  
4. 怀疑劫持：对比可信递归、查权威 NS、看是否被注入错误 A 记录  
5. 应用层：连接池是否缓存了旧 IP（DNS 通但业务仍打旧地址）

```bash
dig +norecurse example.com @<权威>
dig example.com @<递归>
getent hosts example.com
resolvectl status   # 若使用 systemd-resolved
```

## 5. 推荐原文子集

| 目的 | 篇目 |
|------|------|
| 报文与记录类型 | 18 |
| 递归/迭代/缓存 | **19** |
| TTL/预取 | 20 |
| 排障 | **23** |
| 加密 DNS | 22 |

## 6. 检查清单

- [ ] 能画出 stub→递归→权威  
- [ ] 能用换解析器对比缩小范围  
- [ ] 知道应用缓存 IP ≠ DNS TTL  
- [ ] 切流前算过 TTL 残留窗口  

下一篇：[[04-TLS与证书]]
