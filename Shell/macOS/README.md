# 汇序云终端（HuixuTerm）— macOS 正式版

## 最新版本：`v0.1.0`

| 架构 | 安装包类型 | 下载直链 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **Universal (Apple Silicon + Intel)** | macOS 磁盘镜像 `.dmg` | [HuixuTerm-0.1.0-universal-apple-darwin.dmg](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-universal-apple-darwin.dmg) | `c25f0fc3644aefb933de81deb74516a4a51aaa50691791d1c4556978dc2f8106` |
| **Universal (Apple Silicon + Intel)** | 应用压缩包 `.tar.gz` | [HuixuTerm-0.1.0-universal-apple-darwin.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-universal-apple-darwin.tar.gz) | `e07047607e54746d4199eea989e369db6ae80bead2e6b7211662730de738d33b` |

---

## 安装与校验说明

1. 双击打开 `.dmg` 镜像，将 `HuixuTerm.app` 拖入「应用程序（Applications）」文件夹即可。
2. 如首次启动提示未签名应用，可在终端执行：
   ```bash
   xattr -dr com.apple.quarantine /Applications/HuixuTerm.app
   ```
3. 核验 SHA-256：
   ```bash
   shasum -a 256 HuixuTerm-0.1.0-universal-apple-darwin.dmg
   ```

- 联系邮箱：`huixuyun@gmail.com`
