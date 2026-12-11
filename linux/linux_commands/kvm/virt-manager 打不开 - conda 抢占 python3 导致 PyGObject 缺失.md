# virt-manager 打不开 — conda 抢占 python3 导致 PyGObject 缺失

**日期**:2026-11-22
**影响**:点击桌面「虚拟系统管理器」图标,程序启动即退出,**不弹任何窗口**。10:54 ~ 11:02 连续 5 次点击全部失败。同一桌面会话下 `virt-install` / `virt-clone` / `virt-xml` / `gdctl` / `wsdd` / `gnome-service-client` 等 **11 个程序**同样起不来。
**结论**:KVM 虚拟化后端**完全正常**,7 台虚机一台不少。故障 100% 在 GUI 启动环节——`#!/usr/bin/env python3` 的 shebang 被 Miniconda 的 python3 抢占,而 conda 的 `sys.path` 里没有 Ubuntu 的 `dist-packages`,导致 `import gi` 直接失败,进程还没走到建窗口就死了。

---

## 一、环境

| 项 | 值 |
|---|---|
| 宿主机 | ASUS TUF Gaming A15 FA506IC |
| 发行版 | Ubuntu 26.04.1 LTS (Resolute Raccoon) |
| 内核 | 7.0.0-43-generic |
| 桌面 | GNOME on Wayland(`gnome-shell --mode=ubuntu` + Xwayland `:0`) |
| 登录用户 | `maotuan` (uid 1000),已在 `libvirt` 组 |
| virt-manager | 1:5.1.0-1 (自带 GTK3,运行时 GTK 3.24.52) |
| libvirt | 12.0.0-1ubuntu5.6 |
| python3-gi | 3.56.2-1 |
| **系统 python** | `/usr/bin/python3` = **3.14.4** |
| **conda python** | `/home/maotuan/miniconda3/bin/python3` = **3.14.10** |

---

## 二、问题现象

桌面图标点下去,进程一闪而过,没有窗口、没有报错弹窗。日志里有记录:

```bash
journalctl --since "-2h" | grep -i virt-manager
```

```
11月 22 10:54:05 maotuan-ASUS-... virt-manager.desktop[9791]: Traceback (most recent call last):
11月 22 10:54:05 maotuan-ASUS-... virt-manager.desktop[9791]:   File "/usr/bin/virt-manager", line 5, in <module>
11月 22 10:54:05 maotuan-ASUS-... virt-manager.desktop[9791]:     from virtManager import virtmanager
11月 22 10:54:05 maotuan-ASUS-... virt-manager.desktop[9791]:   File "/usr/share/virt-manager/virtManager/virtmanager.py", line 13, in <module>
11月 22 10:54:05 maotuan-ASUS-... virt-manager.desktop[9791]:     import gi
11月 22 10:54:05 maotuan-ASUS-... virt-manager.desktop[9791]: ModuleNotFoundError: No module named 'gi'
```

> 关键点:**`import gi` 就炸了**,连 GTK 都还没初始化,所以界面上什么都看不到。

---

## 三、排查过程

### 1. 先排除 KVM 后端(结论:全部正常)

先确认不是虚机/KVM 的问题,避免走错方向:

```bash
ls -la /dev/kvm
# crw-rw----+ 1 root kvm 10, 232 Nov 22 10:59 /dev/kvm

lsmod | grep -Ei 'kvm|vhost|vmx'
# kvm_amd  262144  0
# kvm      1531904  1 kvm_amd
# irqbypass 16384  1 kvm
# ccp      192512  0 kvm_amd

grep -m1 -o -E 'vmx|svm' /proc/cpuinfo
# svm

systemctl status libvirtd
# ● libvirtd.service - libvirt legacy monolithic daemon
#   Active: active (running) since Sun 2026-11-22 10:59:45 CST

virsh --connect qemu:///system list --all
#  Id        名称          状态
#  -         k8s-master01   关闭
#  -         k8s-worker01   关闭
#  -         k8s-worker02   关闭
#  -         k8s-worker03   关闭
#  -         kali           关闭
#  -         rocky9-2       关闭
#  -         win11          关闭
```

`/dev/kvm`、`kvm_amd` 模块、CPU 虚拟化支持、libvirtd、7 台虚机——**全部正常**。
`/dev/kvm` 权限是 `root:kvm`,`maotuan` 在 `libvirt` 组,权限链路也没问题。

> **结论:后端无辜,问题在图形端。**

### 2. 复现:直接跑,拿到 traceback

```bash
virt-manager
# Traceback (most recent call last):
#   ...
#   File "/usr/bin/virt-manager", line 5, in <module>
#     from virtManager import virtmanager
#   File "/usr/share/virt-manager/virtManager/virtmanager.py", line 13, in <module>
#     import gi
# ModuleNotFoundError: No module named 'gi'
```

### 3. 关键对照:两个 python 的差别

