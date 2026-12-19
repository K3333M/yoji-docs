---
title: Self-Hosting & Operations
description: Deploy Yoji in 3 minutes with Docker Compose, configure everything live in /admin, add HTTPS, and manage backups & upgrades.
icon: database
---

# Self-Hosting & Operations

Yoji ships as a **single All-in-One container + PostgreSQL 16**: one image serves the Go API, embedded Admin Console (`/admin/`), bilingual Landing Page (`/`), public SSR docs (`/s/`), and same-origin responsive Web App (`/#/`).

- **No WeChat Mini Program required**: Password sign-in and OAuth/OIDC work out of the box.
- **Tiny footprint**: Base stack (`yoji + postgres`) stays under ~150 MB RAM — ideal for a 1C1G VPS or home NAS.
- **Live web configuration**: Beyond 3 bootstrap environment variables, all app settings and integrations are encrypted in PostgreSQL and hot-reloaded from `/admin/`.

## 1. Three-Minute Launch (Docker Compose)

Prerequisites: **Docker 24+** and **Docker Compose v2**.

{% stepper %}
{% step %}
### Clone and Create `.env`

```bash
git clone https://github.com/<owner>/yoji.git yoji
cd yoji
cp .env.example .env
```

Fill in the **3 required values** at the top of `.env`:

{% code title=".env" lineNumbers="true" %}
```env
# 1. Strong PostgreSQL password
POSTGRES_PASSWORD=your-strong-db-password

# 2. Master secret (generate via: openssl rand -hex 32)
JWT_SECRET=your-64-char-hex-secret

# 3. Public base URL without trailing slash
PUBLIC_URL=https://yoji.example.com
```
{% endcode %}
{% endstep %}

{% step %}
### Start Services & Verify Health

```bash
docker compose up -d
```

Database migrations run automatically on startup. After 5–10 seconds, verify:

```bash
curl http://127.0.0.1:18787/healthz
# Expected: {"ok":true,"version":"1.7.8"}
```
{% endstep %}

{% step %}
### Bootstrap the First Admin in Browser

Open `https://your-domain/admin/`. On a fresh database, Yoji guides you through creating the initial super-admin account directly in the browser.

> For unattended deployments, set `ADMIN_USERNAME` and `ADMIN_PASSWORD` in `.env` to idempotently bootstrap the first admin at startup.
{% endstep %}
{% endstepper %}

## 2. HTTPS Reverse Proxy

Always terminate HTTPS in front of Yoji in production (required for Web Crypto BYOS encryption, Web Push, and `Secure` cookies) and keep `YOJI_LISTEN=127.0.0.1:18787`.

{% tabs %}
{% tab title="Caddy (Automatic TLS)" %}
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
Make sure `TRUSTED_PROXIES` in `.env` covers your reverse proxy subnet so rate limits and audit logs record true client IPs.
{% endhint %}

## 3. Live Configuration in `/admin/`

All sensitive credentials saved in `/admin/` are encrypted at rest with AES-256-GCM derived from `JWT_SECRET`:

- **Site & Self-Hosting**: Set the **Source Repo URL** and **Documentation URL** displayed in the Landing navbar, toggle Web Push (auto-generates persistent VAPID keys), control the unauthenticated BYOS relay, allow private-LAN upstreams (for home NAS WebDAV / MinIO / Gitea), and manage CORS origins.
- **Third-Party Integrations (`/admin/#/integrations`)**:
  - **Unified GitHub Integration**: Use the one-click **Create GitHub App** manifest flow to automatically register both Notes repository connection callbacks and sign-in callbacks; toggle **"Reuse GitHub App credentials for sign-in"** so you don't need to maintain a separate OAuth App.
  - **OAuth2 & Multiple Custom OIDC**: Enable Linux.do (with trust-level and silenced-user gates), Gitee, QQ, Google, and add **any number of custom OIDC providers** (`oidc-<slug>`, such as Authentik, Keycloak, Authing, Casdoor, or corporate SSO) with `.well-known/openid-configuration` auto-discovery.
  - **WeChat Integration**: Configure Mini Program and Official Account credentials with one-click connectivity tests.
- **AI Receipt & Text Recognition**: Enter any OpenAI-compatible endpoint under **Apps → Ledger → Recognition**, or run `docker compose --profile ai up -d` with a local GGUF model in `./models/` and point to `http://ocr:8000` + `http://llm:8080`.
- **Other Git Notes Platforms**: GitLab, self-hosted Gitea / Forgejo, Gitee, and generic HTTPS Git require zero server configuration — users connect directly from **Notes → Accounts & Repos**.

## 4. Connect Official Native Clients to Your Self-Hosted Server

Once your self-hosted container is live, you **do not need to build your own desktop or mobile apps**:

1. Install the official **macOS / Windows / Linux / Android / iOS** native app (Tauri v2).
2. On first launch, choose **Connect to Self-Hosted Server** and enter your `PUBLIC_URL` (e.g., `https://yoji.example.com` or your home LAN address).
3. Switch freely between Local-Only, Self-Hosted, or Official Cloud anytime under **Settings → Server & Connection**.

{% hint style="success" %}
Native clients talk to your server through Tauri's host networking bridge, so **no browser CORS allowlist tuning is needed** even for LAN/NAS instances.
{% endhint %}

## 5. Backup, Restore & Upgrades

```bash
# Backup PostgreSQL
docker compose exec -T db pg_dump -U yoji yoji | gzip > yoji-backup-$(date +%Y%m%d).sql.gz

# Restore into an empty database
gunzip -c yoji-backup-20261202.sql.gz | docker compose exec -T db psql -U yoji -d yoji

# Upgrade (migrations run automatically on startup)
git pull
docker compose up -d --build
```

{% content-ref url="module-dev.md" %}
[Architecture & Module Development](module-dev.md)
{% endcontent-ref %}
