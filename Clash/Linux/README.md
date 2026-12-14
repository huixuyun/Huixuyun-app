# 汇序云网络工具 · HuixuClash — Linux 正式版

## 最新版本：`v0.2.1`

| 架构 | 安装包类型 | 下载直链 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **x86_64 (amd64)** | Ubuntu / Debian `.deb` | [lume_0.2.1_amd64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/clash-v0.2.1/lume_0.2.1_amd64.deb) | `fd6739641ecc47e9ba5542f822f61a9e1d93cb63895ff4e64b71a65278a2750e` |

已在 Ubuntu 24.04 上测试。

## Ubuntu / Debian 安装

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

## 卸载

```bash
sudo apt remove -y lume
```

- **更新内容**：https://github.com/huixuyun/Huixuyun-app/releases/tag/clash-v0.2.1
- **联系邮箱**：`huixuyun@gmail.com`
