# Tauri 桌面客户端 deb / rpm 打包全流程

以「巨鹏软件客户端」（项目目录 `aif-desktop-client`，Tauri 2 + Rust + Vite）为例，记录从零安装依赖、打包、安装测试到排错的完整过程。

- 适用：Ubuntu 24.04+ / Debian 12+（deb）、RHEL 9 / Rocky 9 / Alma 9（rpm）
- 架构：x86_64（amd64）；ARM（aarch64）见第九节
- 实测环境：Ubuntu 26.04 x86_64，deb 已打包、安装并启动成功；**rpm 本机尚未实际打包验证**

---

## 一、原理速览

```
源码（前端 TS + 后端 Rust）
   │  npm run build        → dist/（前端静态资源）
   │  cargo build --release → aif-desktop-client（ELF 二进制）
   │  tauri bundler         → 按 bundle 配置组装
   ▼
.deb（dpkg-deb） / .rpm（rpmbuild）
```

关键点：

1. **在哪个系统上编译，产物就绑定该系统的 glibc 版本**。在新系统上编译的包，放到旧系统上可能报 `GLIBC_2.xx not found`。所以要用「想支持的最老系统」做构建机。
2. Tauri 2 在 Linux 上用 **WebKitGTK 4.1** 做 WebView，运行和编译都离不开它。
3. **Debian 包名（`Package` 字段）只能用 ASCII**：小写字母、数字、`+ - .`。中文 `productName` 能打出包，但安装会失败。

---

## 二、准备构建机

### 1. 确认系统和架构

```bash
cat /etc/os-release | head -4
uname -m        # x86_64 → 出 amd64 包；aarch64 → 出 arm64 包
```

### 2. 安装系统编译依赖（需要 sudo）

```bash
sudo apt-get update
sudo apt-get install -y \
  libwebkit2gtk-4.1-dev \
  build-essential curl wget file \
  libxdo-dev libssl-dev \
  libayatana-appindicator3-dev librsvg2-dev \
  pkg-config patchelf dpkg-dev \
  rpm
```

| 包 | 用途 |
| --- | --- |
| `libwebkit2gtk-4.1-dev` | WebView 头文件和库（Tauri 2 硬依赖） |
| `build-essential` | gcc / make 等 |
| `libssl-dev` | HTTPS（reqwest 走 OpenSSL） |
| `libayatana-appindicator3-dev` | 系统托盘 |
| `libxdo-dev` | 全局快捷键（X11） |
| `librsvg2-dev` | 图标渲染 |
| `dpkg-dev` | `dpkg-scanpackages`（做 apt 仓库用） |
| `rpm` | 提供 `rpmbuild`，**在 Ubuntu 上打 rpm 必须装** |

> 在 Cursor/IDE 终端里如果 `sudo` 提示 `A terminal is required to authenticate`，可改用图形提权：
> `pkexec apt-get install -y ...`

验证：

```bash
pkg-config --modversion webkit2gtk-4.1          # 例：2.52.6
pkg-config --modversion ayatana-appindicator3-0.1
command -v rpmbuild
```

### 3. 安装 Rust（用户态，无需 sudo）

```bash
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y --default-toolchain stable
. "$HOME/.cargo/env"
rustc -V && cargo -V
```

项目要求 Rust ≥ 1.77。

### 4. 安装 Node.js 22（用户态）

```bash
mkdir -p ~/.local && cd /tmp
curl -fsSL https://nodejs.org/dist/v22.21.0/node-v22.21.0-linux-x64.tar.xz -o node22.tar.xz
tar -xJf node22.tar.xz
rm -rf ~/.local/node && mv node-v22.21.0-linux-x64 ~/.local/node
export PATH="$HOME/.local/node/bin:$PATH"
node -v && npm -v
```

建议把这两行写进 `~/.bashrc`：

```bash
export PATH="$HOME/.local/node/bin:$HOME/.cargo/bin:$PATH"
```

---

## 三、准备项目

### 1. 安装前端依赖

```bash
cd ~/桌面/aif-desktop-client
npm install
```

> ⚠️ **坑：Tauri CLI 缺少 Linux 原生绑定**
> 报错：`Cannot find module '@tauri-apps/cli-linux-x64-gnu'`
> 原因：`package-lock.json` 在 Windows/macOS 上生成，`npm ci` 没装 Linux 的可选依赖。
> 解决：
> ```bash
> rm -rf node_modules
> npm install
> ls node_modules/@tauri-apps/cli-linux-x64-gnu   # 有 cli.linux-x64-gnu.node 即可
> npx tauri --version
> ```

