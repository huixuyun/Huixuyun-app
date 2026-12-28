# 汇序云桌面 · HuixuDesk（Desk）

本目录为 **汇序云桌面 · HuixuDesk** 官方项目主页，集中归档全平台各安装格式下载直链、终端一键安装命令、自建信令/中继服务端部署包、版本更新清单与 SHA-256 校验值。

- **当前版本**：`v0.2.0`（开发测试版）
- **项目主页**：https://github.com/huixuyun/Huixuyun-app/tree/main/Desk
- **Release 页面**：https://github.com/huixuyun/Huixuyun-app/releases/tag/desk-v0.2.0
- **SHA-256 校验清单**：[SHA256SUMS.txt](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/SHA256SUMS.txt)
- **软件内免限流更新源**：[latest.json](./latest.json)
- **发布标签规范**：`desk-v<版本号>`

---

## 快速下载（`v0.2.0`）

| 系统平台 / 安装形态 | 下载直链 | 适用环境与说明 | 平台指南 |
| :--- | :--- | :--- | :--- |
| **Linux 桌面安装包 (.deb)** | [huixudesk-client-0.2.0-linux-x86_64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.deb) | Ubuntu / Debian / Mint（自动注册用户守护服务） | [Linux 指南](./Linux/README.md) |
| **Linux 单文件版 (.AppImage)** | [huixudesk-client-0.2.0-linux-x86_64.AppImage](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.AppImage) | Fedora / Arch / openSUSE / Ubuntu 赋权即开即用 | [Linux 指南](./Linux/README.md) |
| **Linux 绿色便携包 (.tar.gz)** | [huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz) | 免 root 解压即运行，附用户级桌面图标注册脚本 | [Linux 指南](./Linux/README.md) |
| **Android 移动客户端 (.apk)** | [huixudesk-android-0.2.0-arm64-v8a.apk](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-android-0.2.0-arm64-v8a.apk) | Android 8.0+ ARM64 手机与平板硬件加速主控端 | [Android 指南](./Android/README.md) |
| **自建信令/中继服务端 (Linux)** | [huixudesk-server-0.2.0-linux-x86_64.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-server-0.2.0-linux-x86_64.tar.gz) | 单文件服务端 + systemd / Caddy / Nginx / Docker 模板 | [Linux 指南](./Linux/README.md) |
| **绿色免安装受控端 SOS (Linux)** | [huixudesk-sos-0.2.0-linux-x86_64.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-sos-0.2.0-linux-x86_64.tar.gz) | 纯 Rust ~1.3 MB 免安装临时受控端（退出即焚） | [Linux 指南](./Linux/README.md) |
| **Web 临时协助静态包** | [huixudesk-web-assist-0.2.0.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-web-assist-0.2.0.tar.gz) | 配合自建服务端挂载 `/assist/`，浏览器免安装接入 | [Linux 指南](./Linux/README.md) |
| **Windows / macOS / iOS** | 平台目录与发行通道 | Windows 10/11 · macOS 13+ · iPhone / iPad | [Windows](./Windows/README.md) · [macOS](./macOS/README.md) · [iOS](./iOS/README.md) |

---

## 终端一键安装

**Ubuntu / Debian (.deb)：**
```bash
curl -fLO 'https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.deb' && sudo apt install -y './huixudesk-client-0.2.0-linux-x86_64.deb'
```

**跨发行版单文件 (.AppImage)：**
```bash
curl -fLO 'https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.AppImage' && chmod +x './huixudesk-client-0.2.0-linux-x86_64.AppImage' && './huixudesk-client-0.2.0-linux-x86_64.AppImage'
```

---

## 各系统目录

- [Linux（已上线 `v0.2.0`：`.deb` / `.AppImage` / `portable.tar.gz` / 服务端 / SOS）](./Linux/README.md)
- [Android（已上线 `v0.2.0`：`arm64-v8a.apk`）](./Android/README.md)
- [Windows（平台目录）](./Windows/README.md)
- [macOS（平台目录）](./macOS/README.md)
- [iOS（平台目录）](./iOS/README.md)

[← 返回汇序云总下载中心](../README.md)
