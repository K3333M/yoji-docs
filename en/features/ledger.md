---
title: Smart Ledger & Shared Budgets
description: Multi-book accounting, transfers, budgets, natural-language & receipt AI recognition, shared ledgers, and WeChat MP capture.
icon: layers
---

# Smart Ledger & Shared Budgets

Yoji **Ledger** handles personal everyday spending and shared household/travel budgets with fast capture and clean attribution. All monetary values are stored internally in integer cents to prevent floating-point drift.

## 1. Four Ways to Record Expenses

{% tabs %}
{% tab title="Fast Keypad" %}
A dedicated numeric keypad with inline addition/subtraction, frequent category memory, and note suggestions lets you log a typical expense in two seconds.
{% endtab %}
{% tab title="Natural Language" %}
Type a phrase like `"Lunch ramen 28"` or `"Taxi to station 46.5 reimburse"`:

- A fast local rule parser extracts amount, direction, date, and category immediately;
- Multi-item or complex notes can invoke the instance's configured AI model to produce structured drafts for one-tap confirmation.
{% endtab %}
{% tab title="Receipt Screenshot AI Recognition" %}
Upload payment screenshots or receipts to automatically extract merchants, amounts, timestamps, and suggested categories. Admins can switch between two recognition modes in `/admin`:

- **Direct Multimodal LLM (`llm_vision`)**: Send receipt images directly to vision-capable models (GPT-4o, Gemini, Qwen-VL, Ollama vision models) **with no separate OCR service required**.
- **OCR + LLM (`ocr_llm`)**: Extract text via OCR first, then pass lines to a text-only cloud or local model for structured extraction.

{% hint style="tip" %}
Self-hosters can plug in any OpenAI-compatible vision or text API in `/admin`, or run the built-in offline `ai` Docker Compose profile (PaddleOCR + local GGUF model) so receipt images never leave your private network.
{% endhint %}
{% endtab %}
{% tab title="WeChat Official Account & AI MCP" %}
- **WeChat Official Account**: After binding in an enabled instance, send a quick message in WeChat to log an expense directly.
- **AI Assistant (MCP)**: Call `ledger_add_bill`, `ledger_list_bills`, and `ledger_summary` from Claude, Cursor, or Antigravity via the unified Remote MCP server.
{% endtab %}
{% endtabs %}

## 2. Books, Accounts & Budgets

- **Multiple Books**: Separate personal life, travel, and side projects into isolated books.
- **Accounts & Internal Transfers**: Track cash, bank cards, wallets, and credit cards; internal transfers (such as credit card repayments) are recorded as transfers so they <mark>never inflate spending or income totals</mark>.
- **Category Budgets & Recurring Bills**: Set monthly category caps and automate rent, subscriptions, or salary entries (deleted occurrences keep stable tombstones across multi-device sync).
- **Reviews & Exports**: Monthly and yearly category breakdowns plus full CSV / JSON export.

## 3. Shared Ledgers

Built for couples, households, and group trips:

1. Create a **Shared Ledger** and share the invite link or QR code.
2. Members see real-time synced entries with clear attribution of who logged each bill.
3. Shared books maintain a unified category taxonomy across all participants.

{% content-ref url="notes.md" %}
[Git Knowledge Base & Docs Site](notes.md)
{% endcontent-ref %}