### 2. 构建内嵌 Python 运行时

项目的 AI 沙箱需要随包分发 Python，目录 `src-tauri/python-runtime/` 不入 git，需现场生成：

```bash
bash scripts/build-python-runtime.sh -Arch x86_64
# ARM 机器用：-Arch aarch64
```

脚本会从 npmmirror 下载 python-build-standalone，并用阿里云 PyPI 镜像装 numpy/pandas/openpyxl/python-docx 等，最后输出 `SMOKE_OK 3.12.x`。

验证：

```bash
file src-tauri/python-runtime/python/bin/python3.12   # 架构须与目标一致
```

### 3. 检查 Linux 打包配置

**① `src-tauri/tauri.linux.conf.json`**（Linux 专用覆盖，解决中文包名问题）：

```json
{
  "$schema": "https://schema.tauri.app/config/2",
  "productName": "aif-desktop-client"
}
```

Tauri 会自动按平台合并 `tauri.linux.conf.json`，只影响 Linux，Windows/macOS 仍用中文产品名。

**② `src-tauri/tauri.conf.json` 中的 `bundle.linux`**：

```json
"resources": ["python-runtime/**/*", "pytools/**/*"],
"linux": {
  "deb": {
    "depends": [
      "libwebkit2gtk-4.1-0", "libgtk-3-0", "libayatana-appindicator3-1",
      "libsecret-1-0", "xdg-utils", "libssl3"
    ],
    "recommends": ["gnome-shell-extension-appindicator"],
    "desktopTemplate": "./linux/aif-desktop-client.desktop"
  },
  "rpm": {
    "depends": [
      "webkit2gtk4.1", "gtk3", "libappindicator-gtk3",
      "libsecret", "xdg-utils", "openssl-libs"
    ],
    "desktopTemplate": "./linux/aif-desktop-client.desktop"
  }
}
```

注意：deb 和 rpm 的依赖包名**不一样**（同一个库在两个生态里叫法不同）。

**③ 桌面项模板 `src-tauri/linux/aif-desktop-client.desktop`**（中文显示名写在这里）：

```ini
[Desktop Entry]
Version=1.0
Type=Application
Name=巨鹏软件客户端
Comment=AIF 运维平台桌面客户端（消息提醒 / 内置浏览器）
Exec={{exec}}
Icon={{icon}}
Terminal=false
Categories={{categories}}
StartupWMClass=aif-desktop-client
X-GNOME-UsesNotifications=true
```

`{{exec}}`、`{{icon}}`、`{{categories}}` 是 Tauri 的 Handlebars 变量，打包时自动替换。

---

## 四、打包 deb

### 方式 A：一键脚本（推荐）

```bash
bash scripts/linux/build-deb.sh
```

脚本做的事：

1. 检查 node / cargo / webkit2gtk-4.1
2. 缺 Python runtime 则自动构建
3. 缺 Linux CLI 绑定则 `npm install`
4. `node scripts/sync-version.mjs` 同步版本号（build-id 自增）
5. **临时**把 `createUpdaterArtifacts` 改为 `false`（结束后自动还原）
6. `npx tauri build --target x86_64-unknown-linux-gnu --bundles deb`
7. 把产物复制到 `dist/linux/`

### 方式 B：手动

```bash
export PATH="$HOME/.local/node/bin:$HOME/.cargo/bin:$PATH"
node scripts/sync-version.mjs
npx tauri build --target x86_64-unknown-linux-gnu --bundles deb
```

> ⚠️ **坑 1：必须加 `--bundles deb`**
> `tauri.conf.json` 的 `bundle.targets` 是 `["nsis"]`（给 Windows 用），裸跑 `tauri build` 在 Linux 上不会出 deb。

> ⚠️ **坑 2：`A public key has been found, but no private key`**
> 项目开启了 updater（`createUpdaterArtifacts: true` + `plugins.updater.pubkey`），没设 `TAURI_SIGNING_PRIVATE_KEY` 时 **deb 其实已经打好了，但进程退出码为 1**。
> Linux 走 apt/dnf 升级，不需要 updater 签名产物，所以脚本里临时关掉。也可以设置私钥：
> ```bash
> export TAURI_SIGNING_PRIVATE_KEY="$(cat ~/.tauri/xxx.key)"
> export TAURI_SIGNING_PRIVATE_KEY_PASSWORD="..."
> ```

