---
title: Offline-First & Data Sovereignty
description: How Yoji handles local sharded storage, clock-independent sync queues, BYOS end-to-end encryption (WebDAV / S3), and custom servers.
icon: shield-check
---

# Offline-First & Data Sovereignty

Personal growth logs and financial records span years. Yoji's storage engine is built from day one so that <mark>you retain complete ownership and portability of your data</mark>.

## 1. Four Storage Modes — Switch Anytime

| Mode | Best For | Where Data Lives | Account Required |
|---|---|---|---|
| **Local-Only** | Trying out Yoji or single-device privacy | Local device storage only | No |
| **BYOS (Bring Your Own Storage)** | Zero-knowledge sync via NAS or cloud drive | Your WebDAV or S3-compatible bucket | No |
| **Hosted / Self-Hosted Sync** | Seamless multi-device sync, shared books, MCP, Notes | Your chosen Yoji PostgreSQL backend | Yes |
| **Git Repositories (Notes)** | Knowledge bases & long-term publishing | Your GitHub / Gitea / GitLab / Gitee repo | Yes |

## 2. Offline-First & Reliable Sync

Core recording flows stay instant even in airplane mode:

- **Monthly Shards & Serialized Write Queue**: Logs persist in monthly shards (`yoji.v3.logs.YYYY-MM`) through a coalescing serialized write queue with automatic retry.
- **Clock-Independent Dirty Set**: Local mutations register in a persistent pending queue rather than relying on device clock comparisons, preventing dropped records when device clocks drift.
- **Record-Level LWW & Tombstones**: Sync merges at the individual record or private storage key level, using tombstones for deletes so concurrent additions across devices never overwrite each other.

## 3. BYOS: Client-Side End-to-End Encryption (WebDAV / S3)

Under **Settings → Data & Storage → BYOS Sync**, connect any WebDAV server or S3-compatible service (AWS S3, Cloudflare R2, MinIO, Aliyun OSS):

- **Client-Side AES-256-GCM**: When you set an encryption passphrase, every shard is encrypted in your browser via Web Crypto before upload. Neither your storage provider nor any relay ever sees plaintext.
- **Optional Same-Origin Relay**: For WebDAV endpoints that do not emit browser CORS headers, instance admins can toggle `/v1/sync/relay` in `/admin` (forwarding only opaque ciphertext).

{% hint style="warning" %}
Store your BYOS encryption passphrase safely. Because encryption is strictly zero-knowledge on the client, no server can recover forgotten passphrases.
{% endhint %}

## 4. Custom Backend & Full Data Export

- **Point to Any Instance**: Switch the client to your own `https://your-yoji-domain` anytime from sign-in or settings.
- **Clean Exports**: Export ledgers as CSV/JSON, download full local backups, and clone your Notes directly via Git.

{% content-ref url="../guides/ai-mcp.md" %}
[AI Assistant & Unified MCP](../guides/ai-mcp.md)
{% endcontent-ref %}
