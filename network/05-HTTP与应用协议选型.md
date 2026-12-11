# 05 · HTTP 与应用协议选型（蒸馏）

> 原文簇：30–42（HTTP/1.1·2、缓存、Cookie、压缩、安全头、调试、WS、gRPC、SSE、MQTT、**选型**、WebTransport）  
> 选型深文：[41 协议选型](https://quant67.com/post/network/41-protocol-selection/protocol-selection.html) · 扩展：[http3](https://quant67.com/post/network/http3/http3.html)  
> 蒸馏 **2026-11-10** · [[00-总览与学习路线]] · [[98-决策树速查]]

## 1. 本簇回答什么

HTTP 版本差异如何变成性能与排障差异；REST / gRPC / GraphQL / WebSocket 如何按**通信模式**选型。

**不写**：框架教程；GraphQL schema 设计全书。

## 2. HTTP 版本工程差

| 版本 | 关键工程点 |
|------|------------|
| HTTP/1.1 | 持久连接；管线化基本不可用；**队头阻塞**；常靠多连接 |
| HTTP/2 | 二进制帧、多流、HPACK；仍跑在单 TCP 上 → **TCP 丢包 HoL** |
| HTTP/3 | 跑在 QUIC 上；消除 TCP HoL；部署看 UDP 与生态 |

缓存：`Cache-Control`、条件请求（ETag/Last-Modified）决定 CDN/浏览器命中。  
压缩：gzip / Brotli / zstd —— CPU vs 体积；已加密大实体收益下降。  
安全头：CORS / CSP / HSTS 是浏览器策略面，配错表现为“前端怪网络”。

## 3. 应用协议定位

| 协议 | 设计目标 | 模式 |
|------|----------|------|
| REST | 资源统一接口、缓存友好 | 请求/响应 |
| gRPC | 强类型、高效服务间 RPC | 请求/响应 + 流 |
| GraphQL | 客户端塑形查询 | 请求/响应 |
| WebSocket | 全双工长连接 | 双向消息 |
| SSE/长轮询 | 服务端推轻量解法 | 单向推 / 模拟推 |
| MQTT | IoT QoS 与弱网 | 发布订阅 |

## 4. 选型决策（压缩版）

1. **要双向低延迟推送？** → WebSocket（或 MQTT IoT）；只下行可先 SSE。  
2. **浏览器公开 API、要 CDN/缓存？** → REST（或 GraphQL 作 BFF，注意缓存难度）。  
3. **内网服务间、强契约、流式？** → gRPC（注意网关与浏览器支持边界）。  
4. **基础设施约束**：公司只熟 Nginx？gRPC/H2 要确认链路；Mesh 场景 Envoy 更顺。

混合很常见：对外 REST + 对内 gRPC + 实时通道 WS。

## 5. 调试入口

```bash
curl -vI https://example.com/
curl --http2 -s -o /dev/null -w '%{http_version}\n' https://example.com/
# 代理/抓包排明文 HTTP 头；HTTPS 需合法中间人调试环境（自有流量）
```

深读：[36 HTTP 调试](https://quant67.com/post/network/36-http-debugging/http-debugging.html)

## 6. 推荐原文子集

| 目的 | 篇目 |
|------|------|
| H1 队头阻塞 | **30** |
| H2 帧/流 | **31** |
| 缓存 | 32 |
| 选型收束 | **41** |
| gRPC / WS | 38 / 37 |

## 7. 检查清单

- [ ] 能说清 H2 与 H3 对 HoL 的差异  
- [ ] 选型先问通信模式再问“谁更快”  
- [ ] 缓存与 Cookie 安全属性分开记  
- [ ] 浏览器 vs 服务间 两条决策路径  

下一篇：[[06-诊断方法论与工具链]]