```bash
/usr/bin/python3 -c "import gi; print('OK')"
# OK                                ← 系统 python 没问题

/home/maotuan/miniconda3/bin/python3 -c "import gi"
# ModuleNotFoundError: No module named 'gi'   ← conda python 找不到
```

再看 conda 的 `sys.path`:

```bash
/home/maotuan/miniconda3/bin/python3 -c "import sys; [print(p) for p in sys.path]"
# /home/maotuan/miniconda3/lib/python314.zip
# /home/maotuan/miniconda3/lib/python3.14
# /home/maotuan/miniconda3/lib/python3.14/lib-dynload
# /home/maotuan/miniconda3/lib/python3.14/site-packages
```

**没有 `/usr/lib/python3/dist-packages`**。而 `gi` 包(PyGObject)正装在那里:

```bash
dpkg -L python3-gi | grep '\.so'
# /usr/lib/python3/dist-packages/gi/_gi.cpython-314-x86_64-linux-gnu.so
# /usr/lib/python3/dist-packages/gi/_gi_cairo.cpython-314-x86_64-linux-gnu.so
```

> 注意 ABI 是 `cpython-314`,conda 恰好也是 3.14,所以**同一个 `.so` 是可以直接给 conda 用的**,只是路径没接上。

### 4. 那为什么跑的是 conda 的 python?

```bash
head -1 /usr/bin/virt-manager
#!/usr/bin/env python3
```

shebang 用的是 `env python3`,**谁在 PATH 里排前面就用谁**。看桌面会话的真实 PATH:

```bash
tr '\0' '\n' < /proc/$(pgrep -n gnome-shell)/environ | grep '^PATH='
# PATH=/home/maotuan/.cargo/bin:/home/maotuan/.local/bin:/home/maotuan/miniconda3/bin/:\
# /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:...
#                                     ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 在 /usr/bin 之前
```

`/home/maotuan/miniconda3/bin` 排在 `/usr/bin` **前面** → `env python3` 解析到 conda 的 python3.14 → conda 找不到 `gi` → 崩。

这条 PATH 是 `~/.bashrc` 里的 conda init 块加进去的:

```bash
# >>> conda initialize >>>
export PATH="/home/maotuan/miniconda3/bin:$PATH"
# <<< conda initialize <<<
```

而桌面会话从 `.desktop` 启动时也带着这份 PATH,所以**从终端和从图标启动,结果一样**。

### 5. 交叉验证:用系统 python 强拉

```bash
/usr/bin/python3 /usr/bin/virt-manager --version
# 5.1.0
```

再用真实会话 PATH 拉起 GUI,窗口确实出来了:

```bash
export PATH="/home/maotuan/.cargo/bin:/home/maotuan/.local/bin:/home/maotuan/miniconda3/bin/:\
/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/snap/bin"
export DISPLAY=:0 XAUTHORITY=/run/user/1000/.mutter-Xwaylandauth.QLH6Y3
setsid virt-manager &

readlink -f /proc/<pid>/exe
# /home/maotuan/miniconda3/bin/python3.14   ← 确认是 conda 的解释器在跑

xdotool search --name "virt-manager"
# win=20971521 name='virt-manager'      ← 窗口已映射到 :0
```

> 因为当时 conda 还够不着 `gi`,这条命令是**故意**用系统 python 跑的,用来证明「后端没问题、只是解释器选错了」。

---

## 四、根因

三个条件叠加,缺一不可:

```
① /usr/bin/virt-manager 的 shebang 是 #!/usr/bin/env python3   (跟随 PATH)
                    ↓
② 桌面会话 PATH 里 miniconda3/bin 排在 /usr/bin 前面          (conda init)
                    ↓
③ conda 的 sys.path 不含 /usr/lib/python3/dist-packages      (conda 隔离)
                    ↓
        import gi → ModuleNotFoundError → 进程秒退,无窗口
```

**一句话**:Ubuntu 的 PyGObject 装在系统 python 的地盘上,conda 的 python 看不见它;而 shebang 把解释器的选择权交给了 PATH,PATH 又被 conda 抢了先。

---

## 五、解决方案

### 方案选择

| 方案 | 做法 | 优点 | 缺点 |
|---|---|---|---|
| A ✅ 采用 | conda 加 `.pth` 复用系统 `gi` | 一次修好全部 11 个程序;apt 升级不会覆盖 | Ubuntu 的 python3-* 包会进入 conda 环境 |
| B | 把 `/usr/bin` 下 shebang 全改成 `#!/usr/bin/python3` | 不污染 conda | dpkg 管理的文件,apt 升级会还原 |
| C | 放 `~/.local/bin/virt-manager` 包装脚本 | 改动最小 | 只修 virt-manager 一个 |
| D | 桌面会话 PATH 移除 conda | 最彻底 | 图形程序里就调不到 conda 了 |

选 **A**,因为用户本身重度依赖 conda(有 `cosyvoice`、`cosyvoice-local` 等环境),不能动它的 PATH;而 `.pth` 是 conda 官方支持的 `sys.path` 扩展机制,追加在**末尾**,不改变 conda 自身包的优先级。

