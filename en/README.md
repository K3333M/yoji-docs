---
title: What is Yoji
description: Little steps, lasting growth. Meet Yoji — a privacy-first, cross-platform personal workspace uniting Git Notes, A5 Paper Journal, modular App Store extensions, and seamless AI Remote MCP.
icon: book
tags:
  - Yoji
  - Privacy
  - Cross-Platform
  - Journal
  - Notes
  - MCP
---

# Yoji (小有纪)

> Little steps, lasting growth. / 每天一点，小有所成。

**Yoji** is a calm, self-hostable personal life and knowledge workspace built around **five core strengths**: **Data Privacy & Sovereignty**, **True Cross-Platform Native Clients**, **Two Flagship Apps (Git Notes & A5 Paper Journal)**, **App Store-Style Modularity**, and **Seamless AI Integration**.

Powered by a single codebase spanning **macOS, Windows, Linux, Android, and iOS native apps (Tauri v2)** alongside **Web / PWA** and **WeChat Mini Program**, Yoji works <mark>offline with zero account, lets the official native shell connect directly to your self-hosted All-in-One backend or encrypted BYOS Vault anytime, and connects natively to Claude, Cursor, and Antigravity via Unified Remote MCP</mark>.

{% hint style="info" %}
The documentation site you are reading right now is authored with Yoji's **Notes** module, synced bidirectionally with a Git repository, and rendered directly by Yoji's built-in SSR publishing engine.
{% endhint %}

## Five Core Strengths

<table data-view="cards">
  <thead>
    <tr>
      <th>Pillar</th>
      <th>Why Your Decade of Data Belongs Here</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Data Sovereignty (L0–L4)</strong></td>
      <td>Choose Local-Only, Unified <strong>BYOS Vault (WebDAV / S3 with client-side AES-256-GCM E2EE)</strong>, 3-minute Docker All-in-One self-hosting, plus native Git repos & direct Immich photo libraries — with passwordless family space sharing and zero lock-in.</td>
    </tr>
    <tr>
      <td><strong>Cross-Platform Native Shell</strong></td>
      <td>Lightweight <strong>Tauri v2</strong> apps for macOS, Windows, Linux, Android, and iOS alongside Web/PWA and WeChat Mini Program — switch anytime between Local-Only, Self-Hosted (no CORS setup needed), and Official Cloud.</td>
    </tr>
    <tr>
      <td><strong>Flagship Duo: Notes & Journal</strong></td>
      <td><strong>Git Knowledge Base Notes</strong> (GitBook blocks, conflict-safe drafts, <code>LANGS.md</code> multi-language SSR docs) paired with <strong>A5 Paper Journal</strong> (5 paper palettes with adaptive dark paper, photo stream, On This Day, annual reviews).</td>
    </tr>
    <tr>
      <td><strong>App Store-Style Extensions</strong></td>
      <td>Toggle habits, workouts, weight, study, smart ledger & shared budgets, anniversaries, groups, and scoreboards on demand — plus <strong>no-code declarative JSON hot-deploy</strong> and isolated TypeScript SDK modules.</td>
    </tr>
    <tr>
      <td><strong>Seamless AI Integration</strong></td>
      <td>One Unified Remote MCP endpoint (<code>POST /mcp</code>, OAuth 2.1 + PKCE & scoped PATs) exposing 70+ tools across Notes, Journal, Ledger, and Life; native <code>llms.txt</code> & read-only MCP per published book; open OCR + LLM or local offline AI receipt parsing.</td>
    </tr>
  </tbody>
</table>

## How to Get Started

{% tabs %}
{% tab title="Native Apps & Web (Zero Friction)" %}
1. Install the native client for macOS, Windows, Linux, Android, or iOS (or open the Web App) and pick **Local-Only / Self-Hosted / Official Cloud** on first launch.
2. Open **Apps** to enable Notes, Journal, Ledger, Habits, or Workouts, then click **Edit Home** to curate your widgets.
3. Connect your own **WebDAV / S3 (Unified BYOS Vault)** for zero-knowledge E2EE sync or switch server mode anytime in **Settings**.
{% endtab %}
{% tab title="AI Workflows (Unified MCP)" %}
1. Connect `https://<your-domain>/mcp` via one-click **OAuth 2.1 + PKCE** in supported AI clients, or issue a scoped Personal Access Token (`yjn_...`) under **Notes → MCP Access**.
2. Collaborate with Claude, Cursor, or Antigravity to write/translate books, log paper journal entries & photos, track budgets, and run weekly/monthly reviews.
3. Live methodology guides are built into `yoji_get_guide`, or optionally download the **[All 5 Official Skills Pack (`yoji-skills.zip`)](/docs/~skills/yoji-skills.zip)**.
{% endtab %}
{% tab title="3-Minute Self-Hosting" %}
1. Bring any 1C1G VPS or home NAS with Docker Compose v2 (`< 150 MB` base RAM).
2. Clone the repo, fill in just **3 required values** in `.env` (`POSTGRES_PASSWORD`, `JWT_SECRET`, `PUBLIC_URL`), and run `docker compose up -d`.
3. Open `/admin/` to initialize your super-admin, then point the official macOS / Android / iOS / Web client straight at your domain (no CORS config required on native clients).
{% endtab %}
{% tab title="App Store & Developers" %}
- **No-Code Remote Modules**: Publish declarative JSON in `/admin/` to ship new tracking apps live without rebuilding clients.
- **Built-In Modules**: Add modules under `src/modules/<id>/`, run `pnpm gen`, and verify architecture & bundle budgets with `pnpm ci:check`.
{% endtab %}
{% endtabs %}

## Platform Architecture

```mermaid
flowchart LR
    U["All-Platform Clients<br/>Tauri v2 (macOS/Win/Linux/Android/iOS)<br/>Web PWA · WeChat Mini Program"] --> H["Yoji Host Runtime<br/>App Store · Home Widgets · Local Shards · Sync Queue"]
    H --> F1["Flagship Apps<br/>Git Notes · A5 Paper Journal"]
    H --> F2["Daily & Modular Apps<br/>Smart Ledger · Habit · Workout · Weight · Study · Group · Remote JSON"]
    H -->|Native Direct / HTTPS Sync| API["Go All-in-One Backend<br/>API · /admin · /docs · /s Public Docs"]
    H -->|Unified BYOS Vault (E2EE)| BYOS["Your Own Storage & Media<br/>WebDAV / S3 / Immich"]
    AI["AI Clients<br/>Claude / Cursor / Antigravity"] -->|OAuth 2.1 / Bearer| MCP["Unified Remote MCP<br/>POST /mcp (70+ Tools)"]
    MCP --> API
    API --> DB["PostgreSQL 16"]
    API <--> GIT["Git Hosts<br/>GitHub / Gitea / GitLab / Gitee"]
```

## Documentation Map

- **Meet Yoji**: [Design Philosophy & Five Core Strengths](philosophy.md) · [Cross-Platform Native Clients](features/platforms.md)
- **Flagship & Daily Apps**: [Git Knowledge Base & Docs Site](features/notes.md) · [Paper Journal & Photo Diary](features/journal.md) · [Smart Ledger & Shared Budgets](features/ledger.md) · [Daily Tracking & Growth](features/daily-apps.md)
- **AI & Data Sovereignty**: [AI Assistant & Unified MCP](guides/ai-mcp.md) · [Data Privacy & Unified Storage (BYOS Vault)](features/sync-privacy.md)
- **Getting Started & Extending**: [3-Minute Quick Start](quickstart.md) · [Self-Hosting & Operations](guides/self-host.md) · [App Store Extensions & Module Development](guides/module-dev.md)
