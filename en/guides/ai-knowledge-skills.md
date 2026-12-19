---
title: AI Knowledge Base & Official Skills
description: Expose published Yoji docs via llms.txt, llms-full.txt, raw Markdown, and read-only MCP, or install the 5 optional official AI Skills.
icon: book
---

# AI Knowledge Base & Official Skills

Beyond personal data access on `/mcp`, Yoji natively prepares every published documentation site for AI ingestion and offers optional offline Skills.

## 1. Use Published Docs as an AI Knowledge Base

Every system docs site (`/docs/`) and shared book (`/s/<token>/`) automatically exposes these endpoints (copyable from the **AI** menu in the reader top bar):

| Endpoint | URL Pattern | Best For |
|---|---|---|
| **`llms.txt` Index** | `/docs/llms.txt` · `/s/<token>/llms.txt` | Standard AI documentation index (`?lang=en` supported) for Cursor `@Docs`, Claude, and Perplexity |
| **`llms-full.txt` Full Text** | `/docs/llms-full.txt` · `/s/<token>/llms-full.txt` | Complete book concatenated in `SUMMARY.md` order as clean Markdown — ideal for NotebookLM or Claude/ChatGPT Projects |
| **Raw Page Markdown** | Append `.md` to any page URL (or `Accept: text/markdown`) | Clean Markdown without HTML chrome to save context tokens |
| **Read-Only Docs MCP** | `POST /docs/mcp` · `POST /s/<token>/mcp` | 7 read-only tools (`get_tree`, `search`, `read_page`, `read_asset`, `get_outline`, `read_section`, `get_backlinks`); password-protected shares also support read-only Bearer tokens after unlocking |

{% code title="Connect Any Published Site as a Read-Only MCP" %}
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

## 2. Optional Offline Skills

Because `/mcp` already ships live server guides via `yoji_get_guide`, installing local `SKILL.md` files is **optional** (handy for implicit auto-triggering even when you don't mention Yoji by name):

- **[Download All 5 Skills Bundle (`yoji-skills.zip`)](/docs/~skills/yoji-skills.zip)** (generated live with this site's `/mcp` endpoint)

<table data-view="cards">
  <thead>
    <tr>
      <th>Skill</th>
      <th>Best Use</th>
      <th>Download</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>yoji-notes</code></td>
      <td>Book architecture, distillation, natural localization, restrained GitBook formatting, and direct large-file uploads.</td>
      <td><a href="/docs/~skills/yoji-notes/SKILL.md">Download SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-ledger</code></td>
      <td>Expense categorization, budget & account monitoring, anomaly auditing, and shared ledger reconciliation.</td>
      <td><a href="/docs/~skills/yoji-ledger/SKILL.md">Download SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-health</code></td>
      <td>Sustainable workout pacing, Free Workout logging, 7-day rolling weight interpretation, and habit coaching.</td>
      <td><a href="/docs/~skills/yoji-health/SKILL.md">Download SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-study</code></td>
      <td>Deliberate practice & Feynman technique logging with recall questions and milestone plans.</td>
      <td><a href="/docs/~skills/yoji-study/SKILL.md">Download SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-review</code></td>
      <td>Combines <code>life_overview</code>, <code>ledger_*</code>, and <code>notes_*</code> for data-backed weekly/monthly retrospectives.</td>
      <td><a href="/docs/~skills/yoji-review/SKILL.md">Download SKILL.md</a></td>
    </tr>
  </tbody>
</table>

### One-Line CLI Install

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

{% content-ref url="self-host.md" %}
[Next: Docker Quick Start](self-host.md)
{% endcontent-ref %}