> ⚠️ **坑 3：中文包名装不上**
> 报错：`无效的软件包名存在于 'Package' 字段: 必须以字母或数字开头`
> 解决：就是上面的 `tauri.linux.conf.json`。

首次编译 Rust 大约 7 分钟，之后增量约 3 分钟。

### 产物位置

```
src-tauri/target/x86_64-unknown-linux-gnu/release/bundle/deb/aif-desktop-client_5.1.347_amd64.deb
dist/linux/aif-desktop-client_5.1.347_amd64.deb          # build-deb.sh 复制的
```

> 若设置了 `CARGO_TARGET_DIR`（某些沙箱/IDE 会重定向到 `/tmp/...`），产物在 `$CARGO_TARGET_DIR/...` 下，用下面命令找：
> `find / -name 'aif-desktop-client_*.deb' 2>/dev/null`

---

## 五、打包 rpm

> 状态：配置已写好，**本机尚未实际运行验证**，首次执行请留意依赖解析结果。

### 1. 在 Ubuntu 构建机上打 rpm

需要先装 `rpm`（提供 `rpmbuild`）：

```bash
sudo apt-get install -y rpm
command -v rpmbuild
```

打包（同样临时关闭 updater 产物）：

```bash
cd ~/桌面/aif-desktop-client
cp src-tauri/tauri.conf.json /tmp/tauri.conf.bak
node -e "const fs=require('fs');const p='src-tauri/tauri.conf.json';const j=JSON.parse(fs.readFileSync(p,'utf8'));j.bundle.createUpdaterArtifacts=false;fs.writeFileSync(p,JSON.stringify(j,null,2)+'\n')"

npx tauri build --target x86_64-unknown-linux-gnu --bundles rpm
# 同时出两种：--bundles deb,rpm

cp /tmp/tauri.conf.bak src-tauri/tauri.conf.json     # 还原
```

产物：

```
src-tauri/target/x86_64-unknown-linux-gnu/release/bundle/rpm/aif-desktop-client-5.1.xxx-1.x86_64.rpm
```

### 2. ⚠️ glibc 兼容性风险（重要）

| 构建机 | glibc | RHEL 9 glibc |
| --- | --- | --- |
| Ubuntu 24.04 | 2.39 | 2.34 |
| Ubuntu 26.04 | 更高 | 2.34 |

**在 Ubuntu 24.04+ 上编译的 rpm 很可能无法在 RHEL 9 上运行**（报 `GLIBC_2.3x not found`）。生产可用的 rpm 建议：

- 在 **Rocky Linux 9 / Alma 9** 机器或容器里编译；或
- 至少用 `objdump` 检查产物要求的最高 glibc：

```bash
objdump -T src-tauri/target/x86_64-unknown-linux-gnu/release/aif-desktop-client \
  | grep -o 'GLIBC_[0-9.]*' | sort -Vu | tail -3
```

最高版本 ≤ `GLIBC_2.34` 才能在 RHEL 9 上跑。

### 3. 在 Rocky 9 容器里原生构建（推荐做法）

```bash
# 宿主机装 podman 或 docker
podman run -it --rm -v ~/桌面/aif-desktop-client:/src:Z rockylinux:9 bash

# 容器内
dnf install -y epel-release
dnf config-manager --set-enabled crb
dnf install -y webkit2gtk4.1-devel openssl-devel libappindicator-gtk3-devel \
  librsvg2-devel gcc gcc-c++ make curl wget file rpm-build libxdo-devel
# 再按第二节装 Rust、Node，然后：
cd /src && npm install
bash scripts/build-python-runtime.sh -Arch x86_64
npx tauri build --target x86_64-unknown-linux-gnu --bundles rpm
```

> RHEL 9 上 `libappindicator-gtk3`、`libxdo` 通常在 **EPEL** 里，`webkit2gtk4.1-devel` 可能在 **CRB/AppStream**，以实际 `dnf search` 结果为准。

---

## 六、检查包内容（安装前）

### deb

```bash
DEB=dist/linux/aif-desktop-client_5.1.347_amd64.deb

dpkg-deb -I "$DEB"                       # 元数据：Package/Version/Architecture/Depends
dpkg-deb -f "$DEB" Package Version Architecture Depends Recommends
dpkg-deb -c "$DEB" | grep -E 'usr/bin|\.desktop|python3$'   # 文件清单
dpkg-deb -x "$DEB" /tmp/deb-check && cat /tmp/deb-check/usr/share/applications/*.desktop
file /tmp/deb-check/usr/bin/aif-desktop-client               # 确认架构
rm -rf /tmp/deb-check
```

