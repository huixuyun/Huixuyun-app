# Lume — Linux 正式版

## 最新版本：`v0.2.2`

| 架构 | 安装包类型 | 下载直链 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **x86_64 (amd64)** | Ubuntu / Debian `.deb` | [lume_0.2.2_amd64.deb](https://github.com/huixuyun/Huixuyun-app/releases/download/clash-v0.2.2/lume_0.2.2_amd64.deb) | `b61ad5748b497dbbb4f8a621f3d81e11c99f0fea6536027795894ff9398ce891` |

已在 Ubuntu 24.04 上测试。

## Ubuntu / Debian 安装

```bash
curl -fLO https://github.com/huixuyun/Huixuyun-app/releases/download/clash-v0.2.2/lume_0.2.2_amd64.deb
```

```bash
sudo apt install -y ./lume_0.2.2_amd64.deb
```

```bash
sudo systemctl enable --now lume-daemon.service
```

装好后在应用菜单打开 **Lume**。以后的新版本在软件里直接升级。

## 卸载

```bash
sudo apt remove -y lume
```

- **更新内容**：https://github.com/huixuyun/Huixuyun-app/releases/tag/clash-v0.2.2
- **问题反馈**：[GitHub Issues](https://github.com/huixuyun/Huixuyun-app/issues)（公开页面，请勿贴订阅地址、令牌、节点参数和完整日志）
