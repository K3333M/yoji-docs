---
title: Yoji Documentation
description: Little steps, lasting growth. Learn what Yoji is, its design philosophy, key advantages, capabilities, and how to use it.
icon: book
tags:
  - Yoji
  - Self-Hosting
  - Personal Growth
  - MCP
---

# Yoji (小有纪)

> Little steps, lasting growth. / 每天一点，小有所成。

## 1. What is Yoji?

**Yoji** is a lightweight, calm, self-hostable **personal growth and daily tracking platform** available natively on **Web (responsive desktop + mobile PWA)** and **WeChat Mini Program**.

Instead of scattering daily life across seven different apps, Yoji brings together **habits, workouts, body weight, study logs, smart accounting & shared budgets, anniversaries, off-work countdown, accountability groups, scoreboards, and a Git-backed knowledge base & public docs publisher** inside one unified **"Module + Widget + Host"** runtime — <mark>usable offline right away without an account, and ready for multi-device encrypted sync, collaboration, and AI workflows whenever you want</mark>.

{% hint style="info" %}
The documentation site you are reading right now is authored with Yoji's **Notes** module, synced bidirectionally with a Git repository, and rendered directly by Yoji's built-in SSR publishing engine.
{% endhint %}

---

## 2. Design Philosophy

Personal life records are meant to stay with you for years. Yoji is built around four deliberate principles:

<table data-view="cards">
  <thead>
    <tr>
      <th>Principle</th>
      <th>How Yoji Delivers It</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Soft Growth & Calm Aesthetics</strong></td>
      <td>Low-saturation cream paper surfaces and botanical greens with light, dark, and system themes — no streak-shaming penalties, noisy red badges, or gamified pressure.</td>
    </tr>
    <tr>
      <td><strong>Offline-First & Data Sovereignty</strong></td>
      <td>Core logs write locally to sharded storage with instant response. Keep data local-only, sync end-to-end encrypted to your own WebDAV / S3 (BYOS), sync to your private PostgreSQL, or store notes natively in your Git repositories.</td>
    </tr>
    <tr>
      <td><strong>Opt-In Modularity</strong></td>
      <td>Enable only the apps you care about; disabled modules stay invisible. New modules never flood your home screen automatically, and unpinning a widget or item never deletes historical records.</td>
    </tr>
    <tr>
      <td><strong>Clean Engineering & Simple Self-Hosting</strong></td>
      <td>The frontend enforces 8 strict semantic layers with CI boundary and bundle checks; the backend ships as a single All-in-One container + PostgreSQL with only 3 required env vars and live web configuration in <code>/admin</code>.</td>
    </tr>
  </tbody>
</table>

---

## 3. Key Advantages

| Dimension | Typical Cloud Trackers / Note Apps | Yoji |
|---|---|---|
| **Data Ownership** | Locked into vendor accounts, proprietary formats, or paid exports | Switch freely between Local-Only, BYOS (client-side AES-256-GCM E2EE), Private PostgreSQL, and Native Git repos |
| **Onboarding Friction** | Mandatory signup; unusable offline | **Zero-account start** with instant local persistence; opt into cloud sync when needed |
| **Cross-App Synergy** | Habits, finance, health, and notes live in isolated silos | Shared host runtime (e.g., workout weigh-ins feed weight trends automatically) + a single `/mcp` endpoint for unified reviews |
| **Open AI Integration** | Closed chatbot locked to one vendor or per-query fees | Open **Unified Remote MCP** (per-module scopes) + **5 methodology Skills**; receipt/text AI works with any OpenAI-compatible API or offline local OCR + GGUF |
| **Self-Hosting Footprint** | Multi-service sprawl, restarts on every config edit, heavy RAM | Single All-in-One container (API + `/admin` + Landing + Web App + `/s` Docs), `< 150 MB` base RAM, hot-reload `/admin` UI |

---

## 4. What Can Yoji Do?

### Daily Tracking & Growth Feedback
- **Habits, Workouts (including Free Workout), Weight, Study & Anniversaries**: Flexible schedules and cycle goals (e.g., "20 sessions in 30 days" instead of fragile streaks), activity-specific workout fields with automatic weight aggregation, built-in study focus timer, and countdown/elapsed anniversaries.
- **Growth View & 20 Milestone Badges**: Celebrate steady progress across four calm tracks — total check-ins, best streak, active days, and modules explored.
- **Lightweight Companions**: Statutory-holiday-aware **Off-Work Countdown**, privacy-preserving **Accountability Groups**, and real-time multiplayer **Tally Scoreboard** (Cloud Rooms & LAN mode).

