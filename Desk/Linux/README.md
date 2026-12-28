# 汇序云桌面 · HuixuDesk — Linux（`v0.2.0`）

本页提供 **HuixuDesk `v0.2.0`** Linux x86_64 全格式桌面客户端（`.deb` 安装包、跨发行版 `.AppImage` 单文件版、免 root `portable.tar.gz` 绿色便携包）、绿色免安装受控端（SOS）、自建信令/中继服务端及 Web 临时协助包的官方下载直链与 SHA-256 校验值。

- 如需在云服务器上部署私有信令与中继节点实现外网 / 5G 跨网连接，请查阅：**[私有服务器一键自建部署教程](../Server/README.md)**。

---

## 下载与 SHA-256 校验

| 组件 / 格式 | 下载直链 | SHA-256 |
| :--- | :--- | :--- |
| **桌面安装包 (.deb)** | [huixudesk-client-0.2.0-linux-x86_64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.deb) | `9d0e2d5f7e9a717d7a77dc2a9d6590ecfedae693f69a5f9814a00298f41f2305` |
| **跨发行版单文件版 (.AppImage)** | [huixudesk-client-0.2.0-linux-x86_64.AppImage](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.AppImage) | `7dc9358586c548bd76857b0a725ae013e7a560853a82ab3f1ca7fc697bd58196` |
| **免 root 绿色便携包 (.tar.gz)** | [huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64-portable.tar.gz) | `fa651e28e67f91eb0482aa8a275638a113f54f51cf0b9e59f29ebb29f5da0519` |
| **自建服务端 (tar.gz)** | [huixudesk-server-0.2.0-linux-x86_64.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-server-0.2.0-linux-x86_64.tar.gz) | `29a9788346b659dc2ca47e5d4b60087103bf4faf89bc7bb3c17aae2abd22d657` |
| **绿色受控端 SOS (tar.gz)** | [huixudesk-sos-0.2.0-linux-x86_64.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-sos-0.2.0-linux-x86_64.tar.gz) | `51e70c9c2463b946b9402a60b72084877ab57231620561afe3ca1651ee7407c7` |
| **Web 临时协助包 (tar.gz)** | [huixudesk-web-assist-0.2.0.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-web-assist-0.2.0.tar.gz) | `deceabc402ec2b45e9b6dd91b0596197e723f40392d5298693395ba1ab3c49b2` |

---

## 方式一：Ubuntu / Debian 一键安装与升级（推荐）

**首次安装：**
```bash
curl -fLO 'https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.deb' && \
sudo apt install -y './huixudesk-client-0.2.0-linux-x86_64.deb'
```

**已装旧版平滑升级（保留全部本机设备 ID、安全密码与节点配置）：**
```bash
curl -fLO 'https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-client-0.2.0-linux-x86_64.deb' && \
sudo dpkg -i './huixudesk-client-0.2.0-linux-x86_64.deb' && \
systemctl --user daemon-reload && \
systemctl --user restart huixudesk-daemon
```

安装完成后，`huixudesk-daemon` 用户守护服务会自动注册，可在系统应用菜单打开 **汇序云桌面（HuixuDesk）**，并可在「设置中心 → 关于我们」内一键检查更新或打开项目主页。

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
./huixudesk-client-0.2.0-linux-x86_64-portable/install-desktop-entry.sh && \
./huixudesk-client-0.2.0-linux-x86_64-portable/huixudesk
```

## 方式四：绿色免安装一次性受控端（SOS）

```bash
curl -fLO 'https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-sos-0.2.0-linux-x86_64.tar.gz' && \
tar -xzf huixudesk-sos-0.2.0-linux-x86_64.tar.gz && \
./huixudesk-sos-0.2.0-linux-x86_64/huixudesk-sos
```

---

- **私有服务端部署教程**：[Server/README.md](../Server/README.md)
- **项目主页**：https://github.com/huixuyun/Huixuyun-app/tree/main/Desk
- **Release 页面**：https://github.com/huixuyun/Huixuyun-app/releases/tag/desk-v0.2.0
- **联系邮箱**：`huixuyun@gmail.com`

[← 返回 HuixuDesk 目录](../README.md) · [返回总下载中心](../../README.md)
