---
title: Git Knowledge Base & Docs Site
description: Git-native Markdown books with conflict-safe drafts, GitBook rich blocks, LANGS.md localization, and SSR public docs publishing.
icon: feather
---

# Git Knowledge Base & Docs Site

Yoji **Notes** is a web-first, Git-native knowledge base and publishing engine. Every book lives as plain Markdown inside your own Git repository — **no proprietary lock-in; `git clone` your entire knowledge base at any time**.

> The documentation site you are reading right now is authored, synced, and published directly with Yoji Notes.

## 1. Supported Git Platforms & Workspaces

- **Multi-Provider Support**: Connect **GitHub** (one-click GitHub App with repo creation and real-time webhooks), **GitLab**, self-hosted **Gitea / Forgejo**, **Gitee**, or any **generic HTTPS Git repository**.
- **Workspaces & Standalone Books**:
  - **Standalone Repo**: The repository root is a single book (e.g., `yoji-docs`) containing `README.md` and `SUMMARY.md`.
  - **Multi-Book Workspace**: Keep multiple books as subdirectories inside one repository, and move any book into its own repo whenever it grows.

## 2. Safe Drafts & Conflict Protection

- **Cloud Draft Layer**: Both browser edits and AI MCP writes land in drafts (`note_drafts`) first instead of polluting your Git history. Inspect rendered previews and diffs, then commit atomically to your target branch.
- **Three-Way Conflict Detection**: Commits check base `blobSha` against the remote branch so concurrent CLI or teammate commits are never silently overwritten.
- **Assets**: Paste or drag-and-drop images directly into `.gitbook/assets/`, committed alongside your Markdown.

## 3. GitBook-Compatible Rich Content

Beyond CommonMark/GFM, syntax highlighting, Mermaid diagrams, and LaTeX math, Yoji Notes natively renders clean GitBook blocks:

| Block Syntax | Best Used For |
|---|---|
| `{% hint style="info\|success\|warning\|danger" %}` | Prerequisites, caveats, and critical warnings |
| `{% tabs sync="..." %}` / `{% tab title="..." %}` | Parallel OS or tool tabs with cross-block sync |
| `{% stepper %}` / `{% updates %}` | Step-by-step walkthroughs & rich date timelines |
| `{% code title="..." lineNumbers="true" highlight="2,5-7" %}` | Named, line-numbered & line-highlighted snippets |
| `{% columns %}` / `<table data-view="cards\|metrics">` | Multi-column layouts, card grids & KPI dashboards |
| `{% spoiler %}` / `<figure><img data-spoiler="true">` | Click-to-reveal mosaic blur for images & text |
| `{% gallery %}` / `{% compare %}` / `{% toc %}` | Image galleries, before/after sliders & in-page TOC |
| `{% embed %}` / `{% file %}` / `{% content-ref %}` | Rich bookmarks, inline audio/video & page cards |
| `<mark>` / `<span data-badge>` / `<kbd>` / `<span data-spoiler>` | Highlights, badges, keyboard keys & inline spoilers |

{% content-ref url="notes-syntax.md" %}
[Interactive Showcase: Notes Syntax & Block Showcase](notes-syntax.md)
{% endcontent-ref %}

## 4. Multi-Language Documentation (`LANGS.md`)

Maintain localized editions inside one repository using standard `LANGS.md`:

- **Two Directory Layouts**:
  - **Lossless Root + Subdirectory (`root`)**: Keep the primary language at the root (`README.md`, `quickstart.md`) and place translations in subdirectories (`en/README.md`) — zero broken links when upgrading an existing book.
  - **Pure Subdirectory (`subdir`)**: Give every language its own folder (`zh/`, `en/`, `ja/`).
- **Page-First Translation Workflow**: Right-click any page in the sidebar to create or jump to a translated edition using the searchable language picker (with optional custom codes and display labels).
- **Automatic Language Switcher & SEO**: Public docs sites render a built-in language switcher that keeps readers on the mirrored page and outputs standard `hreflang` tags.

## 5. Public Docs Publishing & Analytics

Click **Share** on any book to publish a public site:

- Share an **entire book** or a **single page**, either tracking the **latest commit (`latest`)** or pinned to a fixed commit snapshot.
- Optionally add a password, expiration date, or allowed language subset, and view traffic and unique visitor trends right from your bookshelf.
- Public pages are server-side rendered (SSR) with built-in full-text search, sidebar TOC, automatic previous/next navigation cards, and OpenGraph tags.

{% content-ref url="../guides/ai-mcp.md" %}
[AI Assistant & Unified MCP](../guides/ai-mcp.md)
{% endcontent-ref %}