检查要点：

- `Package: aif-desktop-client`（ASCII）
- `Architecture: amd64`
- `Depends` 齐全
- `/usr/bin/aif-desktop-client` 存在
- `python-runtime`、`pytools` 都在 `/usr/lib/aif-desktop-client/` 下

### rpm

```bash
RPM=src-tauri/target/x86_64-unknown-linux-gnu/release/bundle/rpm/*.rpm
rpm -qip $RPM            # 包信息
rpm -qp --requires $RPM  # 依赖
rpm -qlp $RPM | head     # 文件清单
rpm -qp --scripts $RPM   # 安装脚本
```

---

## 七、安装测试

### 1. 安装 deb

```bash
# 必须写成 ./ 或绝对路径，否则 apt 当成仓库包名去找
sudo apt install ./dist/linux/aif-desktop-client_5.1.347_amd64.deb
```

> ⚠️ 写成 `apt install dist/linux/xxx.deb`（没有 `./`）会报：`无法定位软件包 dist/linux`。

装好后检查：

```bash
dpkg -l aif-desktop-client
which aif-desktop-client                      # /usr/bin/aif-desktop-client
dpkg -L aif-desktop-client | head -20         # 安装了哪些文件
cat /usr/share/applications/aif-desktop-client.desktop
```

### 2. 安装 rpm（RHEL 9 / Rocky 9）

```bash
sudo dnf install ./aif-desktop-client-*.x86_64.rpm
# 或：sudo yum localinstall ./aif-desktop-client-*.rpm
rpm -qa | grep aif-desktop
```

### 3. 安装后的目录

| 路径 | 内容 |
| --- | --- |
| `/usr/bin/aif-desktop-client` | 主程序 |
| `/usr/lib/aif-desktop-client/python-runtime/` | 内嵌 Python 3.12 |
| `/usr/lib/aif-desktop-client/pytools/` | Python 工具与 skills |
| `/usr/share/applications/aif-desktop-client.desktop` | 应用菜单项 |
| `/usr/share/icons/hicolor/512x512/apps/aif-desktop-client.png` | 图标 |
| `~/.local/share/cn.aif.desktopclient/` | 运行时用户数据（数据库、缓存） |
| `~/.local/share/cn.aif.desktopclient/logs/aif-desktop-client.log` | 日志 |

### 4. 功能冒烟测试

从终端启动，方便看日志：

```bash
aif-desktop-client
```

| 测试项 | 怎么测 | 通过标准 |
| --- | --- | --- |
| 启动 | 菜单点「巨鹏软件客户端」或终端运行 | 主窗口出现，无崩溃 |
| 托盘 | 看顶栏右上角 | 有图标，右键菜单可用 |
| 登录 | 账号密码 / 扫码登录 | 进入主界面，消息列表能刷新 |
| 内置浏览器 | 打开一个业务标签页 | 页面正常加载，已带登录态 |
| 通知 | 等新消息或手动刷新 | 桌面弹出通知 |
| 全局快捷键 | 设置里设快捷键，隐藏主窗后按下 | 主窗口弹出 / 隐藏 |
| Python 沙箱 | 使用 AI 分析功能 | 能执行脚本、出结果 |
| 单实例 | 再启动一次 | 不开第二个，聚焦已有窗口 |

Wayland 下全局快捷键成功时，日志会有：

```
[hotkey] Wayland：已通过 gsettings 注册全局快捷键（--toggle）：Ctrl+Alt+B
```

可以这样确认已写入 GNOME：

```bash
gsettings get org.gnome.settings-daemon.plugins.media-keys custom-keybindings
```

### 5. 查看日志

```bash
tail -f ~/.local/share/cn.aif.desktopclient/logs/aif-desktop-client.log
grep -nE 'ERROR|error sending|loginLocal err' ~/.local/share/cn.aif.desktopclient/logs/aif-desktop-client.log
```

### 6. 卸载

```bash
sudo apt remove aif-desktop-client        # deb，保留配置
sudo apt purge aif-desktop-client         # deb，连配置一起删
sudo dnf remove aif-desktop-client        # rpm
rm -rf ~/.local/share/cn.aif.desktopclient   # 用户数据要手动删
```

---

