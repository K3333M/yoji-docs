---
title: MCP Tools & Resources Reference
description: Complete API reference for Yoji's Unified Remote MCP (POST /mcp): built-in live guides, Notes (45), Journal (12), Ledger (9), Life (15), Prompts, and Resources.
icon: terminal
---

# MCP Tools & Resources Reference

Complete list of tools, workflow Prompts, and native Resources exposed at `POST /mcp`. Unauthorized modules, tiers, and books are automatically filtered out per session.

## 1. Built-In Live Guide (1)

| Tool | Tier | Purpose |
|---|---|---|
| `yoji_get_guide` | `read` | Fetch the latest server-hosted methodology & syntax guide (`notes` / `ledger` / `health` / `study` / `review`) on demand |

## 2. Notes (`notes_*`, 45)

| Tool | Tier | Purpose |
|---|---|---|
| `notes_list_books` / `notes_list_workspaces` | `read` | List books on shelf and writable Git workspaces |
| `notes_get_book_tree` / `notes_search_notes` | `read` | Inspect `SUMMARY.md`, `langs`, `AGENTS.md`, and search (`query`/`pathPrefix`/`compact`/`titleOnly`) |
| `notes_read_page` / `notes_batch_read_pages` / `notes_read_section` | `read` | Read single pages, batch-read up to 20 pages, or slice by section/line (`mode="raw\|clean\|outline"`) |
| `notes_read_asset` | `read` | Read `.gitbook/assets/*`: UTF-8 text for text/SVG files and native MCP multimodal images for bitmaps |
| `notes_get_backlinks` / `notes_check_links` / `notes_lint_book` | `read` | Query backlinks, detect broken links/orphans, and lint tags, headings, and stale translations |
| `notes_list_drafts` / `notes_list_untranslated_pages` / `notes_list_shares` / `notes_list_asset_locks` | `read` | Audit pending drafts, missing/stale translations, shares, and password-locked attachments |
| `notes_get_history` / `notes_read_page_at` / `notes_get_share_stats` / `notes_get_analytics` | `read` | Inspect Git history, past snapshots, share trends, and reading analytics |
| `notes_patch_page_draft` | `draft` | **Preferred edit tool**: targeted snippet/section/frontmatter patching with `expectedHash` & `changeNote` |
| `notes_save_page_draft` / `notes_append_page_draft` / `notes_update_summary_draft` / `notes_move_page_draft` / `notes_delete_page_draft` / `notes_discard_draft` | `draft` | Create/rewrite pages, append text, update `SUMMARY.md`, move/delete or discard drafts |
| `notes_list_comments` / `notes_add_comment` / `notes_resolve_comment` | `read` / `draft` | Read paragraph-anchored author review comments and mark them resolved |
| `notes_upload_asset` / `notes_create_upload_url` | `draft` | Upload small assets directly or issue 10-minute one-time direct upload tickets for large local files |
| `notes_translate_page_draft` / `notes_configure_book_langs` | `draft` / `write` | Generate mirrored translations and configure `LANGS.md` |
| `notes_create_book` / `notes_sync_book` / `notes_rename_book` / `notes_move_book` / `notes_delete_book` | `write` | Create, sync, rename (preserving shares), move, or delete books |
| `notes_lock_asset` / `notes_unlock_asset` | `write` | Set or remove server-hashed download passwords on sensitive attachments |
| `notes_commit_drafts` / `notes_publish_share` / `notes_update_share` / `notes_revoke_share` / `notes_clone_share` | `write` | Commit drafts atomically to Git; manage shares (`downloadable` / `allowClone`); clone shared books |

## 3. Journal (`journal_*`, 12)

| Tool | Tier | Purpose |
|---|---|---|
| `journal_list_books` / `journal_list_entries` | `read` | List journal books and filter entries by book or date range |
| `journal_search` / `journal_on_this_day` | `read` | Full-text search across journal entries or resurface "On This Day" memories |
| `journal_stats` / `journal_summary` | `read` | Aggregate writing frequency, mood distribution, and period summaries |
| `journal_add_entry` / `journal_update_entry` | `write` | Create or update journal entries (date, mood, weather, tags, content) |
| `journal_search_photos` / `journal_attach_photos` | `read` / `write` | Search photo streams and attach photos to journal entries |
| `journal_add_photo` / `journal_create_photo_upload_url` | `write` | Upload photos or issue one-time direct upload URLs for high-res images |

## 4. Ledger (`ledger_*`, 9)

| Tool | Tier | Purpose |
|---|---|---|
| `ledger_list_books` / `ledger_list_categories` | `read` | List personal/shared books and expense/income categories |
| `ledger_list_bills` | `read` | Filter bills by date range, book, category, direction, or keyword |
| `ledger_summary` / `ledger_trend` | `read` | Aggregate totals, top categories, live budget overrun alerts, account balances, and multi-month trends |
| `ledger_add_bill` / `ledger_batch_add_bills` | `write` | Log a single bill or batch-import up to 50 bills (personal or shared) |
| `ledger_update_bill` / `ledger_delete_bill` | `write` | Edit an existing bill or delete with LWW tombstone sync |

## 5. Health, Habits, Study & Reviews (`life_*`, 15)

| Tool | Tier | Purpose |
|---|---|---|
| `life_list_items` / `life_create_item` | `read` / `write` | List tracking items or create new habit/study items |
| `life_log_workout` / `life_workout_stats` | `write` / `read` | Log workouts (including Free Workout) and compute volume stats |
| `life_log_weight` / `life_weight_trend` | `write` / `read` | Log body weight (`kg`) and analyze rolling trends |
| `life_habit_checkin` / `life_habit_summary` | `write` / `read` | Record habit check-ins and summarize consistency |
| `life_log_study` / `life_study_summary` | `write` / `read` | Log study duration/notes and aggregate progress |
| `life_list_anniversaries` / `life_add_anniversary` | `read` / `write` | Inspect or create solar/lunar anniversaries |
| `life_list_logs` / `life_delete_log` | `read` / `write` | List recent raw logs or delete erroneous entries |
| `life_overview` | `read` | **Cross-app aggregator**: return ledger, workouts, weight, habits, study, and anniversaries in one call |

## 6. Built-In Prompts & Native Resources

- **5 Workflow Prompts**: `notes_organize_book`, `notes_process_comments`, `notes_lint_and_fix`, `notes_translate_book`, `notes_review_with_agents`.
- **6 Resource Families**: `yoji://guides/{topic}`, `yoji://notes/books`, `yoji://notes/{spaceId}/summary`, `yoji://notes/{spaceId}/agents`, `yoji://notes/{spaceId}/comments`, `yoji://notes/{spaceId}/page/{path}`, `yoji://notes/{spaceId}/asset/{path}`.

{% content-ref url="ai-knowledge-skills.md" %}
[Next: AI Knowledge Base & Official Skills](ai-knowledge-skills.md)
{% endcontent-ref %}
