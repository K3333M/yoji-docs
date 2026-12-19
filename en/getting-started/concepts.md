---
title: Core Concepts
description: Understand Yoji's five foundational concepts: modular host runtime, home widgets, connection modes, storage tiers, and open AI interfaces.
icon: compass
---

# Core Concepts

Understanding five core models makes it effortless to compose your workspace and choose where your data lives.

## 1. Host Runtime & App Store

Yoji is a **modular host runtime** rather than a rigid monolith:

- **Opt-In Modules**: Notes, Journal, Ledger, Habit, Workout, Weight, Study, Anniversary, Group, and Tally live as isolated modules under **Apps** and can be toggled on or off anytime.
- **Silent When Disabled**: Disabled modules occupy zero space in your navigation or home screen; disabling an app hides its entry without deleting historical records.
- **Remote Extensions**: Instance admins can publish declarative JSON apps live from `/admin/`, making new trackers available immediately without rebuilding clients.

## 2. Home Screen & "Display ≠ Data"

Your home screen combines **Display Widgets** and **Today's Items** while staying calm by default:

- Newly enabled apps **never** inject cards onto your home screen automatically — arrange everything explicitly via **Edit Home**.
- Removing a widget or unpinning an item **only alters layout metadata and never deletes history**. Actual record deletion always happens explicitly inside the module.

## 3. Client Connection Modes

The same client (especially the native Tauri v2 apps on macOS, Windows, Linux, Android, and iOS) switches seamlessly across three modes under **Settings → Server & Connection**:

| Mode | Best For | Requires Server |
|---|---|---|
| **Local-Only** | Zero-account local usage, optionally paired with BYOS WebDAV/S3 | No |
| **Self-Hosted Backend** | Connecting directly to your own All-in-One Docker server (no CORS setup on native clients) | Yes (Your server) |
| **Official Cloud** | Zero-maintenance sync, collaboration, Git Notes, and Remote MCP | Yes (Official) |

## 4. Storage Abstraction & Native Overrides

Yoji combines a **unified storage layer** with **module-level native backends**:

- **Structured Logs & Media**: Persist locally in monthly shards first, then optionally sync via **Unified BYOS Vault (WebDAV / S3 with client-side AES-256-GCM E2EE)** or a self-hosted/hosted PostgreSQL backend.
- **Module-Level Native Backends**:
  - **Notes** reads and writes standard Markdown directly to your **Git repository** (GitHub, GitLab, Gitea/Forgejo, Gitee, or generic Git).
  - **Journal** supports attaching photos directly from a self-hosted **Immich** server in addition to Unified Vault storage.

See [Storage & Sync Architecture](../features/sync-privacy.md) for the full L0–L4 matrix.

## 5. Open AI Interfaces

Instead of locking AI behind a closed chat sidebar, Yoji exposes open standards:

- **Personal Workflows**: A single Remote MCP endpoint (`POST /mcp`) with OAuth 2.1 + PKCE and scoped PATs spanning Notes, Journal, Ledger, and Life.
- **Published Documentation**: Every public doc site automatically outputs `llms.txt`, `llms-full.txt`, raw `.md` pages, and a read-only MCP endpoint.

{% content-ref url="../quickstart.md" %}
[Next: 3-Minute Quick Start](../quickstart.md)
{% endcontent-ref %}