## 八、目标机器运行依赖

用 `apt install ./xxx.deb` / `dnf install ./xxx.rpm` 时会**自动**安装，不用手动装。手动安装命令如下：

```bash
# Ubuntu / Debian
sudo apt install libwebkit2gtk-4.1-0 libgtk-3-0 libayatana-appindicator3-1 \
  libsecret-1-0 xdg-utils libssl3

# RHEL 9 系
sudo dnf install webkit2gtk4.1 gtk3 libappindicator-gtk3 libsecret xdg-utils openssl-libs
```

GNOME 桌面要看到托盘图标，还需要：

```bash
sudo apt install gnome-shell-extension-appindicator
# 然后在「扩展」应用里启用 AppIndicator，或注销重新登录
```

运行时**不需要**：Node、Rust、Python（已内嵌）、任何 `*-dev` 开发包。

---

## 九、ARM（aarch64）打包

**当前 amd64 的包不能在 ARM 上用。** ARM 必须在 ARM 机器上原生编译（WebKitGTK 交叉编译依赖链太复杂，不推荐）。

```bash
# 在 aarch64 的 Ubuntu 24.04+ 上，先按第二、三节装依赖
bash scripts/linux/build-deb-arm64.sh
# 产物：dist/linux/aif-desktop-client_*_arm64.deb
```

脚本在 x86 上运行会直接拒绝并提示。也可以在 GitHub Actions 手动触发 `Release Linux ARM64` 工作流（使用 `ubuntu-24.04-arm` runner）。

---

## 十、分发与升级（apt / dnf 仓库）

Linux 不走应用内自动更新，靠包管理器升级。

### apt 仓库

```bash
./scripts/linux/publish-apt-repo.sh /srv/repo/apt dist/linux/*.deb
# 把 /srv/repo 用 nginx 等发布成 http://<服务器>/apt
```

客户端：

```bash
echo "deb [trusted=yes] http://<服务器>/apt stable main" | sudo tee /etc/apt/sources.list.d/aif-desktop.list
sudo apt update
sudo apt install aif-desktop-client
sudo apt upgrade aif-desktop-client      # 之后升级
```

### dnf 仓库

```bash
sudo dnf install -y createrepo_c
./scripts/linux/publish-rpm-repo.sh /srv/repo/rpm path/to/*.rpm
```

客户端：

```bash
sudo tee /etc/yum.repos.d/aif-desktop.repo <<'EOF'
[aif-desktop]
name=AIF Desktop Client
baseurl=http://<服务器>/rpm
enabled=1
gpgcheck=0
EOF
sudo dnf install aif-desktop-client
sudo dnf upgrade aif-desktop-client
```

> `trusted=yes` / `gpgcheck=0` 只适合内网测试；正式环境应给仓库做 GPG 签名。

### 升级测试

1. 仓库里放入旧版本，客户端安装
2. 打出新版本放入仓库，重新生成元数据
3. 客户端 `apt upgrade` / `dnf upgrade`
4. 确认版本号变化，且 `~/.local/share/cn.aif.desktopclient/` 里的数据还在

---

## 十一、常见问题速查

| 现象 | 原因 | 解决 |
| --- | --- | --- |
| `Package 'webkit2gtk-4.1' not found` | 没装开发包 | `sudo apt install libwebkit2gtk-4.1-dev` |
| `Cannot find module '@tauri-apps/cli-linux-x64-gnu'` | lock 文件来自其他平台 | `rm -rf node_modules && npm install` |
| 打包结束报 `no private key`，退出码 1 | updater 需要签名私钥 | 打包时关 `createUpdaterArtifacts`，或设置私钥环境变量 |
| `tauri build` 不出 deb | `targets` 只有 nsis | 加 `--bundles deb` / `--bundles deb,rpm` |
| 安装报 `无效的软件包名` | 中文 productName | 用 `tauri.linux.conf.json` 设 ASCII 名 |
| `无法定位软件包 dist/linux` | 路径没加 `./` | `sudo apt install ./dist/linux/xxx.deb` |
| `GLIBC_2.xx not found` | 构建机系统太新 | 在最老的目标系统上编译 |
| GNOME 托盘没图标 | 没有 AppIndicator 扩展 | 安装并启用 `gnome-shell-extension-appindicator` |
| Wayland 下快捷键无效 | X11 快捷键方式在 Wayland 不生效 | 本项目已走 gsettings；确认日志与 `gsettings get` 输出 |
| 登录报 `error sending request for url (...)` | 网络链路问题（代理、DNS、TLS） | 见下方排查 |
| 日志里 keyring 显示 `MockCredential` | keyring 没接上系统 Secret Service，凭据不持久 | 待处理：Cargo.toml 需给 Linux 打开 keyring 的 secret-service 后端 |

