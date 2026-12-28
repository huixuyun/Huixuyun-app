# 汇序云桌面 · HuixuDesk — 私有服务器一键自建部署教程（`v0.2.0`）

同一局域网内使用 HuixuDesk 无需部署任何服务器即可开箱直连；若您需要在**外网、公司与家里异地跨网、或手机 5G 流量**下通过 9 位设备 ID 随时远程连接，只需在一台轻量 Linux 云服务器上部署单文件服务端 `huixudesk-server`。

> **零明文隐私架构**：`huixudesk-server` 仅负责在线信令寻址、STUN 公网地址反射与端到端加密密文包转发（Relay），不持有会话解密密钥，无法查看或还原任何远程画面、键鼠输入、剪贴板或传输文件内容。

---

## 一、下载与 SHA-256 校验（`v0.2.0`）

| 组件 | 下载直链 | SHA-256 |
| :--- | :--- | :--- |
| **自建服务端 (Linux x86_64)** | [huixudesk-server-0.2.0-linux-x86_64.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-server-0.2.0-linux-x86_64.tar.gz) | `29a9788346b659dc2ca47e5d4b60087103bf4faf89bc7bb3c17aae2abd22d657` |
| **Web 临时协助静态包** | [huixudesk-web-assist-0.2.0.tar.gz](https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v0.2.0/huixudesk-web-assist-0.2.0.tar.gz) | `deceabc402ec2b45e9b6dd91b0596197e723f40392d5298693395ba1ab3c49b2` |

---

## 二、服务器选型与防火墙端口要求

### 1. 服务器配置建议
- **个人 / 家庭多设备自用**：`1 vCPU + 1~2 GB RAM` + `20 GB SSD`（`huixudesk-server` 空闲内存仅约 `15~30 MB`；90%+ 场景下 STUN 打洞成功后走 P2P 点对点直连，不占服务器中继流量）。
- **小型团队（5~20 人）**：`2 vCPU + 2~4 GB RAM`，建议开启 **IPv6** 双栈。
- **域名准备**：将一个二级域名（例如 `desk.yourdomain.com`）添加 `A` 记录（有 IPv6 可加 `AAAA` 记录）指向服务器公网 IP。若使用 Cloudflare 管理 DNS，请务必设为 **DNS Only（灰色云朵，不开启 CDN 代理）**，否则 `UDP 21116` 中继包会被拦截。

### 2. 云安全组与宿主机防火墙端口矩阵

| 协议与端口 | 公网放行策略 | 用途说明 |
| :--- | :--- | :--- |
| **`TCP 80`** | **必须对公网放行** | Caddy / Certbot 自动完成 Let's Encrypt HTTP-01 域名证书签发与续签，并自动跳转 HTTPS |
| **`TCP 443`** | **必须对公网放行** | TLS 1.3 加密入口：同源承载 `/ws/signal` 信令、`/ws/relay/*`（UDP 受阻时的 TCP-443 兜底中继）、`/api/v1/*` 与 `/assist/` Web 协助页 |
| **`UDP 21116`** | **必须对公网放行（推荐 IPv4+IPv6）** | STUN 公网地址反射与低延迟 `VRLY` UDP 密文中继主通道 |
| **`TCP 21118`** | **禁止对公网放行（仅限 `127.0.0.1`）** | `huixudesk-server` 本机回环内部监听端口，仅允许本机 Caddy / Nginx 反代转发 |

---

## 三、Ubuntu / Debian 裸机一键部署教程（systemd + Caddy 自动 TLS 1.3 + Web 协助页）

适用系统：Ubuntu 22.04 / 24.04 LTS、Debian 12+（`x86_64`）。
确认域名 DNS 已解析到服务器 IP 且云厂商网页安全组已放行 `TCP 22/80/443` 与 `UDP 21116` 后，以 `root` 登录服务器，**将第一行的 `desk.yourdomain.com` 改为您的真实域名**并依次执行：

### 步骤 1：下载、校验并解压官方发布包

