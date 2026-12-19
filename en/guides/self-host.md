---
title: Docker Quick Start
description: Launch Yoji's All-in-One Docker Compose stack in 3 minutes, configure Caddy/Nginx HTTPS reverse proxy, and connect official native clients directly.
icon: database
---

# Docker Quick Start

Yoji ships as a **single All-in-One container + PostgreSQL 16**: one image serves the Go API, Admin Console (`/admin/`), bilingual Landing Page (`/`), public SSR docs (`/docs/` and `/s/`), and same-origin Web App (`/#/`).

- **Requirements**: Docker 24+ and Docker Compose v2; base footprint `< 150 MB` RAM — runs smoothly on a 1C1G VPS or home NAS.
- **No WeChat Mini Program needed**: Password sign-in and OAuth / OIDC work out of the box.

## 1. Launch Services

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
### Start Containers & Verify Health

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
### Bootstrap the First Super-Admin

Open `https://<your-domain>/admin/`. On a fresh database, Yoji guides you through creating the first super-admin directly in the browser.

> For unattended deployments, set `ADMIN_USERNAME` and `ADMIN_PASSWORD` in `.env` to bootstrap idempotently at startup.
{% endstep %}
{% endstepper %}

## 2. Configure HTTPS Reverse Proxy

Always terminate HTTPS in production (required for Web Crypto BYOS encryption, Web Push, and `Secure` cookies) and keep `YOJI_LISTEN=127.0.0.1:18787`.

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
Ensure `TRUSTED_PROXIES` in `.env` covers your reverse proxy subnet so rate limits and audit logs capture real client IPs.
{% endhint %}

## 3. Connect Official Native Clients Directly

Once your container is running, you do not need to build your own apps:

1. Install the official **macOS / Windows / Linux / Android / iOS** native client.
2. On first launch, choose **Connect to Self-Hosted Server** and enter your `PUBLIC_URL` (or home LAN address).
3. Native clients connect through Tauri's host networking bridge, so **no browser CORS allowlist tuning is needed**.

{% content-ref url="admin-integrations.md" %}
[Next: Admin Console & Integrations](admin-integrations.md)
{% endcontent-ref %}
