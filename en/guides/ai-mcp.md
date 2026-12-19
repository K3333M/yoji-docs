---
title: AI Assistant & Unified MCP
description: Connect Claude, Cursor, or Antigravity to Yoji via the unified Remote MCP endpoint (POST /mcp) with OAuth 2.1 + PKCE or scoped PATs, 70+ tools across Notes, Journal, Ledger, and Life, plus built-in live guides.
icon: spark
---

# AI Assistant & Unified MCP

Yoji includes a **platform-wide Unified Remote MCP server** (Streamable HTTP / JSON-RPC 2.0 with **OAuth 2.1 + PKCE** and scoped PAT auth) at a single endpoint — `https://<your-yoji-domain>/mcp` — exposing 70+ tools across **Notes, Journal, Ledger, and Health/Life** with zero local MCP daemon setup.

{% hint style="success" %}
**Zero-Download Built-In Guides**: Connecting `/mcp` alone is self-sufficient. The server natively exposes `yoji_get_guide(topic)` and MCP Resource `yoji://guides/{topic}` so your AI pulls the latest writing, rich-syntax, finance, and review guidelines on demand — zero idle token bloat and never out of date.
{% endhint %}

## 1. Connect in Two Minutes

{% stepper %}
{% step %}
### Option A: One-Click OAuth 2.1 Sign-In (Recommended)

In MCP clients supporting OAuth 2.1 + Dynamic Client Registration (Claude, Cursor, Antigravity, etc.), simply enter `https://<your-yoji-domain>/mcp`. Your client discovers `/.well-known/oauth-protected-resource` automatically and opens Yoji's consent screen — **no manual token copying needed**.

### Option B: Create a Personal Access Token (PAT)

Open **Notes → MCP Access**:

1. Give the token a clear name (e.g., `Cursor Daily Assistant`, `AI Draft Editor`, or `Weekly Review Read-Only`).
2. Choose from three permission tiers:
   - **Read-only (`read`)**: Query, search, lint, and run analytics/reviews;
   - **Draft-only (`draft`)**: Edit drafts, upload assets, and resolve in-page AI comments — **strictly blocked from Git commits, deleting books, or changing public shares**;
   - **Read & Write (`write`)**: Full Git commits, publishing/cloning shares, writing journal entries, logging bills, and check-ins.
3. Select authorized app modules (**All Apps `*`** or any subset of `notes`, `journal`, `ledger`, `life`), plus an optional **Book Whitelist (`spaceIds`)** to sandbox the token to specific books.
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
### Start Collaborating (Live Guides Built In)

Start chatting right away — during MCP handshake, the server provides a compact map pointing to `yoji_get_guide(topic)`. Whenever your AI needs Yoji rich-content syntax, finance rules, or review methodology, it fetches the live guide directly from the server.

