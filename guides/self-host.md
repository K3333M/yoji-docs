---
title: 私有化部署与运维指南
description: 使用 Docker Compose 在 3 分钟内完成小有纪私有化部署、网页后台在线配置、HTTPS 反代与数据备份升级。
icon: database
---

# 私有化部署与运维指南

小有纪采用 **单容器 All-in-One + PostgreSQL 16** 架构：一个轻量镜像同时承载 Go API、内嵌管理后台（`/admin/`）、双语产品首页（`/`）、公开文档站（`/s/`）以及同源自适应的 H5 网页版（`/#/`）。

- **无需微信小程序**：纯自建模式下开箱即用账号密码与多种 OAuth 登录。
- **极低资源占用**：基础模式（`yoji + postgres`）常驻内存不到 150 MB，1C1G VPS 或家用 NAS 均可流畅运行。
- **后台在线热改**：除 3 个启动前必填项外，其余业务与集成配置全部在 `/admin/` 网页后台加密入库、即时生效，无需修改 `.env` 或重启容器。

## 1. 三分钟快速启动（Docker Compose）

确保服务器已安装 **Docker 24+** 与 **Docker Compose v2**。

{% stepper %}
{% step %}
### 克隆仓库并准备 `.env`

```bash
git clone https://github.com/<owner>/yoji.git yoji
cd yoji
cp .env.example .env
```

打开 `.env`，只需填写最上方的 **3 个必填项**：

{% code title=".env" lineNumbers="true" %}
```env
# 1. 数据库密码（替换为强密码）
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
### 启动服务并检查健康状态

```bash
docker compose up -d
```

服务启动时会自动执行 PostgreSQL 表结构迁移。等待 5–10 秒后检查：

```bash
curl http://127.0.0.1:18787/healthz
# 返回 {"ok":true,"version":"1.7.8"} 即表示就绪
```
{% endstep %}

{% step %}
### 网页端初始化首个管理员

访问 `https://你的域名/admin/`，全新空库会自动进入 **「首次启动 · 初始化管理员」** 引导页，设置管理员账号与密码后即可进入管理后台。

> 如需无人值守自动化部署，也可在 `.env` 额外填写 `ADMIN_USERNAME` 与 `ADMIN_PASSWORD`，启动时自动幂等创建超级管理员。
{% endstep %}
{% endstepper %}

## 2. 配置 HTTPS 反向代理

生产环境请务必通过反向代理启用 HTTPS（浏览器 Web Crypto 端到端加密、Web Push 通知与 `Secure` Cookie 均依赖 HTTPS），并将 `.env` 中的 `YOJI_LISTEN` 设为 `127.0.0.1:18787`。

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
请确认 `.env` 中的 `TRUSTED_PROXIES` 覆盖反向代理所在网段（默认已包含 `127.0.0.1` 与常见 Docker 私网段），以便服务端按真实客户端 IP 限速与审计。
{% endhint %}

## 3. 管理后台在线配置清单

登录 `/admin/` 后，以下能力均可直接在线配置并热生效（所有敏感密钥均基于 `JWT_SECRET` 派生的 AES-256-GCM 加密落库）：

- **站点与自建配置**：配置 Landing 页导航中的 **开源仓库地址** 与 **系统文档地址**、一键开启浏览器 Web Push（自动生成持久化 VAPID 密钥）、开关未登录 BYOS 同步中继、开启局域网内网上游（连接 NAS WebDAV / MinIO / 自建 Gitea）与配置 CORS 白名单。
- **第三方集成（`/admin/#/integrations` 统一管理）**：
  - **GitHub 一体化集成**：支持在后台点击「一键创建 GitHub App」，Manifest 自动同时注册笔记仓库连接回调与第三方登录回调；配置完成后可一键开启「复用此 GitHub App 凭据用于登录」，无需再单独创建 OAuth App。
  - **OAuth2 与多自定义 OIDC**：按需启用 Linux.do（支持信任等级门禁与沉默账号拦截）、Gitee、QQ 互联、Google，并支持添加 **任意多个自定义 OIDC 提供商**（如 Authing、Keycloak、Authentik、Casdoor、企业 SSO，独立标识 `oidc-<slug>`，支持 `.well-known/openid-configuration` 自动发现）。
  - **微信集成**：在线填写微信小程序 / 公众号的 AppID、AppSecret、消息推送 Token 与每日提醒模板，支持一键测试连通性。
- **AI 记账识别**：在「应用 → 记账 → 记账识别」中填写任意 OpenAI 兼容接口（OpenAI / DeepSeek / 通义 / Ollama / vLLM 等）；如需本地离线识别，将 GGUF 模型放入 `./models/` 并执行 `docker compose --profile ai up -d`，随后在后台填入 `http://ocr:8000` 与 `http://llm:8080` 即可。
- **其他 Git 笔记平台**：GitLab、自建 Gitea / Forgejo、Gitee 与通用 HTTPS Git 均无需后台配置，用户在网页端「笔记 → 账号与仓库」直接连接即可。

## 4. 使用官方全端原生客户端直连你的自建服务

自建后端上线后，你**无需自己重新编译桌面端或手机 App**：

1. 直接安装小有纪官方发布的 **macOS / Windows / Linux / Android / iOS 原生客户端**（Tauri v2）。
2. 首次启动时选择 **「连接我的自建服务」**，填入你的 `PUBLIC_URL`（如 `https://yoji.example.com` 或内网 NAS 地址）。
3. 之后任何时候都可以在 **「设置 → 服务与连接」** 中重新切换为纯本地、其他自建实例或官方服务。

{% hint style="success" %}
原生客户端通过 Tauri 宿主网络桥接直连你的服务器，**无需额外配置浏览器 CORS 跨域白名单**；同一套客户端即可在所有设备上流畅使用笔记、手帐、记账与全部生活应用。
{% endhint %}

## 5. 备份、恢复与版本升级

```bash
# 1. 数据库备份
docker compose exec -T db pg_dump -U yoji yoji | gzip > yoji-backup-$(date +%Y%m%d).sql.gz

# 2. 数据库恢复（在空库上执行）
gunzip -c yoji-backup-20261202.sql.gz | docker compose exec -T db psql -U yoji -d yoji

# 3. 升级到最新版本（启动时自动执行增量数据库迁移）
git pull
docker compose up -d --build
```
