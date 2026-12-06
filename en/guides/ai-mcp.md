---
title: AI Assistant & Unified MCP
description: Connect Claude, Cursor, or Antigravity to Yoji via the unified Remote MCP endpoint (POST /mcp) and 5 official methodology Skills.
icon: spark
---

# AI Assistant & Unified MCP

Yoji includes a **platform-wide Unified Remote MCP server** (Streamable HTTP / JSON-RPC 2.0) at a single endpoint — `https://<your-yoji-domain>/mcp` — exposing **Notes, Ledger, and Health/Life** tools with zero local MCP daemon setup.

## 1. Connect in Two Minutes

{% stepper %}
{% step %}
### Create a Personal Access Token (PAT)

In the Web App, open **Notes → MCP Access**:

1. Give the token a clear name (e.g., `Cursor Daily Assistant` or `Weekly Review Read-Only`).
2. Choose permission scope: **Read-only (`read`)** for querying, analytics, and reviews, or **Read & Write (`write`)** for logging bills, check-ins, and writing drafts.
3. Select authorized app modules: **All Apps (`*`)** or any subset of **Notes (`notes`)**, **Ledger (`ledger`)**, and **Health & Life (`life`)**.
4. Copy the generated `yjn_...` token (shown once).
{% endstep %}

{% step %}
### Add the Endpoint to Your AI Client

Configure any MCP client that supports Streamable HTTP (Claude Code, Cursor, Antigravity, Windsurf, Cherry Studio):

{% code title="mcp.json" lineNumbers="true" %}
```json
{
  "mcpServers": {
    "yoji": {
      "url": "https://<your-yoji-domain>/mcp",
      "headers": {
        "Authorization": "Bearer yjn_your_token_here"
      }
    }
  }
}
```
{% endcode %}
{% endstep %}

{% step %}
### Install the Companion Methodology Skills (Recommended)

MCP gives your AI tools; **Skills teach your AI good judgment** — how to structure a book, how to avoid misclassifying internal transfers, and how to interpret 7-day rolling weight averages.

