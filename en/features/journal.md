---
title: Paper Journal (Journal)
description: An A5 paper-textured journal with multiple books, 5 adaptive paper palettes, photo stream, On This Day memories, and flexible private media storage.
icon: book-open
---

# Paper Journal (Journal)

**Journal** offers the calm cadence of an A5 paper notebook for daily reflections, travelogues, family photo albums, and reading notes.

## 1. Core Capabilities

- **Multiple Journal Books**: Organize separate books by theme, each with its own cover, paper tint, and dot/grid/ruled pattern.
- **5 Curated Paper Palettes & Dark Paper**: Choose from cream, oat gray, moss, misty blue, or warm apricot paper. In Dark Mode, paper surfaces, ruling lines, and ink contrast automatically recalibrate into low-glare dark paper.
- **Rich Visual Entries**: Record date stamps, weather, mood tags, text, and multi-photo layouts per entry.
- **Photo Stream & Memories**: Browse all journal photos chronologically, revisit **On This Day** entries from prior years, run full-text searches, and view mood/frequency statistics.

## 2. Photo & Media Storage Options

Choose the media backend that fits your setup:

| Option | How It Works | Best For |
|---|---|---|
| **Unified BYOS Vault** | Reuses the WebDAV or S3 vault configured under **Settings → Data & Storage** | Keeping entries and photos together on your own NAS/drive with optional E2EE |
| **Immich Module Override** | Links your self-hosted Immich server inside Journal settings to search and attach photos directly | Immich users avoiding duplicate photo uploads |
| **Self-Hosted / Cloud Backend** | Stores and syncs via your connected Yoji server with direct high-res upload tickets | Zero-configuration multi-device sync |

See [BYOS Vault Sync](../guides/byos-vault.md) for storage setup steps.

## 3. AI Assistant Support

Granting the `journal` scope on `POST /mcp` unlocks `journal_*` tools for listing books, searching entries, checking "On This Day", summarizing stats, creating/editing entries, and attaching or uploading photos. See [MCP Tools & Resources Reference](../guides/mcp-reference.md).

{% content-ref url="ledger.md" %}
[Next: Smart Ledger (Ledger)](ledger.md)
{% endcontent-ref %}
