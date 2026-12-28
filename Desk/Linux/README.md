# 汇序云桌面 · HuixuDesk — Linux（`v0.2.0`）

本页提供 **HuixuDesk `v0.2.0`** Linux x86_64 全格式桌面客户端（`.deb` 安装包、跨发行版 `.AppImage` 单文件版、免 root `portable.tar.gz` 绿色便携包）、绿色免安装受控端（SOS）、自建信令/中继服务端及 Web 临时协助包的官方下载直链与 SHA-256 校验值。

---

## 下载与 SHA-256 校验

| 组件 / 格式 | 下载直链 | SHA-256 |
| :--- | :--- | :--- |
| **桌面安装包 (.deb)** | [huixudesk-client-0.2.0-linux-x86_64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.deb) | `75a6d599c746832ab87bfdbd5ed262b33043f2f6b08a3d6d1ff2077406cd3e4e` |
| **跨发行版单文件版 (.AppImage)** | [huixudesk-client-0.2.0-linux-x86_64.AppImage](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.AppImage) | `2a52ff4f647db5afe301ff2e9e5d1627536437b2d98fea7046cc027b540a7973` |
| **免 root 绿色便携包 (.tar.gz)** | [huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz) | `059d08ebb32f8ae5cb737d8b8201e222bb00d81310df955071a6efd06259421c` |
| **自建服务端 (tar.gz)** | [huixudesk-server-0.2.0-linux-x86_64.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-server-0.2.0-linux-x86_64.tar.gz) | `1571204aa1925bb7752fe318fc645154ba82b065ea11494f615b50ce217112e9` |
| **绿色受控端 SOS (tar.gz)** | [huixudesk-sos-0.2.0-linux-x86_64.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-sos-0.2.0-linux-x86_64.tar.gz) | `4bb4c8985b84b618831831417a4048eeb4ba201863d4094b230ca4a091f9841c` |
| **Web 临时协助包 (tar.gz)** | [huixudesk-web-assist-0.2.0.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-web-assist-0.2.0.tar.gz) | `8a1f85b9f1e7eeee61999122ff8cad15ea95f561b3320479fdaf6e299134a23a` |

---

## 方式一：Ubuntu / Debian 一键安装（推荐）

```bash
curl -fLO 'https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.deb' && \
sudo apt install -y './huixudesk-client-0.2.0-linux-x86_64.deb'
```

安装完成后，`huixudesk-daemon` 用户守护服务会自动注册并随系统启动，可在应用菜单直接打开 **汇序云桌面（HuixuDesk）**，并可在「设置中心 → 关于我们」内一键检查更新或打开项目主页。

## 方式二：Fedora / Arch / openSUSE 单文件 AppImage

```bash
curl -fLO 'https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.AppImage' && \
chmod +x './huixudesk-client-0.2.0-linux-x86_64.AppImage' && \
'./huixudesk-client-0.2.0-linux-x86_64.AppImage'
```

## 方式三：免 root 绿色便携压缩包

```bash
curl -fLO 'https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz' && \
tar -xzf huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz && \
./huixudesk-client-0.2.0-linux-x86_64-portable/huixudesk
```

---

- **项目主页**：https://github.com/huixuyun/Huixuyun-app/tree/main/Desk
- **Release 页面**：https://github.com/huixuyun/Huixuyun-app/releases/tag/desk-v0.2.0
- **联系邮箱**：`huixuyun@gmail.com`

[← 返回 HuixuDesk 目录](../README.md) · [返回总下载中心](../../README.md)
