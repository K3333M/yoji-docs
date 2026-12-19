---
title: Data Privacy & Unified Storage (BYOS Vault)
description: Explore Yoji's L0–L4 data sovereignty spectrum, Unified BYOS Vault (WebDAV / S3 + AES-256-GCM E2EE), passwordless family space sharing, module overrides (Git / Immich), and native direct sync.
icon: shield
tags:
  - Privacy
  - BYOS
  - E2EE
  - WebDAV
  - S3
  - Immich
---

# Data Privacy & Unified Storage (BYOS Vault)

Personal logs, finances, knowledge bases, and family photos span decades. Yoji's storage layer is unified from the ground up so <mark>every app shares one clean private storage abstraction and you always keep physical ownership and exit freedom</mark>.

## 1. The L0–L4 Data Sovereignty Spectrum

| Level | Mode | Where Data & Media Live | Account Needed | Best For |
|---|---|---|---|---|
| **L0** | **Local-Only** | Local sharded device storage only | No | Zero-friction evaluation or single-device privacy |
| **L1** | **Unified BYOS Vault (E2EE)** | Your own **WebDAV** (Nextcloud / Alist / NAS) or **S3-compatible** bucket (MinIO / R2 / AWS S3) | No | Zero-knowledge multi-device sync via your own drive/NAS |
| **L2** | **Self-Hosted All-in-One Backend** | Your server's PostgreSQL + local/object storage | Yes (your DB) | VPS / NAS self-hosters pairing with official native apps |
| **L3** | **Module-Level Native Backends** | Notes in your **Git repos** (GitHub/Gitea/GitLab/Gitee); Journal photos directly in **Immich** | Per module | Power users keeping docs in Git and originals in Immich |
| **L4** | **Official Hosted Cloud** | Managed PostgreSQL with full export and anytime switch to L0/L1/L2 | Yes | Zero-ops instant start |

## 2. Unified BYOS Vault: Configure Once, Reuse Everywhere

Instead of configuring a different sync backend per app, Yoji consolidates storage behind a **Unified Vault**:

- **Structured Shards + Media Under One Roof**: Configure WebDAV or S3 once under **Settings → Data & Storage** — daily trackers, ledgers, habits, and **Journal entries & photos** all archive cleanly into your private namespace.
- **Client-Side AES-256-GCM Zero-Knowledge E2EE**: When you set an encryption passphrase, every shard is encrypted on your device before leaving it. Neither your cloud drive nor any relay ever sees plaintext.
- **Passwordless Family Space Sharing**: Share specific family journals or collaborative spaces cleanly without exposing your master vault credentials or master passphrase.
- **Module-Level Overrides**: Keep the unified vault as your default while letting Notes write natively to Git repos or Journal browse directly from your self-hosted **Immich** photo server.

{% hint style="warning" %}
Keep your BYOS encryption passphrase safe. Because encryption is strictly zero-knowledge on the client, no server can recover a lost passphrase.
{% endhint %}

## 3. Offline-First & Reliable Sync Engine

Core recording flows remain instant even in airplane mode or when your home NAS is temporarily offline:

- **Monthly Shards & Serialized Write Queue**: Logs persist in monthly shards (`yoji.v3.logs.YYYY-MM`) through a coalescing serialized write queue with automatic retry.
- **Clock-Independent Dirty Set**: Local mutations register in a persistent pending queue rather than relying on device clocks, preventing silent record drops if a clock drifts.
- **Record-Level LWW & Tombstones**: Sync merges at the individual record or private key level with delete tombstones so concurrent additions across devices never overwrite each other.

## 4. Native Direct Networking & Pluggable Adapters

- **Zero CORS Friction on Native Clients**: Tauri v2 apps (macOS / Windows / Linux / Android / iOS) talk to your self-hosted Yoji server or LAN WebDAV/MinIO via the native host layer, bypassing browser CORS constraints completely.
- **Optional Same-Origin Relay for Web**: For public WebDAV servers lacking CORS headers, instance admins can toggle `/v1/sync/relay` in `/admin/` (forwarding only opaque ciphertext).
- **Extensible Adapter Registry**: The storage engine exposes `registerSyncTargetAdapter`, paving a clean path for future local SQLite and native folder sync targets on desktop and mobile.

## 5. Full Exports & Zero Lock-In

- **Full Snapshots**: Export or restore complete local backups anytime under **Settings → Data & Storage**.
- **Open Formats**: Export ledgers as CSV/JSON, clone Notes directly via standard Git, and inspect your media files directly in your own storage bucket.

{% content-ref url="../guides/self-host.md" %}
[Read Self-Hosting & Native Client Connection Guide](../guides/self-host.md)
{% endcontent-ref %}
