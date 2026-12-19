---
title: Storage & Sync Architecture
description: Understand Yoji's offline-first sharded storage, clock-independent dirty queue, L0–L4 data sovereignty spectrum, and full export/migration freedom.
icon: shield
---

# Storage & Sync Architecture

Yoji combines an **offline-first local engine** with a **unified storage abstraction** so you remain in full control of where your data lives and how it migrates.

## 1. The L0–L4 Data Sovereignty Spectrum

Choose any tier below and migrate freely at any time:

| Tier | Mode | Storage Location | Account Required | Best For |
|---|---|---|---|---|
| **L0** | **Local-Only** | Current device local storage only | No | Zero-friction evaluation or single-device privacy |
| **L1** | **BYOS Vault (E2EE)** | Your WebDAV or S3 bucket with client-side AES-256-GCM encryption | No | Multi-device zero-knowledge sync via personal drive/NAS |
| **L2** | **Self-Hosted All-in-One** | Your server's PostgreSQL + local/object storage | Yes (Your server) | Self-hosters pairing with official native clients |
| **L3** | **Module-Level Native Backends** | Notes in your Git repos; Journal photos in self-hosted Immich | Per module | Keeping docs in Git and originals in Immich |
| **L4** | **Official Hosted Cloud** | Managed PostgreSQL with anytime export to L0/L1/L2 | Yes (Official) | Zero-ops instant start |

## 2. Offline-First Engine & Sync Guarantees

All core modules share one deterministic local persistence and sync core:

- **Monthly Shards**: Logs persist in monthly shards (`yoji.v3.logs.YYYY-MM`) through a debounced, serialized write queue with automatic retry.
- **Clock-Independent Dirty Set**: Every local edit registers in a persistent pending queue and clears only after remote confirmation, preventing dropped updates when device clocks drift.
- **Record-Level LWW & Tombstones**: Merges operate per record or private storage key with delete tombstones so concurrent offline edits across devices never overwrite each other.
- **Pluggable Sync Adapters**: The storage layer exposes `registerSyncTargetAdapter` so WebDAV, S3, Backend API, and future desktop/mobile local SQLite or local folder sync share one contract.

## 3. Backups, Exports & Exit Freedom

- **Full Snapshots**: Export or restore complete local backups anytime under **Settings → Data & Storage**.
- **Open Tabular Exports**: Export ledgers as standard CSV or JSON.
- **Native Open Repositories**: Notes live directly as standard Git + Markdown folders; BYOS Vault and Immich media stay directly accessible in your own storage.

{% content-ref url="../guides/byos-vault.md" %}
[Next: BYOS Vault Sync](../guides/byos-vault.md)
{% endcontent-ref %}