```bash
export DOMAIN="desk.yourdomain.com"
export VER="0.2.0"
export BASE_URL="https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v${VER}"

WORKDIR="$(mktemp -d)" && cd "$WORKDIR"

curl -fLO "${BASE_URL}/huixudesk-server-${VER}-linux-x86_64.tar.gz"
curl -fLO "${BASE_URL}/huixudesk-web-assist-${VER}.tar.gz"
curl -fLO "${BASE_URL}/SHA256SUMS.txt"
sha256sum --ignore-missing -c SHA256SUMS.txt

tar -xzf "huixudesk-server-${VER}-linux-x86_64.tar.gz"
tar -xzf "huixudesk-web-assist-${VER}.tar.gz"
```

> **目录层级说明**：服务端压缩包解压后，可执行文件位于 `./huixudesk-server-${VER}-linux-x86_64/huixudesk-server`，配置与服务模板位于子目录 **`./huixudesk-server-${VER}-linux-x86_64/deploy/`**。

### 步骤 2：安装低权限系统用户、配置文件、systemd 服务与 Web 协助静态页

```bash
SRV_DIR="${WORKDIR}/huixudesk-server-${VER}-linux-x86_64"
WEB_DIR="${WORKDIR}/huixudesk-web-assist-${VER}"

id -u huixudesk >/dev/null 2>&1 || useradd --system --home-dir /var/lib/huixudesk --shell /usr/sbin/nologin huixudesk
install -d -m 0700 -o huixudesk -g huixudesk /var/lib/huixudesk
install -d -m 0750 -o root -g huixudesk /etc/huixudesk

install -m 0755 "${SRV_DIR}/huixudesk-server" /usr/local/bin/huixudesk-server
install -m 0640 -o root -g huixudesk "${SRV_DIR}/deploy/huixudesk-server.yaml.example" /etc/huixudesk/huixudesk-server.yaml.example
[ -f /etc/huixudesk/huixudesk-server.yaml ] || install -m 0640 -o root -g huixudesk "${SRV_DIR}/deploy/huixudesk-server.yaml.example" /etc/huixudesk/huixudesk-server.yaml
install -m 0644 "${SRV_DIR}/deploy/systemd/huixudesk-server.service" /etc/systemd/system/huixudesk-server.service

install -d -m 0755 /var/www/huixudesk-assist
cp -a "${WEB_DIR}/." /var/www/huixudesk-assist/
chown -R root:root /var/www/huixudesk-assist
chmod -R a+rX /var/www/huixudesk-assist
```

### 步骤 3：生成随机高强度访问密钥并启动 `huixudesk-server`

```bash
ACCESS_KEY="$(openssl rand -hex 32)"

umask 027
cat >/etc/huixudesk/server.env <<EOF
HUIXUDESK_PUBLIC_DOMAIN=${DOMAIN}
HUIXUDESK_PUBLIC_RELAY_ADDR=${DOMAIN}:21116
HUIXUDESK_UDP_BIND=0.0.0.0:21116
HUIXUDESK_HTTP_BIND=127.0.0.1:21118
HUIXUDESK_TRUSTED_PROXIES=127.0.0.1/32,::1/128
HUIXUDESK_DATABASE_URL=sqlite:///var/lib/huixudesk/huixudesk.db?mode=rwc
HUIXUDESK_ACCESS_KEY=${ACCESS_KEY}
RUST_LOG=info
EOF
chown root:huixudesk /etc/huixudesk/server.env
chmod 0640 /etc/huixudesk/server.env

systemctl daemon-reload
systemctl enable --now huixudesk-server
systemctl is-active huixudesk-server
```

### 步骤 4：安装 Caddy 自动签发 TLS 1.3 证书并开启防火墙

```bash
apt-get update -qq
apt-get install -y -qq debian-keyring debian-archive-keyring apt-transport-https curl ufw gnupg

curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
  | gpg --dearmor --yes -o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
curl -1sLf 'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
  >/etc/apt/sources.list.d/caddy-stable.list

apt-get update -qq && apt-get install -y -qq caddy

sed "s/desk\.yourdomain\.com/${DOMAIN}/g" "${SRV_DIR}/deploy/Caddyfile.example" >/etc/caddy/Caddyfile
caddy fmt --overwrite /etc/caddy/Caddyfile
caddy validate --config /etc/caddy/Caddyfile
systemctl enable --now caddy
systemctl reload caddy

ufw allow 22/tcp
ufw allow 80/tcp
ufw allow 443/tcp
ufw allow 21116/udp
ufw --force enable

cd /root && rm -rf "$WORKDIR"
```

