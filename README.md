# 汇序云（HuixuYun）官方软件下载中心

欢迎访问 **汇序云（HuixuYun）** 全线产品官方分发仓库。本仓库按 **三大产品线** 统一归档各平台的下载直链、安装指南、版本元数据与 SHA-256 完整性校验清单；所有安装包均托管于本仓库公开 [Releases](https://github.com/huixuyun/Huixuyun-app/releases)（GitHub 全球 CDN，无需登录即可直接下载）。

---

## 三大产品总览

| 产品目录 | 产品名称 | 当前版本 | 已上线平台 | 快捷入口 |
| :--- | :--- | :--- | :--- | :--- |
| [Shell](./Shell) | **汇序云终端 · HuixuTerm**<br>GPU 加速双模运维终端 | `v0.1.0` | Linux · Windows · macOS | [产品主页](./Shell/README.md) · [Release](https://github.com/huixuyun/Huixuyun-app/releases/tag/shell-v0.1.0) · [latest.json](./Shell/latest.json) |
| [Desk](./Desk) | **汇序云桌面 · HuixuDesk**<br>零信任高性能远程桌面 | `v0.2.0` *(开发测试版)* | Linux · Android · 自建服务端 | [产品主页](./Desk/README.md) · [Release](https://github.com/huixuyun/Huixuyun-app/releases/tag/desk-v0.2.0) · [latest.json](./Desk/latest.json) |
| [Clash](./Clash) | **Lume**<br>现代化跨平台网络代理客户端 | `v0.2.2` | Linux | [产品主页](./Clash/README.md) · [Release](https://github.com/huixuyun/Huixuyun-app/releases/tag/clash-v0.2.2) · [latest.json](./Clash/latest.json) |

---

## 1. Shell · 汇序云终端（HuixuTerm `v0.1.0`）

> 对应目录：[Shell/](./Shell/README.md) · [Linux](./Shell/Linux/README.md) · [Windows](./Shell/Windows/README.md) · [macOS](./Shell/macOS/README.md)

| 系统平台 | 推荐安装包 | 便携版 / 压缩包 | 安装指南 |
| :--- | :--- | :--- | :--- |
| **Linux (x86_64)** | [huixuterm_0.1.0_amd64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm_0.1.0_amd64.deb) | [portable.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm-0.1.0-x86_64-unknown-linux-gnu-portable.tar.gz) | [Linux 指南](./Shell/Linux/README.md) |
| **Linux (ARM64)** | [huixuterm_0.1.0_arm64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm_0.1.0_arm64.deb) | [portable.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm-0.1.0-aarch64-unknown-linux-gnu-portable.tar.gz) | [Linux 指南](./Shell/Linux/README.md) |
| **Windows (x86_64)** | [HuixuTerm-0.1.0-setup.exe](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-x86_64-pc-windows-msvc-setup.exe) | [portable.zip](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm-0.1.0-x86_64-pc-windows-msvc-portable.zip) | [Windows 指南](./Shell/Windows/README.md) |
| **macOS (Universal)** | [HuixuTerm-0.1.0-universal.dmg](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-universal-apple-darwin.dmg) | [universal.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-universal-apple-darwin.tar.gz) | [macOS 指南](./Shell/macOS/README.md) |

**Ubuntu / Debian 一键安装：**

```bash
curl -fLO https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm_0.1.0_amd64.deb && sudo apt install -y ./huixuterm_0.1.0_amd64.deb
```

---

## 2. Desk · 汇序云桌面（HuixuDesk `v0.2.0`）

> 对应目录：[Desk/](./Desk/README.md) · [Linux](./Desk/Linux/README.md) · [Android](./Desk/Android/README.md) · [自建服务端教程](./Desk/Server/README.md) · [Windows](./Desk/Windows/README.md) · [macOS](./Desk/macOS/README.md) · [iOS](./Desk/iOS/README.md)

| 系统平台 / 组件 | 安装包直链 | 说明 | 指南 |
| :--- | :--- | :--- | :--- |
| **Linux 桌面安装包 (.deb)** | [huixudesk-client-0.2.0-linux-x86_64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.deb) | Ubuntu / Debian 安装包（含守护进程自动注册） | [Linux 指南](./Desk/Linux/README.md) |
| **Linux 单文件版 (.AppImage)** | [huixudesk-client-0.2.0-linux-x86_64.AppImage](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.AppImage) | Fedora / Arch / openSUSE / Ubuntu 即开即用 | [Linux 指南](./Desk/Linux/README.md) |
| **Linux 绿色便携包 (.tar.gz)** | [huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz) | 免 root 权限解压即运行 | [Linux 指南](./Desk/Linux/README.md) |
| **Android 移动端 (ARM64)** | [huixudesk-android-0.2.0-arm64-v8a.apk](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-android-0.2.0-arm64-v8a.apk) | Android 8.0+ 手机/平板客户端（支持应用内检查更新） | [Android 指南](./Desk/Android/README.md) |
| **自建中继/信令服务端 (Linux x86_64)** | [huixudesk-server-0.2.0-linux-x86_64.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-server-0.2.0-linux-x86_64.tar.gz) | 单文件服务端 + systemd / Caddy / Nginx 模板 | [服务端自建教程](./Desk/Server/README.md) |
| **绿色免安装受控端 SOS (Linux x86_64)** | [huixudesk-sos-0.2.0-linux-x86_64.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-sos-0.2.0-linux-x86_64.tar.gz) | 纯 Rust 轻量免安装临时受控端 | [Linux 指南](./Desk/Linux/README.md) |
| **Web 临时协助静态包** | [huixudesk-web-assist-0.2.0.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-web-assist-0.2.0.tar.gz) | 配合自建服务端使用，浏览器免安装接入 | [服务端自建教程](./Desk/Server/README.md) |
| **Windows / macOS / iOS** | 筹备发布中 | — | [Windows](./Desk/Windows/README.md) · [macOS](./Desk/macOS/README.md) · [iOS](./Desk/iOS/README.md) |

**Ubuntu / Debian 一键安装：**

```bash
curl -fLO 'https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.deb' && sudo apt install -y './huixudesk-client-0.2.0-linux-x86_64.deb'
```

---

## 3. Clash · Lume（`v0.2.2`）

> 对应目录：[Clash/](./Clash/README.md) · [Linux](./Clash/Linux/README.md) · [Windows](./Clash/Windows/README.md) · [macOS](./Clash/macOS/README.md) · [Android](./Clash/Android/README.md) · [iOS](./Clash/iOS/README.md)

| 系统平台 | 安装包直链 | 说明 | 指南 |
| :--- | :--- | :--- | :--- |
| **Linux (x86_64)** | [lume_0.2.2_amd64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/clash-v0.2.2/lume_0.2.2_amd64.deb) | Ubuntu / Debian 正式版，后续支持软件内直接升级 | [Linux 指南](./Clash/Linux/README.md) |
| **Windows / macOS / Android / iOS** | 筹备发布中 | — | [Clash 目录](./Clash/README.md) |

**Ubuntu / Debian 一键安装：**

```bash
curl -fLO https://github.com/huixuyun/Huixuyun-app/releases/download/clash-v0.2.2/lume_0.2.2_amd64.deb && sudo apt install -y ./lume_0.2.2_amd64.deb && sudo systemctl enable --now lume-daemon.service
```

---

## 仓库目录与发布规范

```text
Huixuyun-app/
├── Shell/      # 汇序云终端（HuixuTerm） -> Release 标签前缀 shell-v*
│   ├── README.md
│   ├── latest.json
│   └── Linux/ · Windows/ · macOS/
├── Desk/       # 汇序云桌面（HuixuDesk） -> Release 标签前缀 desk-v*
│   ├── README.md
│   ├── latest.json
│   └── Linux/ · Android/ · Windows/ · macOS/ · iOS/
└── Clash/      # Lume                     -> Release 标签前缀 clash-v*
    ├── README.md
    ├── latest.json
    ├── versions/
    └── Linux/ · Windows/ · macOS/ · Android/ · iOS/
```

---

## 安全核验与联系我们

- **完整性校验**：下载任何安装包后，建议核对对应 Release 附带的 `SHA256SUMS.txt` 文件。
- **问题反馈**：[GitHub Issues](https://github.com/huixuyun/Huixuyun-app/issues)
- **官方联系邮箱**：`huixuyun@gmail.com`
- **版权声明**：© 2026 HuixuYun 汇序云 保留所有权利。
