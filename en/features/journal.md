---
title: Paper Journal & Photo Diary
description: An A5 paper-textured visual journal with 5 paper palettes, adaptive dark mode, photo stream, On This Day memories, unified BYOS Vault / Immich storage, and full AI MCP integration.
icon: book-open
tags:
  - Journal
  - Diary
  - Photos
  - BYOS
---

# Paper Journal & Photo Diary

**Journal** stands alongside **Git Notes** as Yoji's second flagship application. While Notes is built for structured knowledge bases and public docs, Journal is your private **A5 paper life album** — quietly binding daily words, moods, weather, locations, and photos together.

## 1. Tactile Paper Aesthetics & Adaptive Dark Mode

Journal deliberately preserves the calm cadence of a real notebook:

<table data-view="cards">
  <thead>
    <tr>
      <th>Experience</th>
      <th>What Makes It Special</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>5 Curated Paper Palettes</strong></td>
      <td>Customize each journal book with warm cream, oat gray, soft moss, misty blue, or apricot paper tints paired with subtle dot, grid, or ruled paper textures.</td>
    </tr>
    <tr>
      <td><strong>Adaptive Dark Paper</strong></td>
      <td>In Dark Mode, paper backgrounds, ruling lines, and ink contrast automatically recalibrate into low-glare dark paper surfaces for comfortable night reading and writing.</td>
    </tr>
    <tr>
      <td><strong>Multiple Books & Rich Layouts</strong></td>
      <td>Maintain separate books for daily reflections, travelogues, family albums, or reading diaries, complete with date stamps, mood/weather tags, and multi-photo layouts.</td>
    </tr>
    <tr>
      <td><strong>On This Day & Annual Reviews</strong></td>
      <td>Resurface memories from previous years automatically alongside writing-frequency stats, mood trends, and chronological photo streams.</td>
    </tr>
  </tbody>
</table>

## 2. Photo Stream & Unified Private Storage

Photos are the most personal and storage-heavy part of your archive. Yoji Journal unifies media storage cleanly under your control:

{% tabs %}
{% tab title="Unified BYOS Vault (Recommended)" %}
Configure your **WebDAV** (Nextcloud, Alist, Synology/home NAS) or **S3-compatible** storage (MinIO, Cloudflare R2, AWS S3) once under **Settings → Data & Storage**. Both structured journal entries and high-res photos archive into your own vault with optional client-side **AES-256-GCM end-to-end encryption**.
{% endtab %}
{% tab title="Direct Immich Photo Library" %}
Already self-hosting **Immich**? Enable the module-level override inside Journal to browse and attach photos directly from your Immich server without duplicating uploads.
{% endtab %}
{% tab title="Self-Hosted / Cloud Backend" %}
When connected to a self-hosted or hosted Yoji backend, Journal provides seamless multi-device sync, full-text and photo search, and direct upload tickets for large high-resolution images.
{% endtab %}
{% endtabs %}

{% hint style="info" %}
**Passwordless Family Space Sharing**: Share curated family journals or photo streams with loved ones through scoped space access without exposing your master vault credentials.
{% endhint %}

## 3. Seamless AI Collaboration (`journal_*` MCP)

Authorize the `journal` scope on your unified Remote MCP endpoint (`POST /mcp`) to collaborate with Claude, Cursor, or Antigravity:

- **Conversational Journaling**: Dictate or chat through your day and let AI create a clean entry via `journal_add_entry` or refine drafts with `journal_update_entry`.
- **Memories & Yearly Retrospectives**: Combine `journal_on_this_day`, `journal_search`, `journal_stats`, and `journal_summary` with ledger and health metrics for deeply grounded monthly/annual reviews.
- **Photo Workflows**: Search, attach, and upload photos directly using `journal_search_photos`, `journal_attach_photos`, and `journal_create_photo_upload_url`.

{% content-ref url="../guides/ai-mcp.md" %}
[Explore all MCP tools: AI Assistant & Unified MCP](../guides/ai-mcp.md)
{% endcontent-ref %}
