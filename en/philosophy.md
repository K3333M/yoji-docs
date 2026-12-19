---
title: Design Principles & Architecture
description: Product principles, end-to-end system architecture diagram, 8-layer frontend layout, and CI-enforced architectural boundaries.
icon: layers
---

# Design Principles & Architecture

This chapter covers Yoji's internal design principles and engineering structure for developers and evaluators.

## 1. Product Principles

- **Calm Feedback (Soft Growth)**: Low-saturation paper surfaces and botanical greens with light/dark/system themes and adaptive dark journal paper — no streak-shaming penalties or noisy popups.
- **Offline-First & Sovereignty**: Core logs persist locally first; users choose freely among Local-Only, BYOS E2EE Vault, self-hosted backend, and native Git / Immich backends.
- **Opt-In Modularity**: Modules are enabled on demand, never auto-inject Home cards, and unpinning never deletes data.
- **Open Standards**: Standard Git + Markdown for Notes, `llms.txt` for published docs, and Streamable HTTP + OAuth 2.1 Remote MCP for AI.

## 2. System Architecture

```mermaid
flowchart LR
    U["All-Platform Clients<br/>Tauri v2 (macOS/Win/Linux/Android/iOS)<br/>Web PWA · WeChat Mini Program"] --> H["Yoji Host Runtime<br/>App Store · Home Widgets · Local Shards · Sync Queue"]
    H --> F1["Knowledge & Journal<br/>Git Notes · A5 Paper Journal"]
    H --> F2["Daily & Collaborative Apps<br/>Smart Ledger · Habit · Workout · Weight · Study · Group · Tally · Remote JSON"]
    H -->|Native Bridge / HTTPS Sync| API["Go All-in-One Backend<br/>REST API · /admin · /docs · /s SSR"]
    H -->|Unified BYOS Vault (AES-256-GCM)| BYOS["Your Own Storage & Media<br/>WebDAV / S3 / Immich"]
    AI["AI Clients<br/>Claude / Cursor / Antigravity"] -->|OAuth 2.1 / PAT| MCP["Unified Remote MCP<br/>POST /mcp (70+ Tools)"]
    MCP --> API
    API --> DB["PostgreSQL 16"]
    API <--> GIT["Git Hosts<br/>GitHub / Gitea / GitLab / Gitee"]
```

## 3. Repository Layers & Four Architectural Boundaries

The codebase enforces strict top-level boundaries automatically via `scripts/check-boundaries.mjs` in CI:

```text
apps/tauri/     # Tauri v2 native shell (macOS / Windows / Linux / Android / iOS)
releases/       # Versioned release archives (releases/v<ver>/ + SHA256SUMS.txt & manifest.json)
server/         # Go All-in-One backend (API / MCP / SSR docs / storage & auth)
src/
├── ui/         # Pure visual design primitives & style tokens (zero business/store imports)
├── host/       # Responsive app shell, layout primitives & shared host containers
├── engine/     # Core runtime SDK, domain logic, unified Vault storage & sync engine
├── platform/   # Cross-platform adapters (Web H5 / Tauri v2 native bridge / WeChat MP)
├── modules/    # Isolated feature modules (Notes, Journal, Ledger, Habit, Workout, etc.)
├── pages/      # Main-bundle tab pages
├── subpages/   # Subpackage secondary pages
└── static/     # Static assets
```

### Four Enforced Boundaries

1. **The host never knows concrete module IDs**: No `moduleId === 'ledger'` conditionals in host code; capabilities are declared via `manifest`.
2. **Data flows strictly through `ModuleContext`**: Modules never import each other and access the host only via `@/engine/runtime/sdk`, `@/engine/runtime/sdk-ui`, and `@/ui/*`; cross-module sharing uses named public metrics (`ctx.metrics('weight')`).
3. **Home stays clean by default**: New modules never inject cards into Home automatically.
4. **Unpinning is never deletion**: Removing widgets or disabling an app never touches business records.

{% content-ref url="guides/module-dev.md" %}
[Next: App Store Extensions & Module Dev](guides/module-dev.md)
{% endcontent-ref %}
