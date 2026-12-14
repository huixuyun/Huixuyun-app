# 汇序云（HuixuYun）官方软件下载中心

欢迎访问 **汇序云（HuixuYun）** 全线产品官方正式版分发仓库。本仓库用于统一归档各产品的全平台正式版下载入口、安装指南、版本元数据与 SHA-256 完整性校验清单；所有大体积安装包均托管于本仓库公开 [Releases](https://github.com/huixuyun/Huixuyun-app/releases)（走 GitHub 全球 CDN，无需登录即可直接下载）。

---

## 产品目录

| 产品文件夹 | 产品名称 | 当前正式版本 | 支持系统 | 快捷入口 |
| :--- | :--- | :--- | :--- | :--- |
| [Shell](./Shell) | **汇序云终端 · HuixuTerm**（GPU 加速双模运维终端） | `v0.1.0` | Linux · Windows · macOS | [查看下载](./Shell/README.md) · [Release](https://github.com/huixuyun/Huixuyun-app/releases/tag/shell-v0.1.0) |
| [Desk](./Desk) | **汇序云桌面 · HuixuDesk** | 筹备发布中 | Linux · Windows · macOS · Android · iOS | [查看目录](./Desk/README.md) |
| [Clash](./Clash) | **汇序云网络工具 · HuixuClash** | `v0.2.1` | Linux（其他系统筹备中） | [查看下载](./Clash/README.md) · [Release](https://github.com/huixuyun/Huixuyun-app/releases/tag/clash-v0.2.1) |

---

## 快速下载：汇序云终端（HuixuTerm `v0.1.0`）

| 系统平台 | 推荐安装包 | 便携版 / 压缩包 | 安装说明 |
| :--- | :--- | :--- | :--- |
| **Linux (Ubuntu/Debian x86_64)** | [huixuterm_0.1.0_amd64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm_0.1.0_amd64.deb) | [portable.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm-0.1.0-x86_64-unknown-linux-gnu-portable.tar.gz) | [Linux 指南](./Shell/Linux/README.md) |
| **Linux (Ubuntu/Debian ARM64)** | [huixuterm_0.1.0_arm64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm_0.1.0_arm64.deb) | [portable.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm-0.1.0-aarch64-unknown-linux-gnu-portable.tar.gz) | [Linux 指南](./Shell/Linux/README.md) |
| **Windows (x86_64)** | [HuixuTerm-0.1.0-setup.exe](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-x86_64-pc-windows-msvc-setup.exe) | [portable.zip](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm-0.1.0-x86_64-pc-windows-msvc-portable.zip) | [Windows 指南](./Shell/Windows/README.md) |
| **macOS (Apple Silicon + Intel)** | [HuixuTerm-0.1.0-universal.dmg](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-universal-apple-darwin.dmg) | [universal.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-universal-apple-darwin.tar.gz) | [macOS 指南](./Shell/macOS/README.md) |

### Ubuntu 一键下载安装（无需登录 GitHub）

```bash
curl -fLO https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/huixuterm_0.1.0_amd64.deb && sudo apt install -y ./huixuterm_0.1.0_amd64.deb
```

---

## 快速下载：汇序云网络工具（HuixuClash `v0.2.1`）

| 系统平台 | 安装包 | 安装说明 |
| :--- | :--- | :--- |
| **Linux (Ubuntu/Debian x86_64)** | [lume_0.2.1_amd64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/clash-v0.2.1/lume_0.2.1_amd64.deb) | [Linux 指南](./Clash/Linux/README.md) |

```bash
curl -fLO https://github.com/huixuyun/Huixuyun-app/releases/download/clash-v0.2.1/lume_0.2.1_amd64.deb
```

```bash
sudo apt install -y ./lume_0.2.1_amd64.deb
```

```bash
sudo systemctl enable --now lume-daemon.service
```

装好后在应用菜单打开 **Lume**。以后的新版本在软件里直接升级。

---

## 目录与发布规范

1. **按产品分一级目录**：`Shell/`、`Desk/`、`Clash/`，每个产品维护独立的 `README.md` 与 `latest.json` 版本索引。
2. **按系统分二级目录**：`Linux/`、`Windows/`、`macOS/`、`Android/`、`iOS/`，各目录提供对应系统的官方直链、安装步骤与 SHA-256 校验值。
3. **按产品前缀打 Release 标签**：统一采用 `<产品小写>-v<版本号>`（如 `shell-v0.1.0`、`desk-v2.0.0`、`clash-v1.0.0`），确保安装包不撑爆 Git 历史且单文件最高支持 2 GB 免费全球分发。

---

## 安全核验与联系我们

- **完整性校验**：下载任何安装包后，建议核对对应 Release 附带的 `SHA256SUMS.txt` 文件。
- **官方联系邮箱**：`huixuyun@gmail.com`
- **版权声明**：© 2026 HuixuYun 汇序云 保留所有权利。
