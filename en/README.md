---
title: Yoji Documentation
description: Little steps, lasting growth. A lightweight, calm, self-hostable personal growth and daily tracking platform.
icon: sprout
tags:
  - Yoji
  - Self-Hosting
  - Personal Growth
  - MCP
---

# Yoji (小有纪)

> Little steps, lasting growth. / 每天一点，小有所成。

**Yoji** is a lightweight, calm, self-hostable personal growth and daily tracking platform available on **Web (including responsive desktop layout)** and **WeChat Mini Program**. Built around a unified **"Module + Widget + Host"** runtime, Yoji brings together habits, workouts, body weight, study logs, smart accounting, anniversaries, scoreboards, accountability groups, and a Git-backed knowledge base — <mark>usable offline without an account, and ready for multi-device encrypted sync and AI collaboration whenever you want</mark>.

## Highlights

<table data-view="cards">
  <thead>
    <tr>
      <th>Capability</th>
      <th>What It Gives You</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Offline-First & Data Sovereignty</strong></td>
      <td>Start immediately with local-only storage; opt into self-hosted sync, BYOS (WebDAV / S3 with client-side AES-256-GCM encryption), or native Git repositories.</td>
    </tr>
    <tr>
      <td><strong>Unified Remote MCP</strong></td>
      <td>A single <code>/mcp</code> endpoint connects Notes, Ledger, Workout, Weight, Habits, Study, and cross-app reviews with per-module token scopes and 5 companion methodology Skills.</td>
    </tr>
    <tr>
      <td><strong>Git Knowledge Base & Docs Publishing</strong></td>
      <td>Two-way sync with GitHub, GitLab, Gitea, Gitee, or any HTTPS Git repo — supporting GitBook rich blocks, conflict-safe drafts, <code>LANGS.md</code> multi-language sites, and SSR public shares (powering the site you are reading now).</td>
    </tr>
    <tr>
      <td><strong>Zero-Friction Self-Hosting</strong></td>
      <td>One All-in-One Docker container plus PostgreSQL, no WeChat Mini Program required, only 3 required environment variables, and hot-reload configuration in <code>/admin</code>.</td>
    </tr>
  </tbody>
</table>

## Platform Architecture

```mermaid
flowchart LR
    U["Clients<br/>Web App / WeChat Mini Program"] --> H["Yoji Host Runtime<br/>Home Widgets · Local Shards · Sync Queue"]
    H --> M1["Daily Apps<br/>Habit · Workout · Weight · Study · Anniversary · Tally · Group"]
    H --> M2["Smart Ledger<br/>Multi-Book · AI Scan · Shared Budgets · WeChat MP"]
    H --> M3["Git Knowledge Base<br/>Drafts · LANGS.md · Public Docs Site"]
    H -->|HTTPS Sync| API["Go Backend<br/>API · /admin · /s Public Docs"]
    H -->|E2EE AES-256-GCM| BYOS["Your Own Storage<br/>WebDAV / S3"]
    AI["AI Clients<br/>Claude / Cursor / Antigravity"] -->|Streamable HTTP| MCP["Unified Remote MCP<br/>POST /mcp"]
    MCP --> API
    API --> DB["PostgreSQL 16"]
    API <--> GIT["Git Hosts<br/>GitHub / Gitea / GitLab / Gitee"]
```

## Recommended Reading Path

- **New to Yoji**: Start with [Quick Start](quickstart.md) to try local mode, customize your home widgets, and set up optional sync.
- **Explore Core Apps**: Read [Daily Tracking & Growth](features/daily-apps.md), [Smart Ledger & Shared Budgets](features/ledger.md), and [Git Knowledge Base & Docs Site](features/notes.md).
- **Privacy & Ownership**: See [Offline-First & Data Sovereignty](features/sync-privacy.md) for local queues, BYOS encryption, and custom backend endpoints.
- **Connect Your AI Assistant**: Jump straight to [AI Assistant & Unified MCP](guides/ai-mcp.md).
- **Run Your Own Instance or Build Modules**: Check [Self-Hosting & Operations](guides/self-host.md) and [Architecture & Module Development](guides/module-dev.md).

{% content-ref url="quickstart.md" %}
[Quick Start](quickstart.md)
{% endcontent-ref %}
