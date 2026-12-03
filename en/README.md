---
title: What is Yoji
description: Little steps, lasting growth. Meet Yoji — a lightweight, calm, self-hostable personal growth and daily tracking platform.
icon: book
tags:
  - Yoji
  - Self-Hosting
  - Personal Growth
  - MCP
---

# Yoji (小有纪)

> Little steps, lasting growth. / 每天一点，小有所成。

**Yoji** is a lightweight, calm, self-hostable **personal growth and daily tracking platform** available natively on **Web (responsive desktop + mobile PWA)** and **WeChat Mini Program**.

Instead of scattering daily life across disconnected apps, Yoji brings together **habits, workouts, body weight, study logs, smart accounting & shared budgets, anniversaries, off-work countdown, accountability groups, scoreboards, and a Git-backed knowledge base & public docs site** inside one unified **"Module + Widget + Host"** runtime — <mark>usable offline without an account, and ready for multi-device encrypted sync, collaboration, and AI workflows whenever you want</mark>.

{% hint style="info" %}
The documentation site you are reading right now is authored with Yoji's **Notes** module, synced bidirectionally with a Git repository, and rendered directly by Yoji's built-in SSR publishing engine.
{% endhint %}

## Core Capabilities at a Glance

<table data-view="cards">
  <thead>
    <tr>
      <th>Area</th>
      <th>What Yoji Does</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Daily Tracking & Growth</strong></td>
      <td>Habits, workouts (including Free Workout), weight, study timer, anniversaries, off-work countdown, groups, and scoreboards — paired with an interactive growth tree, 8-stage roadmap, and 20 milestone badges.</td>
    </tr>
    <tr>
      <td><strong>Smart Ledger & Shared Budgets</strong></td>
      <td>Fast keypad entry, natural-language parsing, receipt OCR + LLM batch extraction (cloud or offline), and WeChat OA entry — with multi-books, transfers, budgets, recurring bills, and shared ledgers.</td>
    </tr>
    <tr>
      <td><strong>Git Knowledge Base & Docs Site</strong></td>
      <td>Two-way sync with GitHub (one-click GitHub App), GitLab, Gitea / Forgejo, Gitee, and generic Git — featuring conflict-safe drafts, GitBook blocks, <code>LANGS.md</code> multi-language sites, and fast SSR public links.</td>
    </tr>
    <tr>
      <td><strong>AI Assistant & Unified MCP</strong></td>
      <td>One Remote MCP endpoint (<code>POST /mcp</code>) spanning notes, ledger, health, and life reviews with per-module token scopes and 5 companion methodology Skills.</td>
    </tr>
  </tbody>
</table>

## How to Get Started

{% tabs %}
{% tab title="Everyday Users (Zero Friction)" %}
1. Open the Web App and start recording locally with zero signup.
2. Visit **Apps** to enable only what you need, then click **Edit Home** to arrange your widgets and "Today's Items".
3. Sign in anytime (Password, OAuth / multiple custom OIDC, WeChat QR) for sync, or connect your own **WebDAV / S3 (BYOS)** bucket with client-side AES-256-GCM encryption.
{% endtab %}
{% tab title="AI Workflows (MCP)" %}
1. Open **Notes → MCP Access** on Web to create a scoped personal access token (`yjn_...`).
2. Add `https://<your-domain>/mcp` to Claude, Cursor, Antigravity, Windsurf, or any Streamable HTTP MCP client.
3. Download the **[All 5 Official Skills Pack (`yoji-skills.zip`)](/docs/~skills/yoji-skills.zip)** directly from this site (or grab individual files in [AI Assistant & Unified MCP](guides/ai-mcp.md)).
{% endtab %}
{% tab title="Self-Hosters (3 Minutes)" %}
1. Bring any 1C1G VPS or home NAS with Docker Compose v2.
2. Clone the repo, fill in just **3 required values** in `.env` (`POSTGRES_PASSWORD`, `JWT_SECRET`, `PUBLIC_URL`), and run `docker compose up -d`.
3. Open `/admin/` to initialize the super-admin and hot-configure **Third-Party Integrations** and **Site Settings** live.
{% endtab %}
{% tab title="Developers (Extend)" %}
- **No-Code Remote Modules**: Publish declarative JSON in `/admin/` to roll out new tracking apps live without client rebuilds.
- **Built-In Modules**: Add modules under `src/modules/<id>/`, run `pnpm gen` to update routes/registries, and `pnpm ci:check` to verify boundaries and bundle size.
{% endtab %}
{% endtabs %}

## Platform Architecture

```mermaid
flowchart LR
    U["Clients<br/>Web App (Desktop / PWA) · WeChat Mini Program"] --> H["Yoji Host Runtime<br/>Home Widgets · Local Shards · Sync Queue"]
    H --> M1["Daily Apps & Growth<br/>Habit · Workout · Weight · Study · Anniversary · Tally · Group"]
    H --> M2["Smart Ledger<br/>Multi-Book · AI Scan · Shared Budgets · WeChat MP"]
    H --> M3["Git Knowledge Base<br/>Safe Drafts · LANGS.md · Public Docs Site"]
    H -->|HTTPS Incremental Sync| API["Go All-in-One Backend<br/>API · /admin · /s Public Docs"]
    H -->|E2EE AES-256-GCM| BYOS["Your Own Storage<br/>WebDAV / S3"]
    AI["AI Clients<br/>Claude / Cursor / Antigravity"] -->|Streamable HTTP| MCP["Unified Remote MCP<br/>POST /mcp"]
    MCP --> API
    API --> DB["PostgreSQL 16"]
    API <--> GIT["Git Hosts<br/>GitHub / Gitea / GitLab / Gitee"]
```

## Documentation Map

- **Meet Yoji**: Continue to [Design Philosophy & Advantages](philosophy.md).
- **Capabilities**: Explore [Daily Tracking & Growth](features/daily-apps.md), [Smart Ledger & Shared Budgets](features/ledger.md), [Git Knowledge Base & Docs Site](features/notes.md), and [AI Assistant & Unified MCP](guides/ai-mcp.md).
- **Getting Started**: Read [3-Minute Quick Start](quickstart.md) and [Sync & Data Sovereignty](features/sync-privacy.md).
- **Self-Hosting & Extending**: See [Self-Hosting & Operations](guides/self-host.md) and [Architecture & Module Development](guides/module-dev.md).

{% content-ref url="philosophy.md" %}
[Design Philosophy & Advantages](philosophy.md)
{% endcontent-ref %}