*(若服务器已有 Nginx 占用 443 端口，可跳过安装 Caddy，将 Web 协助包放到 `/var/www/huixudesk/assist/` 并使用包内 `deploy/nginx-huixudesk.conf.example` 配置反代。)*

### 步骤 5：验收健康检查并获取访问密钥

```bash
echo "=========================================="
echo "服务端状态: $(systemctl is-active huixudesk-server) | Caddy 状态: $(systemctl is-active caddy)"
echo "HTTPS 健康检查: $(curl -fsS https://${DOMAIN}/health)"
echo "Web 临时协助页: https://${DOMAIN}/assist/"
echo "客户端访问密钥（请妥善复制保管）："
grep '^HUIXUDESK_ACCESS_KEY=' /etc/huixudesk/server.env | cut -d= -f2-
echo "=========================================="
```

返回 `{"status":"ok"}` 即代表私有服务端已部署成功！

---

## 四、客户端（电脑与手机/平板）接入配置

要实现任意跨网互连，**被控电脑**与**主控电脑/手机/平板**均需填入同一私有服务器地址与访问密钥：

1. **桌面端（Linux / Windows / macOS）**：
   - 打开汇序云桌面 → 左侧点击 **「网络与节点」** → 点击 **「配置私有服务器」**；
   - **云服务器地址**：填写您的域名（如 `desk.yourdomain.com`，软件自动补全为 `wss://desk.yourdomain.com/ws/signal`）；
   - **访问密钥（Access Key）**：粘贴上方输出的 `HUIXUDESK_ACCESS_KEY`；
   - 点击 **「测试连通性」** 通过后点击 **「保存配置」**（可点「复制配置串给其他设备」同步给手机）。
2. **移动端（Android / iOS）**：
   - 打开汇序云桌面 App → 底部 **「我的」** → **「私有服务器」** → **「主服务器地址 → 配置」**；
   - 填入同一域名与访问密钥（或「从剪贴板导入」），测试连通性通过后保存即可通过 **9 位设备 ID** 跨全网秒连。

---

## 五、服务端平滑升级（保留原有密钥与数据）

后续升级新版本时，仅替换二进制与 Web 协助静态文件并重启服务，切勿覆盖 `/etc/huixudesk/server.env`：

```bash
export VER="0.2.0" # 替换为新版本号
TMP_UP="$(mktemp -d)" && cd "$TMP_UP"
curl -fLO "https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v${VER}/huixudesk-server-${VER}-linux-x86_64.tar.gz"
curl -fLO "https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v${VER}/huixudesk-web-assist-${VER}.tar.gz"
curl -fLO "https://github.com/huixuyun/Huixuyun-app/releases/download/desk-v${VER}/SHA256SUMS.txt"
sha256sum --ignore-missing -c SHA256SUMS.txt

tar -xzf "huixudesk-server-${VER}-linux-x86_64.tar.gz"
tar -xzf "huixudesk-web-assist-${VER}.tar.gz"

install -m 0755 "./huixudesk-server-${VER}-linux-x86_64/huixudesk-server" /usr/local/bin/huixudesk-server
if [ -d /var/www/huixudesk/assist ]; then
  cp -a "./huixudesk-web-assist-${VER}/." /var/www/huixudesk/assist/
else
  install -d -m 0755 /var/www/huixudesk-assist
  cp -a "./huixudesk-web-assist-${VER}/." /var/www/huixudesk-assist/
fi
systemctl restart huixudesk-server
cd /root && rm -rf "$TMP_UP"
```

---

- **项目主页**：https://github.com/huixuyun/Huixuyun-app/tree/main/Desk
- **Release 页面**：https://github.com/huixuyun/Huixuyun-app/releases/tag/desk-v0.2.0
- **联系邮箱**：`huixuyun@gmail.com`

[← 返回 HuixuDesk 目录](../README.md) · [返回总下载中心](../../README.md)