Local `SKILL.md` files are now **optional** (useful only if you want implicit auto-triggering when you don't mention Yoji, or offline viewing).
{% endstep %}
{% endstepper %}

## 2. Unified MCP Tool Reference

Every tool carries a module prefix, and tokens automatically filter out unauthorized modules, scopes, and books:

### Built-In Live Guides (1)

| Tool | Access | Purpose |
|---|---|---|
| `yoji_get_guide` | Read | Pull the latest server-hosted methodology & rich-syntax guide (`notes` / `ledger` / `health` / `study` / `review`) on demand — no local Skill installation required |

### Notes (`notes_*`, 45)

| Tool | Access | Purpose |
|---|---|---|
| `notes_list_books` / `notes_list_workspaces` | Read | List books on your shelf and writable Git workspaces |
| `notes_get_book_tree` / `notes_search_notes` | Read | Inspect `SUMMARY.md`, `langs`, per-book `AGENTS.md`, and search; supports `query`/`pathPrefix`/`compact` (assets hidden by default) and `search(titleOnly=true)` for focused lookup in large books |
| `notes_read_page` / `notes_batch_read_pages` / `notes_read_section` | Read | Read single pages, batch-read up to 20 pages, or extract sections; supports `mode="raw\|clean\|outline"` and `startLine`/`endLine` slicing for distraction-free reading |
| `notes_read_asset` | Read | Inspect `.gitbook/assets/*`: returns UTF-8 text for SVG/CSV/JSON/TXT and native MCP multimodal images for PNG/JPG/WebP/GIF |
| `notes_get_backlinks` / `notes_check_links` / `notes_lint_book` | Read | Query backlinks/related pages, detect broken links/orphans, and lint unclosed GitBook tags, missing headings, and stale translations |
| `notes_list_drafts` / `notes_list_untranslated_pages` / `notes_list_shares` / `notes_list_asset_locks` | Read | Audit pending drafts & origins, untranslated/stale pages, active shares, and password-locked attachments |
| `notes_get_history` / `notes_read_page_at` / `notes_get_share_stats` / `notes_get_analytics` | Read | Inspect Git history, historical page snapshots, per-share trends, and site/book-wide analytics with period-over-period comparisons |
| `notes_patch_page_draft` | Draft | **Preferred edit tool**: targeted snippet replacement, section replacement, and frontmatter patching with `expectedHash` conflict checks and `changeNote` for block-level Accept/Reject review |
| `notes_save_page_draft` / `notes_append_page_draft` / `notes_update_summary_draft` / `notes_move_page_draft` / `notes_delete_page_draft` / `notes_discard_draft` | Draft | Create/rewrite pages, append content, update `SUMMARY.md`, move/delete page drafts, or discard drafts |
| `notes_list_comments` / `notes_add_comment` / `notes_resolve_comment` | Read / Draft | **In-page AI review comments**: read author review instructions anchored to paragraphs and mark them resolved after patching drafts |
| `notes_upload_asset` / `notes_create_upload_url` | Draft | Upload small assets via Base64/`sourceUrl`, or **issue a 10-minute one-time direct upload ticket** (`curl` binary upload or browser drag-and-drop page) for large local PDFs/videos/images; both support `overwrite: true` and password locking |
| `notes_translate_page_draft` / `notes_configure_book_langs` | Draft / Write | Generate mirrored translations and configure `LANGS.md` |
| `notes_create_book` / `notes_sync_book` / `notes_rename_book` / `notes_move_book` / `notes_delete_book` | Write | Create books, sync remote Git, atomically rename title/folder (preserving shares), move across workspaces, or remove from shelf |
| `notes_lock_asset` / `notes_unlock_asset` | Write | Manage download password locks on sensitive attachments (hashed server-side, never written to Git) |
| `notes_commit_drafts` / `notes_publish_share` / `notes_update_share` / `notes_revoke_share` / `notes_clone_share` | Write | Atomically commit drafts to Git; publish/update/rotate/revoke shares (independent `downloadable` & `allowClone` toggles); one-click clone another user's cloneable share into your own library |

### Ledger (`ledger_*`, 9)

| Tool | Access | Purpose |
|---|---|---|
| `ledger_list_books` / `ledger_list_categories` | Read | List personal & shared books and built-in expense/income categories |
| `ledger_list_bills` | Read | Filter bills by date range, book, category, direction, or keyword |
| `ledger_summary` / `ledger_trend` | Read | Aggregate period expense/income/balance, top categories, **live monthly budget progress/overrun alerts & personal account balances**, plus multi-month trends |
| `ledger_add_bill` / `ledger_batch_add_bills` | Write | Log a single bill or batch-import up to 50 bills (personal or shared) |
| `ledger_update_bill` / `ledger_delete_bill` | Write | Edit an existing bill or delete an erroneous bill by ID with LWW tombstone sync |

### Health, Habits, Study & Reviews (`life_*`, 15)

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

### Journal (`journal_*`, 12)

| Tool | Access | Purpose |
|---|---|---|
| `journal_list_books` / `journal_list_entries` | Read | List journal books and filter entries by book or date range |
| `journal_search` / `journal_on_this_day` | Read | Full-text search across journal entries or resurface "On This Day" memories |
| `journal_stats` / `journal_summary` | Read | Aggregate writing frequency, mood distribution, and period summaries for reviews |
| `journal_add_entry` / `journal_update_entry` | Write | Create or edit paper journal entries (date, mood, weather, tags, content) |
| `journal_search_photos` / `journal_attach_photos` | Read / Write | Search your photo stream and attach photos to journal entries |
| `journal_add_photo` / `journal_create_photo_upload_url` | Write | Upload photos directly or issue a one-time direct upload URL for high-res images |

### Built-In MCP Prompts & Native Resources

- **5 Built-In Workflow Prompts**: `notes_organize_book`, `notes_process_comments`, `notes_lint_and_fix`, `notes_translate_book`, `notes_review_with_agents`.
- **6 Native Resource Families**: `yoji://guides/{topic}`, `yoji://notes/books`, `yoji://notes/{spaceId}/summary`, `yoji://notes/{spaceId}/agents`, `yoji://notes/{spaceId}/comments`, `yoji://notes/{spaceId}/page/{path}`, and `yoji://notes/{spaceId}/asset/{path}`.

{% hint style="info" %}
**Live Streaming & Block-Level Review**: Open books maintain a live SSE stream so AI draft edits appear instantly without refreshing, with clear origin badges and **per-block Accept / Reject** before committing to Git.

**Safety First**: Every tool includes standard `ToolAnnotations`. For day-to-day AI editing, issue a `draft`-scoped token limited to specific `spaceIds` so AI can never push directly to Git or alter unrelated books.
{% endhint %}

## 3. Optional Offline Skills

Because `/mcp` already ships live guides via `yoji_get_guide`, installing local Skills is **optional** (handy for implicit auto-triggering when you don't mention Yoji by name):

- **[Download All 5 Skills Bundle (`yoji-skills.zip`)](/docs/~skills/yoji-skills.zip)** (generated live with this instance's `/mcp` URL)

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
      <td>Book architecture, distillation, natural localization, restrained GitBook formatting, direct large-file upload, and focused chapter reading.</td>
      <td><a href="/docs/~skills/yoji-notes/SKILL.md">Download SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-ledger</code></td>
      <td>Expense categorization, budget & account tracking, anomaly & subscription auditing, and shared ledger reconciliation.</td>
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

### One-Line CLI Install (Optional)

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

## 4. Use Published Docs as an AI Knowledge Base

Every documentation site (`/docs/`) and shared book (`/s/<token>/`) natively exposes AI-ready knowledge base endpoints—accessible in one click from the **AI** menu in the reader top bar:

| Endpoint | Example URL | Best For |
|---|---|---|
| **`llms.txt` Index** | `/docs/llms.txt` · `/s/<token>/llms.txt` | Standard AI documentation index (supports `?lang=en`) for Cursor `@Docs`, Claude, and Perplexity |
| **`llms-full.txt` Full Text** | `/docs/llms-full.txt` · `/s/<token>/llms-full.txt` | Complete book concatenated in `SUMMARY.md` order as clean Markdown—feed one URL into NotebookLM, Claude/ChatGPT Projects, or Dify |
| **Raw Page Markdown** | Append `.md` to any page URL (or send `Accept: text/markdown`) | Clean raw Markdown without HTML chrome, saving context tokens |
| **Read-Only Knowledge Base MCP** | `POST /docs/mcp` · `POST /s/<token>/mcp` | 7 read-only tools: `get_tree` (`query`/`pathPrefix`), `search` (`titleOnly`), `read_page` (`mode=clean\|outline` & line range), `read_asset` (unlocked SVG/images), `get_outline`, `read_section`, and `get_backlinks`; password-protected shares also support one-click read-only Bearer tokens after unlocking |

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
