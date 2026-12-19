---
title: Backup, Upgrades & FAQ
description: PostgreSQL backup and restore commands, automatic migration upgrades, and troubleshooting for deployment, sync, native clients, and MCP.
icon: help-circle
---

# Backup, Upgrades & FAQ

## 1. Database Backup & Restore

Schedule daily compressed PostgreSQL dumps and copy them off-host:

```bash
# 1. Create compressed backup
docker compose exec -T db pg_dump -U yoji yoji | gzip > yoji-backup-$(date +%Y%m%d).sql.gz

# 2. Restore into an empty database
gunzip -c yoji-backup-20261219.sql.gz | docker compose exec -T db psql -U yoji -d yoji
```

{% hint style="warning" %}
**What else to back up**: In addition to PostgreSQL, safely back up **`JWT_SECRET`** from `.env` (required to decrypt saved integration secrets) and your mounted storage volume (`/data/storage`).
{% endhint %}

## 2. Upgrading Yoji

Database migrations run automatically and idempotently on container boot:

```bash
git pull
docker compose up -d --build
```

Verify the running version via `/healthz`:

```bash
curl http://127.0.0.1:18787/healthz
```

## 3. Troubleshooting (FAQ)

### Browser WebDAV sync fails with CORS errors

- **Recommended**: Use the official **Tauri v2 native app** on desktop or mobile, which connects via the host network stack and bypasses browser CORS restrictions.
- **Browser workaround**: Enable the same-origin BYOS relay (`/v1/sync/relay`) in `/admin/` under **Site & Self-Hosting** (and allow private LAN upstreams if targeting a home NAS).

### I chose the wrong connection mode in the native client

Open **Settings → Server & Connection** anytime to switch freely between Local-Only, Self-Hosted, and Official Cloud without reinstalling.

### Third-party sign-in stops working after changing `JWT_SECRET`

Saved OAuth/GitHub secrets in PostgreSQL are encrypted with a key derived from `JWT_SECRET`. Keep `JWT_SECRET` identical when migrating servers, or re-save integration secrets in `/admin/#/integrations` after rotating it.

### AI client returns unauthorized or missing tools on `/mcp`

1. Verify the URL is `https://<your-domain>/mcp` over HTTPS;
2. When using a PAT, check the header `Authorization: Bearer yjn_...`;
3. Check the token's authorized **modules** (`notes`, `journal`, `ledger`, `life`) and **permission tier** (`read` tokens intentionally hide write tools).

{% content-ref url="../philosophy.md" %}
[Next: Design Principles & Architecture](../philosophy.md)
{% endcontent-ref %}
