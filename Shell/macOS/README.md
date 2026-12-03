# 汇序云终端（HuixuTerm）— macOS 正式版

## 最新版本：`v0.1.0`

| 架构 | 安装包类型 | 下载直链 | SHA-256 |
| :--- | :--- | :--- | :--- |
| **Universal (Apple Silicon + Intel)** | macOS 磁盘镜像 `.dmg` | [HuixuTerm-0.1.0-universal-apple-darwin.dmg](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-universal-apple-darwin.dmg) | `90842b00d0e6aaee72d487cdbd51e9b5c960498999f87d67b7b5561005a55d0f` |
| **Universal (Apple Silicon + Intel)** | 应用压缩包 `.tar.gz` | [HuixuTerm-0.1.0-universal-apple-darwin.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/shell-v0.1.0/HuixuTerm-0.1.0-universal-apple-darwin.tar.gz) | `6d4a15a39b8c90a13ccace4db5723dfffedcfd51a80735c1a799f3c96d3830ed` |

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
