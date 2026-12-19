---
title: App Store Extensions & Module Dev
description: Ship no-code declarative JSON remote modules, build isolated TypeScript modules, and package signed cross-platform Tauri v2 releases.
icon: terminal
---

# App Store Extensions & Module Dev

Yoji supports two extension paths: **no-code declarative JSON remote modules** for lightweight trackers, and **built-in TypeScript modules** for rich custom views. Review [Design Principles & Architecture](../philosophy.md) first for layer boundaries.

## 1. Declarative Remote Modules (No Client Release Needed)

For form- or check-in-based trackers (reading logs, hydration, meditation), publish declarative JSON in `/admin/` under **Apps → Module Configs** and clients load it live:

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

- **Capabilities**: Templates, dynamic forms (including `group` repeaters), daily/weekly/cycle goals, reading metrics, sanitized inline SVG icons, and admin config flags.
- **Built-In Patches (`patch: true`)**: Adjust templates or copy on built-in modules without shipping a new client build.
- **Gradual Rollout**: Verify on Web for whitelisted UIDs before rolling out broadly.

## 2. Built-In Module Conventions

Create a module under `src/modules/<id>/` when you need custom UI pages, Home widgets (`widgets.tsx`), pinnable bottom tabs (`tab.tsx`), or fine-grained backend permissions:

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
```

## 3. Version Sync & Cross-Platform Release Packaging

Use the repository's standardized scripts to sync versions across all platforms and archive installers into `releases/v<version>/` with `SHA256SUMS.txt` and `manifest.json`:

```bash
# 1. Sync version across package.json, tauri.conf.json, Cargo.toml, and Go backend
pnpm version:sync 1.7.8

# 2. Build and archive native installers into releases/v1.7.8/
pnpm build:tauri:macos
pnpm build:tauri:android
pnpm build:tauri:windows
pnpm build:tauri:linux
pnpm build:tauri:ios
```

{% hint style="info" %}
Deep engineering specs (`docs/README.md`, `docs/STORAGE.md`, `docs/AI_MCP.md`, `docs/RELEASE.md`, `docs/MODULES.md`, `docs/ARCHITECTURE.md`) are maintained in the source repository under `docs/`.
{% endhint %}
