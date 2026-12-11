 `glibc` 是 Linux 系统中非常核心的基础组件。它不仅仅是一个 C 语言运行库，还承担着 Linux 应用程序与操作系统之间很多基础功能的衔接工作。

你问的这个问题很有意思：为什么 glibc 还会做 DNS 解析？它不是一个 C 语言运行库吗？

核心原因是：DNS 解析本身也是操作系统提供给应用程序的一项基础服务，而 glibc 提供了应用程序调用这项服务的标准接口。

## 一、glibc 主要负责什么？

glibc 全称 GNU C Library，是 GNU 项目的 C 标准库实现。

它处于应用程序和 Linux 内核之间：

应用程序

PostgreSQL、Nginx、Redis、SSH、Python

调用标准库函数

glibc（GNU C Library）

文件操作、内存管理、进程管理、网络解析、线程等

Linux Kernel

系统调用、网络协议栈、进程调度、内存管理

硬件资源

CPU、内存、磁盘、网卡

glibc 主要提供以下功能：

|功能|常见接口|作用|
|---|---|---|
|内存管理|malloc/free|申请和释放内存|
|文件操作|fopen/read/write|文件读写|
|进程管理|fork/exec|创建和执行进程|
|线程管理|pthread_create|多线程操作|
|网络解析|getaddrinfo|域名解析|
|时间管理|time/clock_gettime|时间操作|
|字符串处理|strcpy/strlen|字符串操作|
|用户身份|getpwnam/getgrnam|查询用户和用户组|

注意：glibc 不是 Linux 内核，也不是所有功能都由它自己实现。它主要提供用户空间的标准接口和实现。

## 二、为什么 glibc 会参与 DNS 解析？

这里要区分两个概念：

- DNS 协议：负责将域名解析为 IP 地址。
    
- DNS Resolver：负责向应用程序提供域名解析服务。
    

glibc 实现了 Linux 常用的 NSS（Name Service Switch）和 Resolver 机制。

例如 PostgreSQL 连接数据库时：

```
psql -h db.example.com -U postgres
```

程序需要先把：

```
db.example.com
```

转换成：

```
192.168.1.100
```

这个过程通常会经过 glibc 的 `getaddrinfo()`。

实际调用过程大致如下：

PostgreSQL / 应用程序

getaddrinfo("db.example.com")

glibc NSS

根据 /etc/nsswitch.conf 决定查询顺序

files

/etc/hosts

dns

/etc/resolv.conf

DNS Resolver

发送 DNS 请求，通常使用 UDP/TCP 53 端口

DNS 服务器

返回域名对应的 IP 地址

这里有三个关键配置文件。

1. /etc/nsswitch.conf

```
cat /etc/nsswitch.conf
```

常见配置：

```
hosts: files dns
```

含义：

1. 先查询 `/etc/hosts`
    
2. 如果没有匹配，再查询 DNS
    

例如：

```
hosts: files dns myhostname
```

查询顺序就变成：

1. 本地 hosts
    
2. DNS
    
3. 本机主机名机制
    

4. /etc/resolv.conf

```
cat /etc/resolv.conf
```

例如：

```
nameserver 192.168.1.1
nameserver 8.8.8.8
search example.com
options timeout:2 attempts:2
```

这个文件告诉 Resolver：

- DNS 服务器地址
    
- 搜索域
    
- 超时时间
    
- 重试次数
    

3. /etc/hosts

```
cat /etc/hosts
```

例如：

```
192.168.1.100 db.example.com
192.168.1.101 redis.example.com
```

命中 hosts 后，通常不需要向 DNS 服务器发送请求。

## 三、为什么 PostgreSQL 的 log_hostname 会触发 DNS 解析？

这就和你前面 PostgreSQL 的配置优化联系起来了。

你之前配置：

```
log_hostname = on
```

这个参数会让 PostgreSQL 在记录客户端连接信息时，尝试将客户端 IP 地址反向解析成主机名。

例如客户端 IP：

```
192.168.1.50
```

可能反向解析为：

```
app-server-01.example.com
```

这个过程涉及反向 DNS 查询（PTR 记录）。

大致调用链：

```
PostgreSQL
    |
    v
获取客户端 IP
    |
    v
getnameinfo()
    |
    v
glibc NSS / Resolver
    |
    v
/etc/nsswitch.conf
    |
    v
DNS PTR 查询
    |
    v
返回客户端主机名
```

因此，如果 DNS 服务器响应慢，可能造成连接日志相关处理出现额外延迟。

对于你的数据库场景：

```
log_hostname = off
```

通常更合适。

这样可以避免 PostgreSQL 为日志中的客户端地址执行主机名解析。

注意：关闭它只是不再为了日志记录客户端主机名，并不代表 PostgreSQL 运行过程中完全不会进行 DNS 查询。其他功能仍可能调用名称解析接口。

## 四、如何验证 glibc 是否真的在进行 DNS 解析？

作为运维，推荐你用下面几个方法排查。

方法 1：strace 跟踪系统调用

```
strace -f -e trace=network \
  -p $(pidof postgres)
```

然后触发数据库连接，观察是否出现类似：

```
sendto(... sin_port=htons(53) ...)
recvfrom(...)
```

说明进程正在发送或接收 DNS 请求。

不过注意，DNS 查询也可能使用 TCP 53，且使用本地缓存服务时，看到的可能是发往本地 DNS Stub 的请求。

方法 2：tcpdump 抓包

```
tcpdump -i any -nn 'port 53'
```

如果要重点观察反向 DNS：

```
tcpdump -i any -nn 'udp port 53'
```

方法 3：查看 NSS 配置

```
grep '^hosts:' /etc/nsswitch.conf
```

方法 4：测试解析耗时

```
time getent hosts 192.168.1.50
```

这个命令可以测试系统 NSS 主机名解析路径，包括可能发生的反向 DNS 查询。

## 五、一个容易混淆的知识点

glibc 不等于 DNS 服务端，也不等于 DNS 客户端软件。

它主要是 DNS Resolver 的实现载体之一。

|组件|主要作用|
|---|---|
|glibc|提供 getaddrinfo、getnameinfo 等接口及 Resolver 实现|
|NSS|决定主机名从哪里查询|
|/etc/hosts|本地静态域名映射|
|/etc/resolv.conf|DNS 客户端配置|
|systemd-resolved|可选的本地 DNS 管理和缓存服务|
|BIND / CoreDNS|DNS 服务端软件|

我的建议： 在生产 Linux 和 PostgreSQL 环境中，应该特别关注 DNS 解析超时、反向解析、NSS 查询顺序和 DNS 缓存问题。这些问题有时会表现为数据库连接慢、SSH 登录慢、应用启动慢，而实际 SQL 性能完全正常。

这也是为什么运维排查数据库连接慢时，不能只盯着 PostgreSQL，还要检查操作系统的名称解析链路。