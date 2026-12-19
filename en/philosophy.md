---
title: Design Philosophy & Five Core Strengths
description: Explore Yoji's Soft Growth aesthetics, L0–L4 data sovereignty spectrum, Tauri v2 cross-platform shell, flagship Notes & Journal apps, and open AI ecosystem.
icon: flag
---

# Design Philosophy & Five Core Strengths

Personal growth, finances, knowledge, and photo memories span decades. Yoji deliberately cuts noise and holds five clear principles so the platform stays calm, private, native across every screen, and open to AI workflows.

## 1. Five Core Principles

<table data-view="cards">
  <thead>
    <tr>
      <th>Principle</th>
      <th>Why It Matters</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Soft Growth Aesthetics</strong></td>
      <td>Low-saturation cream paper surfaces and botanical greens with light, dark, and system themes (including adaptive dark paper in Journal) — no streak-shaming penalties, anxious red badges, or noisy popups.</td>
    </tr>
    <tr>
      <td><strong>Data Sovereignty (L0–L4)</strong></td>
      <td>Core logs persist locally in sharded storage with instant offline speed. Stay local-only (L0), attach your unified <strong>BYOS Vault (WebDAV / S3 with client-side AES-256-GCM E2EE)</strong>, self-host in 3 minutes, or store natively in Git & Immich.</td>
    </tr>
    <tr>
      <td><strong>All-Platform Native Shell</strong></td>
      <td>Tauri v2 covers macOS, Windows, Linux, Android, and iOS alongside Web/PWA and WeChat Mini Program. Switch the official shell anytime between Local-Only, Self-Hosted (zero CORS friction), and Official Cloud.</td>
    </tr>
    <tr>
      <td><strong>App Store Modularity</strong></td>
      <td>Enable only the apps you want — from flagship Git Notes & A5 Paper Journal to daily trackers — or publish new declarative JSON apps live without rebuilding clients. Unpinning never deletes history.</td>
    </tr>
    <tr>
      <td><strong>Open AI & Clean Boundaries</strong></td>
      <td>One Unified Remote MCP (OAuth 2.1 + scoped PATs) exposes 70+ tools across four app domains, plus native <code>llms.txt</code> per book; 8 frontend layers and CI boundary checks keep the architecture clean long-term.</td>
    </tr>
  </tbody>
</table>

## 2. Key Advantages

| Dimension | Typical Cloud Trackers / Note Apps | Yoji |
|---|---|---|
| **Data Ownership** | Locked into vendor accounts, proprietary formats, or paid exports | Mix & match Local-Only, Unified BYOS Vault (client-side AES-256-GCM E2EE for both logs and journal media), Private PostgreSQL, and Native Git / Immich |
| **Cross-Platform + Self-Hosting** | Self-hosted tools often lack mobile/desktop apps or require custom builds | **Official Tauri v2 native clients across 5 OSes connect straight to your self-hosted backend** with zero CORS setup |
| **Flagship Depth** | Either shallow note cards or single-purpose habit trackers | **Git Knowledge Base Notes + A5 Paper Journal** as dual flagships alongside smart ledger, habits, workouts, weight, study, and groups |
| **Extensibility** | Hard-coded features waiting on app store releases | App Store toggles + **no-code declarative JSON hot-deploy** + isolated TypeScript SDK modules |
| **Open AI Integration** | Closed chatbot tied to one vendor or per-query billing | Open **Unified Remote MCP (70+ tools, OAuth 2.1 / PAT)** + live server guides + `llms.txt`; receipt AI works with any OpenAI-compatible API or offline OCR + GGUF |
| **Self-Hosting Footprint** | Multi-service sprawl, restarts on every config edit, heavy RAM | Single All-in-One container (API + `/admin` + Landing + Web App + `/docs` + `/s`), `< 150 MB` base RAM, live `/admin` config |

## 3. Who Is Yoji Built For?

- **Everyday users seeking one calm workspace**: Replace half a dozen disconnected note, diary, expense, habit, and countdown apps with one cohesive native suite.
- **Privacy-conscious & NAS/self-hosting enthusiasts**: Launch your All-in-One server in 3 minutes or connect NAS WebDAV / S3 / Immich / Git, and reuse the official native apps immediately.
- **AI-assisted writers & builders**: Write/translate books, log paper journal memories, track budgets, and generate cross-app weekly/monthly reviews directly from Claude, Cursor, or Antigravity.
- **Developers & teams**: Ship new declarative tracking apps via JSON live or extend the strictly layered TypeScript + Go + Tauri v2 codebase.

{% content-ref url="features/platforms.md" %}
[Cross-Platform Native Clients](features/platforms.md)
{% endcontent-ref %}
