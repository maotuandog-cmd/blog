`dig`（Domain Information Groper）是 DNS 诊断的首选工具。掌握 dig 的高级用法是 DNS 故障排查的基础。
### 1基本使用
```
# 基本查询
dig example.com                    # 默认查 A 记录
dig example.com AAAA               # 查 AAAA 记录
dig example.com MX                 # 查 MX 记录
dig example.com ANY                # 查所有记录（某些服务器不支持）

# 指定 DNS 服务器
dig @8.8.8.8 example.com          # 使用 Google DNS
dig @1.1.1.1 example.com          # 使用 Cloudflare DNS
dig @ns1.example.com example.com  # 直接查权威服务器

# 输出控制
dig example.com +short             # 只显示结果
dig example.com +noall +answer     # 只显示 Answer Section
dig example.com +noall +comments   # 只显示 Header
dig example.com +noall +authority  # 只显示 Authority Section
dig example.com +noall +additional # 只显示 Additional Section
```

### 2 dig +trace：完整递归追踪
```
# 从根域名开始追踪解析过程
dig www.example.com +trace

# 输出解读:
# .                   518400  IN  NS  a.root-servers.net.
# .                   518400  IN  NS  b.root-servers.net.
# ...
# ;; Received 525 bytes from 127.0.0.1#53 in 1 ms
#
# com.                172800  IN  NS  a.gtld-servers.net.
# com.                172800  IN  NS  b.gtld-servers.net.
# ...
# ;; Received 1170 bytes from 198.41.0.4#53(a.root-servers.net) in 20 ms
#
# example.com.        172800  IN  NS  a.iana-servers.net.
# example.com.        172800  IN  NS  b.iana-servers.net.
# ;; Received 266 bytes from 192.5.6.30#53(a.gtld-servers.net) in 15 ms
#
# www.example.com.    86400   IN  A   93.184.216.34
# ;; Received 56 bytes from 199.43.135.53#53(a.iana-servers.net) in 25 ms

# 解析过程:
# 1. 问本地 DNS (127.0.0.1): . 的 NS 是谁？→ 根服务器列表
# 2. 问根服务器 (a.root-servers.net): com. 的 NS 是谁？
#    → a.gtld-servers.net 等
# 3. 问 com TLD (a.gtld-servers.net): example.com. 的 NS 是谁？
#    → a.iana-servers.net 等
# 4. 问权威服务器 (a.iana-servers.net): www.example.com 的 A 记录？
#    → 93.184.216.34

# 总延迟: 1 + 20 + 15 + 25 = 61ms（无缓存的冷查询）
# 有缓存时，递归解析器只需要 1-5ms
```

### 3 高级诊断

```
# 查看完整响应（包括所有 Section）
dig example.com A +noall +answer +authority +additional +comments
# 同时看到 Answer, Authority, Additional Section 和 Header

# 比较不同 DNS 服务器的响应
for ns in 8.8.8.8 1.1.1.1 9.9.9.9 223.5.5.5; do
    echo "=== $ns ==="
    dig @$ns example.com A +short +time=2
done

# 检查 TTL 递减
dig @8.8.8.8 example.com A | grep -E "^example"
# example.com.  21423  IN  A  93.184.216.34
sleep 10
dig @8.8.8.8 example.com A | grep -E "^example"
# example.com.  21413  IN  A  93.184.216.34
# TTL 减少了 10 秒 → 说明结果来自缓存

# 批量查询（从文件读取域名）
# domains.txt:
# example.com
# google.com
# github.com
dig -f domains.txt +short

# 反向查询
dig -x 8.8.8.8 +short
# dns.google.

# 查看 NSID（Name Server ID）— 识别回答你的是哪台服务器
dig example.com A +nsid
# NSID 选项会返回服务器标识（如果服务器支持）

# 测量查询时间
dig example.com A | grep "Query time"
# ;; Query time: 3 msec
```


### 4 CAA 记录

```
# CAA (Certification Authority Authorization) — 限制哪些 CA 可以颁发证书
dig example.com CAA +short
# 0 issue "letsencrypt.org"
# 0 issuewild "letsencrypt.org"
# 0 iodef "mailto:security@example.com"

# CAA 字段含义:
# issue:     允许颁发普通证书的 CA
# issuewild: 允许颁发通配符证书的 CA
# iodef:     证书颁发异常时的通知方式

# 没有 CAA 记录 → 任何 CA 都可以颁发证书
# 有 CAA 且不匹配 → CA 必须拒绝颁发
# CA 在颁发证书前会检查 CAA 记录（RFC 8659 要求）
```