### 实际操作

```bash
# 新建 .pth,把 Ubuntu 的 dist-packages 追加进 conda 的 sys.path
cat > /home/maotuan/miniconda3/lib/python3.14/site-packages/ubuntu-dist-packages.pth <<'EOF'
/usr/lib/python3/dist-packages
EOF

chown maotuan:maotuan /home/maotuan/miniconda3/lib/python3.14/site-packages/ubuntu-dist-packages.pth
chmod 644 /home/maotuan/miniconda3/lib/python3.14/site-packages/ubuntu-dist-packages.pth
```

`.pth` 文件里**不含 `import` 的一行会被当作路径**,由 `site` 模块追加进 `sys.path`。

### 验证

```bash
/home/maotuan/miniconda3/bin/python3 -c "import sys; [print(p) for p in sys.path]"
# /home/maotuan/miniconda3/lib/python314.zip
# /home/maotuan/miniconda3/lib/python3.14
# /home/maotuan/miniconda3/lib/python3.14/lib-dynload
# /home/maotuan/miniconda3/lib/python3.14/site-packages      ← conda 自己的,仍然在前
# /usr/lib/python3/dist-packages                            ← Ubuntu 的,追加在末尾
```

conda 优先、Ubuntu 兜底,正是想要的顺序。

| 验证项 | 结果 |
|---|---|
| conda python `import gi` | ✅ gi 3.56.2 / GTK 3.24 |
| `sys.path` 顺序 | ✅ conda `site-packages` 仍在前,自身包优先级不变 |
| 真实会话 PATH 端到端拉起 GUI | ✅ 解释器 = conda python3.14,窗口 `virt-manager` 已映射到 `:0` |
| `virt-install` / `virt-clone` / `virt-xml` | ✅ 均返回 5.1.0 |
| `gdctl` / `wsdd` / `gnome-service-client` | ✅ 恢复正常 |

> 验证时确认过:`base` conda 环境里没有 numpy,但这**不是本次改动引起的**——`.pth` 只往 `sys.path` 尾部追加路径,不可能移除已有包,base 环境本来就没装 numpy。`cosyvoice`、`cosyvoice-local` 两个环境不受影响。

---

## 六、影响范围

`#!/usr/bin/env python3` 的程序在本机会被 conda 抢走解释器,共 **11 个**(均已随本次修复恢复):

```
/usr/bin/apt_hook_ubuntu_virt
/usr/bin/gdctl
/usr/bin/gnome-service-client
/usr/bin/mesa-overlay-control.py
/usr/bin/mesa-screenshot-control.py
/usr/bin/ubuntu_virt_helper
/usr/bin/virt-clone
/usr/bin/virt-install
/usr/bin/virt-manager
/usr/bin/virt-xml
/usr/bin/wsdd
```

(`/usr/bin/X11/` 下还有一份同名软链,指向同一批文件。)

---

## 七、遗留风险与维护提醒

⚠️ **`.pth` 路径绑死了 `python3.14` 目录**。如果 Miniconda 升级导致 Python 版本变化,这个文件会变成孤儿文件,`import gi` 在 conda 下会**重新失效**,症状跟这次一模一样。

```bash
# 升级 conda / 换 python 版本后,自查一下:
ls /home/maotuan/miniconda3/lib/python3.14/site-packages/ubuntu-dist-packages.pth
/home/maotuan/miniconda3/bin/python3 -c "import gi; print('OK')"
```

若版本变了,在新的 `python3.X/site-packages/` 下重建同名 `.pth` 即可。

---

## 八、通用排查方法(可复用)

以后遇到「图形程序点开就没反应」,按这个顺序查,别一上来就怀疑应用本身:

```bash
# 1. 拿 traceback——GUI 程序不弹窗,但日志里一定记着
journalctl --since "-1h" | grep -iE '<程序名>'

# 2. 看这个程序实际用了哪个解释器
head -1 /usr/bin/<程序名>                       # shebang 是不是 env python3
readlink -f /proc/<pid>/exe                     # 跑起来实际是谁

# 3. 对比 PATH 顺序,看有没有第三方解释器插队
echo $PATH | tr ':' '\n' | head -20
tr '\0' '\n' < /proc/$(pgrep -n gnome-shell)/environ | grep '^PATH='

# 4. 比对两个解释器的 sys.path 差异
/usr/bin/python3 -c "import sys; print(sys.path)"
<第三方解释器> -c "import sys; print(sys.path)"

# 5. 用系统解释器强拉,验证「是解释器的问题还是应用的问题」
/usr/bin/python3 /usr/bin/<程序名>
```

**判断口诀**:`ModuleNotFoundError` + `env python3` shebang + PATH 里有第三方解释器 = 解释器被抢占,跟应用本身无关。

---

## 相关笔记

- [[Rocky 10.2 KVM 安装实录]]
- [[KVM虚拟机无法访问局域网IP修复]]
- [[xfreerdp 和 kvm 网络]]
- [[03-KVM四节点集群部署手册]]
