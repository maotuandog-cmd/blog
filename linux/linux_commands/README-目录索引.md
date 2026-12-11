# linux_commands 目录索引 (MOC)

定位: Linux 常用命令的使用说明 — 一个命令一篇笔记,速查为主
与同级目录的分工:

  linux_commands/      单一命令的速查 (本目录)
  linux_/              GDB 工具专题 (9 章详解,linux_commands/gdb 命令.md 是入口)
  linux_perform/       故障排查 + 性能实战 (CPU / IO / 内存 / 网络)
  linux_stress_test/   压测 / 选型验证 (存储介质选型 + A-F 六大类)

================================================================
文件索引
================================================================

网络类
  ip.md            iproute2 的 ip 命令 (接口/地址/路由/ARP/策略路由)
  nmcli.md         NetworkManager CLI (RHEL/欧拉/Fedora/带NM的Ubuntu)
  nmtui.md         NetworkManager 文本界面 (openEuler 24 网卡激活)
  ipcs.md          System V IPC 设施查看 (共享内存/消息队列/信号量)
  ss.md            Socket Statistics (netstat 现代替代)
  tcpdump.md       命令行抓包 (libpcap,过滤/保存/wireshark 联动)

服务管理
  systemctl 和 ufw.md   systemd 服务管理 + ufw 防火墙前端

虚拟化 / 远程
  KVM虚拟机无法访问局域网IP修复.md   KVM 网络故障案例
  xfreerdp 和 kvm 网络.md           xfreerdp 远程桌面 + KVM 跨主机 VM
  kvm/Rocky 10.2 KVM 安装实录.md    无人值守装 Rocky 10.2 (NAT/100G/16G/4C)全过程+踩坑
                                     含 kvm.sh 工作流脚本(克隆/安装/回收虚拟机)
  kvm/virt-manager 打不开 - conda 抢占 python3 导致 PyGObject 缺失.md
                                     GUI 程序秒退排查范式：env python3 shebang 被 conda 抢占
                                     import gi 失败;解法=conda 加 .pth 复用系统 gi

调试器
  gdb 命令.md    GNU Debugger 命令速查 (本批新建,linux_/gdb-* 是详尽版)

================================================================
hermes&claude/ 子目录
================================================================

  hermes&claude/可用方案-轻量AI运维.md
      【推荐】可落地：SSH 别名 + 巡检脚本 + systemd + Hermes 日报（MiniMax）
  hermes&claude/Claude与Hermes使用建议.md
      分工与选型摘要
  hermes&claude/clude hermes 使用建议 （chatgpt建议）.md
      ChatGPT 长草稿归档入口（勿当手册）

================================================================
常用功能/ 子目录
================================================================

  常用功能/三员分立.md              三员分立(系统管理员/安全/审计)相关
  常用功能/常用功能.md              杂项常用功能集合

================================================================
零碎文件 (来自早先记录)
================================================================

  linx命令.md                                Linux 常用问题排查命令 (误拼为 linx, 原意 "linux")
  企业微信OAuth回调证书不匹配排查.md  企业微信证书不匹配排查
  查看系统中所有已经设置为开机自启.md  systemd enabled 服务查询
  滤掉以#开头.md                       grep 过滤 # 开头行的几种方法
  编译时,隐藏ssh版本.md                sshd 编译时隐藏版本信息

================================================================
按主题归类的快速跳转
================================================================

想查网络配置
  ip / nmcli / nmtui                 → 见"网络类"

想查网络连接 / 抓包
  ss / tcpdump                        → 见"网络类"

想管理服务 / 防火墙
  systemctl 和 ufw                    → 服务管理

想调试 C/C++ 程序
  gdb 命令.md                          → 速查入口
  linux_/gdb-*.md                       → 详尽 9 章

想排查故障
  linux_perform/CPU/  /内存/  /IO/   → 实战案例

想压测 / 选型
  linux_stress_test/                   → 存储压测 + A-F 类

================================================================
更新日志
================================================================

  2026-09-07  新增 gdb 命令.md (速查版,与 linux_/gdb-*.md 详尽版互补)
              新增本 README-目录索引.md
  2026-10-26  新增 kvm/Rocky 10.2 KVM 安装实录.md (无人值守装 ISO 全流程与踩坑)
              补充 kvm.sh 工作流脚本(创建/克隆/回收虚拟机)与克隆模式三个坑