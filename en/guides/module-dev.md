---
title: App Store Extensions & Module Development
description: Understand Yoji's Module + Widget + Host runtime, hot-deployed declarative JSON remote modules, built-in module conventions, and Tauri v2 cross-platform release packaging.
icon: terminal
---

# App Store Extensions & Module Development

Under the hood, Yoji is a **modular tracking runtime**: the host provides items, logs, schedules, goals, forms, sharded storage, and sync; each domain app lives as an isolated module communicating strictly through the runtime SDK.

## 1. Four Architectural Boundaries

Enforced automatically in CI by `scripts/check-boundaries.mjs`:

1. **The host never knows concrete module IDs**: No `moduleId === 'ledger'` conditionals in host code; capabilities are declared in each module's `manifest`.
2. **Data flows strictly through `ModuleContext`**: Modules never import each other and access the host only via `@/engine/runtime/sdk`, `@/engine/runtime/sdk-ui`, and pure UI primitives in `@/ui/*`; cross-module sharing uses named public metrics (`ctx.metrics('weight')`).
3. **Home stays clean by default**: New modules never inject cards into a user's home screen automatically.
4. **Unpinning is never deletion**: Removing a widget or unpinning an item only changes layout metadata.

### Eight-Layer Frontend Structure

`src/` is organized into 8 clean top-level semantic layers enforced automatically by `scripts/check-boundaries.mjs`:

```text
apps/tauri/     # Tauri v2 native shell (macOS / Windows / Linux / Android / iOS)
releases/       # Standardized release archives (releases/v<ver>/ + SHA256SUMS.txt & manifest.json)
src/
├── ui/         # Pure visual design primitives & style tokens (zero store/business imports)
├── host/       # Responsive app shell, layout primitives & shared host containers
├── engine/     # Core runtime SDK, domain logic, unified Vault storage & sync engine
├── platform/   # Cross-platform adapters (Web H5 / Tauri v2 native bridge / WeChat MP)
├── modules/    # Isolated feature modules (Notes, Journal, Ledger, Habit, Workout, etc.)
├── pages/      # Main-bundle tab pages
├── subpages/   # Subpackage secondary pages
└── static/     # Static assets
```

## 2. Declarative Remote Modules (No Client Release Needed)

Need a new tracking app (reading log, hydration, meditation)? Publish pure declarative JSON under `/admin/` → **Apps → Module Configs** and clients pick it up live on next launch:

{% code title="reading-module.json" lineNumbers="true" %}
```json
{
  "id": "reading",
  "apiVersion": 1,
  "version": "1.0.0",
  "name": "Reading",
  "icon": "reading:open",
  "description": "Read a few pages every day",
  "category": "learning",
  "mode": "form",
  "defaultEnabled": false,
  "templates": [
    {
      "id": "daily",
      "name": "Daily Reading",
      "icon": "reading:open",
      "schedule": { "kind": "daily" },
      "recordFields": [
        { "key": "pages", "label": "Pages", "type": "number", "unit": "p", "min": 0 },
        { "key": "book", "label": "Book Title", "type": "text" }
      ],
      "goal": { "agg": "sum", "field": "pages", "target": 10 }
    }
  ],
  "icons": {
    "open": "<path d=\"M2 4h6a4 4 0 0 1 4 4v13a3 3 0 0 0-3-3H2z\"/>"
  },
  "autoItems": ["daily"]
}
```
{% endcode %}

- **Supported**: Templates, dynamic forms (including `group` repeaters), daily/weekly/cycle goals, reading metrics, sanitized inline SVG icons, and admin config flags.
- **Built-In Patches (`patch: true`)**: Adjust templates, options, or copy on built-in modules without shipping a new client build.
- **Gradual Rollout**: Test on Web for your own UID whitelist first, then expand rollout percentage across platforms.

## 3. Built-In Modules & Local Dev Loop

When an app needs custom pages, home widgets (`widgets.tsx`), bottom tabs (`tab.tsx`), or fine-grained cloud APIs (`permissions`), add it under `src/modules/<id>/`:

```text
src/modules/<id>/
├── manifest.ts            # defineModule({...}) metadata & lightweight hooks (main bundle)
├── widgets.tsx            # Optional: defineModuleWidgets(...) home widgets (main bundle)
├── tab.tsx                # Optional: pinnable bottom-tab entry (main bundle)
├── copy.ts                # Centralized module copy
├── web-only / mp-only     # Optional marker file for build-time platform trimming
└── ui/
    ├── home/index.tsx     # Subpackage page (short route /#/<id>)
    └── parts/ & lib/      # Subpackage UI components & pure logic
```

### Local Development & Verification

```bash
# 1. Run embedded dev PostgreSQL and Go API
cd server && go run ./cmd/devdb
cd server && go run ./cmd/api

# 2. Run Web H5 and Admin Console
pnpm dev:h5
pnpm dev:admin

# 3. Regenerate registries & routes after adding modules or pages
pnpm gen

# 4. Run full CI verification (codegen, boundaries, types, lint, tests, bundle size)
pnpm ci:check

# 5. Sync version across platforms and archive native installers into releases/v<ver>/
pnpm version:sync 1.7.8
pnpm build:tauri:macos
pnpm build:tauri:android
```

{% hint style="info" %}
For the full documentation hub, unified storage spec, multi-platform release guide, and `ModuleContext` contract, see `docs/README.md`, `docs/STORAGE.md`, `docs/RELEASE.md`, `docs/MODULES.md`, and `docs/ARCHITECTURE.md` in the source repository.
{% endhint %}
