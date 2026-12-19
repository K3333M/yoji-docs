---
title: BYOS Vault Sync
description: Configure your own WebDAV or S3-compatible storage as a Unified Vault with client-side AES-256-GCM encryption, module-level Immich/Git overrides, and passwordless family sharing.
icon: lock
---

# BYOS Vault Sync

**BYOS (Bring Your Own Storage) Vault** lets you sync structured records and journal media across devices using your own NAS, cloud drive, or object storage — with no hosted database required.

## 1. What Unified Vault Covers

Configure one connection under **Settings → Data & Storage → BYOS Sync**, and Yoji automatically shares it across:

- Daily log shards (Habits, Workouts, Weight, Study, Anniversaries, Ledger);
- Module configuration and appearance preferences;
- **Journal entries and photo attachments**.

## 2. Supported Storage Protocols

{% tabs %}
{% tab title="WebDAV" %}
Compatible with self-hosted and commercial WebDAV servers:

- **Home NAS / Self-Hosted**: Nextcloud, OwnCloud, Synology / fnOS WebDAV, Alist / OpenList, Caddy WebDAV;
- **Cloud Drives**: Standard WebDAV-enabled providers such as Jianguoyun.

Required fields: Server URL (with path prefix), username, and app-specific password.
{% endtab %}
{% tab title="S3-Compatible Object Storage" %}
Compatible with standard S3 APIs:

- **Self-Hosted**: MinIO, RustFS, Garage, Ceph RGW;
- **Cloud**: Cloudflare R2, AWS S3, Aliyun OSS, Tencent COS, Backblaze B2.

Required fields: Endpoint, Bucket, Region, Access Key ID, Secret Access Key, and optional key prefix.
{% endtab %}
{% endtabs %}

## 3. Client-Side AES-256-GCM Zero-Knowledge Encryption

When you configure an **Encryption Passphrase**:

1. Your device derives the encryption key locally using Web Crypto / native crypto APIs;
2. Every shard is encrypted with **AES-256-GCM** before leaving the device;
3. Neither your storage provider nor any relay ever sees plaintext.

{% hint style="warning" %}
**Store your encryption passphrase safely.** Because encryption is strictly zero-knowledge on the client, no server can recover a forgotten passphrase.
{% endhint %}

## 4. Direct Networking vs. Browser CORS

- **Native Clients (Tauri v2)**: Connect directly to your WebDAV / S3 endpoint via the native host network stack — **no browser CORS headers required**, even for home LAN NAS/MinIO servers.
- **Web App (Browser)**: If a public WebDAV server omits CORS headers, instance admins can toggle the optional same-origin ciphertext relay `/v1/sync/relay` under `/admin/` (never touches keys or passphrases).

## 5. Module Overrides & Family Space Sharing

- **Module-Level Overrides**: Keep Unified Vault as your default while binding **Notes** to your Git repositories and **Journal photos** directly to a self-hosted **Immich** library.
- **Passwordless Family Space Sharing**: Share curated family journals or collaborative spaces via scoped space access without exposing your master vault credentials or master encryption passphrase.

{% content-ref url="ai-mcp.md" %}
[Next: Connect AI Assistants](ai-mcp.md)
{% endcontent-ref %}
