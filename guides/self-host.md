---
title: Docker 快速部署
description: 使用 Docker Compose 在个人 VPS 或家用 NAS 上三分钟启动小有纪 All-in-One 容器、配置 HTTPS 反向代理，并用官方全端客户端直连。
icon: database
---

# Docker 快速部署

小有纪后端采用 **单容器 All-in-One + PostgreSQL 16** 架构：一个镜像内嵌 Go API、管理后台（`/admin/`）、双语产品首页（`/`）、公开文档站（`/docs/` 与 `/s/`）以及同源网页版（`/#/`）。

- **资源要求**：Docker 24+、Docker Compose v2；基础模式常驻内存 `< 150 MB`，1C1G VPS 或家用 NAS 即可流畅运行。
- **零微信小程序依赖**：自建实例开箱支持账号密码登录与任意 OAuth / OIDC 登录。

## 1. 启动服务

{% stepper %}
{% step %}
### 克隆仓库并创建 `.env`

```bash
git clone https://github.com/<owner>/yoji.git yoji
cd yoji
cp .env.example .env
```

只需填写最上方的 **3 个必填项**：

{% code title=".env" lineNumbers="true" %}
```env
# 1. PostgreSQL 数据库密码（请替换为强密码）
POSTGRES_PASSWORD=your-strong-db-password

# 2. 主密钥（执行 openssl rand -hex 32 生成，至少 32 字节）
JWT_SECRET=your-64-char-hex-secret

# 3. 对外访问地址（不带末尾斜杠）
# 本机体验填 http://localhost:18787；公网部署填 https://yoji.example.com
PUBLIC_URL=https://yoji.example.com
```
{% endcode %}
{% endstep %}

{% step %}
### 启动容器并检查健康状态

```bash
docker compose up -d
```

首次启动会自动执行数据库迁移。等待 5–10 秒后检查：

```bash
curl http://127.0.0.1:18787/healthz
# 返回 {"ok":true,"version":"1.7.8"} 即表示服务就绪
```
{% endstep %}

{% step %}
### 初始化首个超级管理员

浏览器访问 `https://<你的域名>/admin/`，全新空库会自动进入 **「首次启动 · 初始化管理员」** 引导页，创建管理员账号即可进入后台。

> 如需无人值守部署，可在 `.env` 中额外设置 `ADMIN_USERNAME` 与 `ADMIN_PASSWORD`，启动时自动幂等创建。
{% endstep %}
{% endstepper %}

## 2. 配置 HTTPS 反向代理

生产环境强烈建议配置 HTTPS（Web Crypto BYOS 加密、Web Push 通知与 `Secure` Cookie 均依赖 HTTPS），并保持 `.env` 中的 `YOJI_LISTEN=127.0.0.1:18787`。

{% tabs %}
{% tab title="Caddy（推荐，自动 TLS）" %}
{% code title="Caddyfile" lineNumbers="true" %}
```caddyfile
yoji.example.com {
    reverse_proxy 127.0.0.1:18787
}
```
{% endcode %}
{% endtab %}
{% tab title="Nginx" %}
{% code title="yoji.conf" lineNumbers="true" %}
```nginx
server {
    listen 443 ssl http2;
    server_name yoji.example.com;

    client_max_body_size 20m;

    location / {
        proxy_pass http://127.0.0.1:18787;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```
{% endcode %}
{% endtab %}
{% endtabs %}

{% hint style="warning" %}
请确认 `.env` 中的 `TRUSTED_PROXIES` 包含反向代理所在网段（默认已包含 `127.0.0.1` 与常见 Docker 私网段），确保限速与审计日志获取真实客户端 IP。
{% endhint %}

## 3. 使用官方全端客户端直连自建服务

服务端上线后，无需自己编译桌面端或手机 App：

1. 直接安装官方发布的 **macOS / Windows / Linux / Android / iOS** 原生客户端。
2. 首次启动选择 **「连接自建服务」**，填入你的 `PUBLIC_URL`（或家庭局域网 NAS 地址）。
3. 原生客户端通过本地宿主网络桥接直连，**无需配置浏览器 CORS 白名单**；后续随时可在「设置 → 服务与连接」切换模式。

{% content-ref url="admin-integrations.md" %}
[下一步：后台配置与第三方集成](admin-integrations.md)
{% endcontent-ref %}