### Smart Ledger & Shared Budgets
- **Four Fast Entry Flows**: Custom calculator keypad (2-second entry), one-line natural language parsing, payment screenshot **OCR + LLM** batch extraction (cloud or offline), plus WeChat Official Account / AI chat entry.
- **Accurate Bookkeeping**: Integer-cent storage, multi-book isolation, account-to-account transfers without inflating income/expense, category budgets, recurring bills, and **Shared Ledgers** for couples, families, or trips.

### Git Knowledge Base & Multi-Language Docs Site
- **True Git-Native Writing**: Two-way sync with GitHub (one-click GitHub App setup), GitLab, Gitea / Forgejo, Gitee, and any HTTPS Git repo — standard Markdown you can `git clone` anytime.
- **Safe Drafts & Publishing**: Web and AI edits land in a conflict-safe draft layer (`blobSha` three-way checks) before atomic commits; built-in GitBook rich blocks, `LANGS.md` multi-language sites, full-text search, and fast SSR public links.

### Unified Remote MCP & AI Workflows
- Point Claude, Cursor, Antigravity, or Windsurf at a single endpoint (`https://<your-domain>/mcp`) with a scoped `yjn_` token to collaborate with AI on expenses, health/study logs, writing/translating books, and weekly/monthly cross-app reviews.

---

## 5. How to Use Yoji

{% tabs %}
{% tab title="Everyday Users (Zero Friction)" %}
1. **Open the Web App** and start recording locally with zero signup.
2. Visit **Apps** to enable only what you need (Habit, Ledger, Workout, Weight, Study, Notes, etc.), then click **Edit Home** to arrange your widgets and "Today's Items".
3. Sign in anytime (Password, OAuth / multiple custom OIDC providers, WeChat QR) for multi-device sync, or bind your own **WebDAV / S3 (BYOS)** bucket under **Settings → Data & Storage**.
{% endtab %}
{% tab title="AI Power Users (Remote MCP)" %}
1. Open **Notes → MCP Access** on Web and create a scoped personal access token (`yjn_...`).
2. Add `https://<your-domain>/mcp` to any Streamable HTTP MCP client (Claude, Cursor, Antigravity, Windsurf, etc.).
3. Download the **5 companion official `SKILL.md` guides** (`yoji-notes`, `yoji-ledger`, `yoji-health`, `yoji-study`, `yoji-review`) directly from the MCP panel.
{% endtab %}
{% tab title="Self-Hosters (3-Minute Deploy)" %}
1. Bring any 1C1G VPS or home NAS with Docker Compose v2.
2. Clone the repo, fill in just **3 required values** in `.env` (`POSTGRES_PASSWORD`, `JWT_SECRET`, `PUBLIC_URL`), and run `docker compose up -d`.
3. Open `/admin/` to create the initial super-admin and hot-configure **Third-Party Integrations**, **Site & Self-Hosting**, and **Apps** directly in the browser.
{% endtab %}
{% tab title="Developers (Build Modules)" %}
- **No-Code Remote Modules**: Publish declarative JSON under `/admin/` → **Apps → Module Configs** to ship new tracking apps live without rebuilding clients.
- **Built-In Modules**: Add a module under `src/modules/<id>/`, run `pnpm gen` to refresh registries/routes, and run `pnpm ci:check` to verify boundaries, types, tests, and bundle size.
{% endtab %}
{% endtabs %}

---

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

## Recommended Reading Path

- **New to Yoji**: Start with [Quick Start](quickstart.md) to try local mode, customize your home widgets, and set up optional sync.
- **Explore Core Apps**: Read [Daily Tracking & Growth](features/daily-apps.md), [Smart Ledger & Shared Budgets](features/ledger.md), and [Git Knowledge Base & Docs Site](features/notes.md).
- **Privacy & Ownership**: See [Offline-First & Data Sovereignty](features/sync-privacy.md) for local queues, BYOS encryption, and custom backend endpoints.
- **Connect Your AI Assistant**: Jump straight to [AI Assistant & Unified MCP](guides/ai-mcp.md).
- **Run Your Own Instance or Build Modules**: Check [Self-Hosting & Operations](guides/self-host.md) and [Architecture & Module Development](guides/module-dev.md).

{% content-ref url="quickstart.md" %}
[Quick Start](quickstart.md)
{% endcontent-ref %}