Download all 5 official Skills right from this page with no login required (each file automatically embeds this instance's `/mcp` endpoint):

- **[Download All 5 Skills Bundle (`yoji-skills.zip`)](/docs/~skills/yoji-skills.zip)** — unzips directly into standard `yoji-*/SKILL.md` folders ready for your AI client's skills directory.
- Or download individual `SKILL.md` files from the table below.
{% endstep %}
{% endstepper %}

## 2. Unified MCP Tool Reference

Every tool carries a module prefix, and tokens only see and invoke tools belonging to their authorized modules:

### Notes (`notes_*`)

| Tool | Access | Purpose |
|---|---|---|
| `notes_list_books` / `notes_list_workspaces` | Read | List all books on your shelf and writable Git workspaces |
| `notes_get_book_tree` / `notes_read_page` / `notes_search_notes` | Read | Inspect `SUMMARY.md`, `langs`, per-book `AGENTS.md` writing guidelines (hidden from public readers), page Markdown, and full-text search |
| `notes_list_drafts` / `notes_list_untranslated_pages` / `notes_list_shares` | Read | Audit pending drafts, missing translations, and active share links |
| `notes_get_history` / `notes_read_page_at` / `notes_get_share_stats` / `notes_check_links` | Read | Inspect Git history, historical page snapshots, share view stats, and broken links / orphan pages |
| `notes_create_book` / `notes_sync_book` | Write | Create a new book or sync the latest remote Git commits |
| `notes_rename_book` / `notes_move_book` / `notes_delete_book` | Write | Rename book title and/or Git directory atomically (preserving shares), move across workspaces, or remove from shelf |
| `notes_save_page_draft` / `notes_append_page_draft` / `notes_upload_asset` / `notes_update_summary_draft` / `notes_move_page_draft` / `notes_delete_page_draft` / `notes_discard_draft` | Write | Stage page edits, incremental appends, image/file uploads, renames, deletions, and `SUMMARY.md` updates as drafts, or discard drafts |
| `notes_translate_page_draft` / `notes_configure_book_langs` | Write | Create/update mirrored translations and configure `LANGS.md` |
| `notes_commit_drafts` / `notes_publish_share` / `notes_update_share` / `notes_revoke_share` | Write | Atomically commit approved drafts to Git, or publish, update/rotate, and revoke public share URLs |

### Ledger (`ledger_*`)

| Tool | Access | Purpose |
|---|---|---|
| `ledger_list_books` / `ledger_list_categories` | Read | List personal & shared books and built-in expense/income categories |
| `ledger_list_bills` | Read | Filter bills by date range, book, category, direction, or keyword |
| `ledger_summary` / `ledger_trend` | Read | Aggregate period expense/income/balance, top categories, and multi-month trends |
| `ledger_add_bill` / `ledger_batch_add_bills` | Write | Log a single bill or batch-import up to 50 bills (personal or shared) |
| `ledger_update_bill` / `ledger_delete_bill` | Write | Edit an existing bill or delete an erroneous bill by ID with LWW tombstone sync |

### Health, Habits, Study & Reviews (`life_*`)

| Tool | Access | Purpose |
|---|---|---|
| `life_list_items` / `life_create_item` | Read / Write | List items across workout/weight/habit/study/anniversary, or create new habit/study items |
| `life_log_workout` / `life_workout_stats` | Write / Read | Log any workout (including Free Workout) and compute volume stats |
| `life_log_weight` / `life_weight_trend` | Write / Read | Log body weight (`kg`) and analyze trends, extremes, and averages |
| `life_habit_checkin` / `life_habit_summary` | Write / Read | Record habit check-ins and summarize completion consistency |
| `life_log_study` / `life_study_summary` | Write / Read | Log study duration/notes and aggregate learning progress |
| `life_list_anniversaries` / `life_add_anniversary` | Read / Write | Inspect or create anniversaries & countdowns (solar or lunar) |
| `life_list_logs` / `life_delete_log` | Read / Write | List recent raw check-in logs or delete erroneous workout/weight/habit/study logs |
| `life_overview` | Read | **Cross-app review aggregator**: fetch ledger, workouts, weight, habits, study, and upcoming anniversaries in one call |

## 3. Five Official Companion Skills (Direct Download)

{% hint style="success" %}
**All-in-One Bundle**: [Download `yoji-skills.zip` (README + all 5 Skills)](/docs/~skills/yoji-skills.zip)

Generated live by your Yoji server with this instance's unified `/mcp` URL pre-filled.
{% endhint %}

<table data-view="cards">
  <thead>
    <tr>
      <th>Skill</th>
      <th>Methodology & Best Use</th>
      <th>Download</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>yoji-notes</code></td>
      <td>Book information architecture, distillation from chats/docs, natural localization, restrained GitBook formatting, and draft-first commits.</td>
      <td><a href="/docs/~skills/yoji-notes/SKILL.md">Download SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-ledger</code></td>
      <td>Accurate expense categorization, anomaly & subscription auditing, monthly financial reviews, and shared ledger reconciliation.</td>
      <td><a href="/docs/~skills/yoji-ledger/SKILL.md">Download SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-health</code></td>
      <td>Sustainable workout pacing, Free Workout logging, 7-day rolling weight interpretation, and low-friction habit coaching.</td>
      <td><a href="/docs/~skills/yoji-health/SKILL.md">Download SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-study</code></td>
      <td>Deliberate practice & Feynman technique logging, turning study notes into recall questions and milestone plans.</td>
      <td><a href="/docs/~skills/yoji-study/SKILL.md">Download SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-review</code></td>
      <td>Combines <code>life_overview</code>, <code>ledger_*</code>, and <code>notes_*</code> to generate data-backed weekly/monthly retrospectives saved straight to Yoji Notes.</td>
      <td><a href="/docs/~skills/yoji-review/SKILL.md">Download SKILL.md</a></td>
    </tr>
  </tbody>
</table>

### One-Line CLI Install

Prefer the terminal? Pull and unpack the bundle directly into your AI client's skills folder:

{% tabs %}
{% tab title="Claude Code" %}
```bash
mkdir -p ~/.claude/skills
curl -fsSL https://<your-yoji-domain>/docs/~skills/yoji-skills.zip -o /tmp/yoji-skills.zip
unzip -o /tmp/yoji-skills.zip 'yoji-*' -d ~/.claude/skills
```
{% endtab %}
{% tab title="Antigravity" %}
```bash
mkdir -p ~/.gemini/config/skills
curl -fsSL https://<your-yoji-domain>/docs/~skills/yoji-skills.zip -o /tmp/yoji-skills.zip
unzip -o /tmp/yoji-skills.zip 'yoji-*' -d ~/.gemini/config/skills
```
{% endtab %}
{% tab title="Cursor / Codex (Project)" %}
```bash
mkdir -p .agents/skills
curl -fsSL https://<your-yoji-domain>/docs/~skills/yoji-skills.zip -o /tmp/yoji-skills.zip
unzip -o /tmp/yoji-skills.zip 'yoji-*' -d .agents/skills
```
{% endtab %}
{% endtabs %}

{% hint style="info" %}
**Live Streaming Writing**: When a book is open in the Web App, it automatically connects over SSE. Whenever your AI writes via `notes_save_page_draft` or `notes_append_page_draft`, updates push straight into the open page with a live typewriter animation—no manual refresh needed.

**Safety First**: Write tools follow least-privilege scoping. Notes writes default to reviewable drafts and never touch your Git history until you explicitly ask to commit. You can revoke any token instantly in the MCP Access panel.
{% endhint %}

## 4. Use Published Docs as an AI Knowledge Base

Every public documentation site (`/docs/`) and password-free shared book (`/s/<token>/`) automatically exposes AI-native knowledge base endpoints—accessible in one click from the **AI** menu in the reader top bar:

| Endpoint | Example URL | Best For |
|---|---|---|
| **`llms.txt` Index** | `/docs/llms.txt` · `/s/<token>/llms.txt` | Standard AI documentation index (supports `?lang=en`) for Cursor `@Docs`, Claude, and Perplexity |
| **`llms-full.txt` Full Text** | `/docs/llms-full.txt` · `/s/<token>/llms-full.txt` | Complete book concatenated in `SUMMARY.md` order as clean Markdown—feed one URL into NotebookLM, Claude/ChatGPT Projects, or Dify |
| **Raw Page Markdown** | Append `.md` to any page URL (or send `Accept: text/markdown`) | Clean raw Markdown without HTML chrome, saving context tokens |
| **Anonymous Read-Only MCP** | `POST /docs/mcp` · `POST /s/<token>/mcp` | Zero-auth read-only MCP (`get_tree`, `search`, `read_page`)—paste straight into `mcp.json` to let any AI agent search and read the book on demand |

{% code title="Connect a Public Book as a Read-Only MCP" %}
```json
{
  "mcpServers": {
    "yoji-docs": {
      "url": "https://<your-yoji-domain>/docs/mcp"
    }
  }
}
```
{% endcode %}

{% content-ref url="../quickstart.md" %}
[3-Minute Quick Start](../quickstart.md)
{% endcontent-ref %}
