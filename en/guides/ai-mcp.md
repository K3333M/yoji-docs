---
title: Connect AI Assistants
description: Connect Claude, Cursor, or Antigravity to Yoji via Unified Remote MCP (POST /mcp) using OAuth 2.1 + PKCE or scoped Personal Access Tokens.
icon: spark
---

# Connect AI Assistants

Yoji includes a platform-wide **Unified Remote MCP server** (Streamable HTTP / JSON-RPC 2.0) at `https://<your-yoji-domain>/mcp`, giving AI clients scoped read/write access to **Notes, Journal, Ledger, and Life** with zero local MCP daemon setup.

{% hint style="success" %}
**Built-In Live Guides**: Connecting `/mcp` is self-sufficient. The server exposes `yoji_get_guide(topic)` so your AI pulls the latest writing, rich-syntax, finance, and review methodology on demand — zero idle token bloat and always up to date.
{% endhint %}

## 1. Choose an Authentication Method

{% tabs %}
{% tab title="Option 1: One-Click OAuth 2.1 (Recommended)" %}
For MCP clients supporting OAuth 2.1 & Dynamic Client Registration (Claude, Cursor, Antigravity, etc.):

1. Add `https://<your-yoji-domain>/mcp` directly in your client's MCP settings.
2. Your client automatically discovers `/.well-known/oauth-protected-resource` and opens Yoji's consent screen.
3. Choose the desired permission tier and app modules — **no manual token copying required**.
{% endtab %}
{% tab title="Option 2: Personal Access Token (PAT)" %}
For manual `mcp.json` setups or automation scripts:

1. Open **Notes → MCP Access** in Yoji.
2. Create a token with a clear name, permission tier, and module/book scope, then copy the `yjn_...` token (shown once).
3. Add it to your client configuration:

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
{% endtab %}
{% endtabs %}

## 2. Permission Sandboxing & Best Practices

Every OAuth grant and PAT enforces three independent guardrails:

| Dimension | Options | Recommended Practice |
|---|---|---|
| **Permission Tier** | `read` / `draft` / `write` | Use **`draft`** for day-to-day AI writing so AI can edit drafts and resolve comments while staying strictly blocked from Git commits, deletions, or share edits |
| **Module Scope** | All `*`, or any subset of `notes`, `journal`, `ledger`, `life` | Restrict review bots to `read`, or finance helpers strictly to `ledger` |
| **Book Whitelist (`spaceIds`)** | Specific book IDs only | Sandbox project-specific assistants to only the relevant book(s) |

## 3. Live Streaming & Block-Level Review

- **Real-Time SSE Updates**: Open books maintain a live SSE stream so AI draft edits appear immediately without refreshing.
- **Origin Badges & Per-Block Accept/Reject**: AI edits carry clear origin labels and `changeNote` summaries so you can review block by block before committing atomically to Git.
- **Zero-Bloat Direct Uploads**: For large PDFs, videos, or high-res journal photos, AI issues one-time direct upload tickets rather than stuffing Base64 into chat context.

## 4. Continue Reading

- Browse all 70+ tools, Prompts, and Resources → [MCP Tools & Resources Reference](mcp-reference.md)
- Use published docs as AI knowledge bases or install optional Skills → [AI Knowledge Base & Official Skills](ai-knowledge-skills.md)

{% content-ref url="mcp-reference.md" %}
[Next: MCP Tools & Resources Reference](mcp-reference.md)
{% endcontent-ref %}