### 登录 `error sending request` 排查

客户端用 Rust 的 reqwest 发请求，**会读取环境变量里的代理**（`HTTPS_PROXY`、`HTTP_PROXY` 等）。如果本机开着 Clash 之类的代理，请求会经过 `127.0.0.1:7897`，代理节点不稳定时就会偶发失败。

```bash
# 1. 看客户端进程有没有继承代理
for p in $(pgrep -f /usr/bin/aif-desktop-client); do tr '\0' '\n' < /proc/$p/environ | grep -i proxy; done

# 2. 看日志里的请求走向
grep -nE 'proxy\(|loginLocal' ~/.local/share/cn.aif.desktopclient/logs/aif-desktop-client.log | tail

# 3. 走代理 / 不走代理各测一次
curl -sS -o /dev/null -w '%{http_code}\n' https://51yunwei.com.cn/DCP/
curl -sS -o /dev/null -w '%{http_code}\n' --noproxy '*' https://51yunwei.com.cn/DCP/

# 4. 临时不走代理启动客户端
env -u http_proxy -u https_proxy -u HTTP_PROXY -u HTTPS_PROXY -u all_proxy -u ALL_PROXY aif-desktop-client
```

如果不走代理能稳定登录，就在代理软件里把 `51yunwei.com.cn` 设为直连（DIRECT），或者用第 4 条命令启动。

---

## 十二、完整命令清单（从零到安装）

```bash
# === 1. 系统依赖 ===
sudo apt-get update
sudo apt-get install -y libwebkit2gtk-4.1-dev build-essential curl wget file \
  libxdo-dev libssl-dev libayatana-appindicator3-dev librsvg2-dev \
  pkg-config patchelf dpkg-dev rpm

# === 2. Rust ===
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh -s -- -y
. "$HOME/.cargo/env"

# === 3. Node 22 ===
cd /tmp && curl -fsSL https://nodejs.org/dist/v22.21.0/node-v22.21.0-linux-x64.tar.xz -o node22.tar.xz
tar -xJf node22.tar.xz && rm -rf ~/.local/node && mv node-v22.21.0-linux-x64 ~/.local/node
export PATH="$HOME/.local/node/bin:$HOME/.cargo/bin:$PATH"

# === 4. 项目依赖 ===
cd ~/桌面/aif-desktop-client
rm -rf node_modules && npm install
bash scripts/build-python-runtime.sh -Arch x86_64

# === 5. 打包 ===
bash scripts/linux/build-deb.sh                 # 只打 deb
# 或 deb + rpm（手动关闭 updater 产物后）：
# npx tauri build --target x86_64-unknown-linux-gnu --bundles deb,rpm

# === 6. 检查 ===
dpkg-deb -I dist/linux/aif-desktop-client_*_amd64.deb

# === 7. 安装测试 ===
sudo apt install ./dist/linux/aif-desktop-client_*_amd64.deb
aif-desktop-client
tail -f ~/.local/share/cn.aif.desktopclient/logs/aif-desktop-client.log
```

---

## 相关文件（项目内）

| 文件 | 作用 |
| --- | --- |
| `src-tauri/tauri.conf.json` | 主配置（bundle.linux 依赖、资源） |
| `src-tauri/tauri.linux.conf.json` | Linux 覆盖：ASCII 包名 |
| `src-tauri/linux/aif-desktop-client.desktop` | 桌面项模板 |
| `scripts/linux/build-deb.sh` | x86_64 一键打 deb |
| `scripts/linux/build-deb-arm64.sh` | aarch64 一键打 deb |
| `scripts/linux/publish-apt-repo.sh` | 生成 apt 仓库 |
| `scripts/linux/publish-rpm-repo.sh` | 生成 rpm 仓库 |
| `scripts/build-python-runtime.sh` | 构建内嵌 Python |
| `.github/workflows/release.yml` | CI：Linux x64 deb/rpm + macOS |
| `.github/workflows/release-linux-arm64.yml` | CI：ARM64 deb（手动触发） |
| `docs/linux-packaging.md` | 项目内简版说明 |

相关笔记：[[交叉编译区别]]
