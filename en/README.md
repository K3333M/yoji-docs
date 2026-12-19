---
title: Welcome to Yoji
description: Official documentation for Yoji — a cross-platform, privacy-first personal life tracking and knowledge workspace with Git Notes, Paper Journal, Smart Ledger, and Unified Remote MCP.
icon: book
---

# Yoji Documentation

**Yoji** is a personal life tracking and knowledge workspace built for long-term ownership, available natively across **macOS, Windows, Linux, Android, and iOS**, alongside **Web (PWA)** and **WeChat Mini Program**.

Built on a modular host runtime, Yoji brings **Git Notes, A5 Paper Journal, Smart Ledger & Shared Budgets, Habit/Health Tracking, and lightweight Collaboration** together — supporting **Local-Only offline mode, end-to-end encrypted BYOS Vault sync, and 3-minute Docker self-hosting**, plus a unified Remote MCP server for AI assistants.

{% hint style="info" %}
This documentation site is authored and published directly using Yoji's **Notes** module and synced with Git. Open the **AI** menu in the top bar anytime for `llms.txt`, raw Markdown, or read-only MCP access.
{% endhint %}

## Start by Goal

<table data-view="cards">
  <thead>
    <tr>
      <th>Goal</th>
      <th>Recommended Starting Point</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>New to Yoji</strong></td>
      <td>Learn the mental model and set up your workspace → <a href="getting-started/concepts.md">Core Concepts</a> · <a href="quickstart.md">3-Minute Quick Start</a></td>
    </tr>
    <tr>
      <td><strong>Install Clients</strong></td>
      <td>Get desktop/mobile native shells and switch connection modes → <a href="features/platforms.md">Clients & Connection Modes</a></td>
    </tr>
    <tr>
      <td><strong>Own Your Data</strong></td>
      <td>Understand offline shards and WebDAV / S3 E2EE sync → <a href="features/sync-privacy.md">Storage & Sync</a> · <a href="guides/byos-vault.md">BYOS Vault</a></td>
    </tr>
    <tr>
      <td><strong>Connect AI Assistants</strong></td>
      <td>Link Claude, Cursor, or Antigravity via OAuth 2.1 or PATs → <a href="guides/ai-mcp.md">Connect AI Assistants</a> · <a href="guides/mcp-reference.md">MCP Reference</a></td>
    </tr>
    <tr>
      <td><strong>Self-Host</strong></td>
      <td>Run the All-in-One Docker stack on a VPS or home NAS → <a href="guides/self-host.md">Docker Quick Start</a> · <a href="guides/admin-integrations.md">Admin & Integrations</a></td>
    </tr>
    <tr>
      <td><strong>Extend & Develop</strong></td>
      <td>Hot-deploy declarative JSON modules or build SDK modules → <a href="philosophy.md">Architecture</a> · <a href="guides/module-dev.md">Module Dev</a></td>
    </tr>
  </tbody>
</table>

## Documentation Structure

| Section | Coverage |
|---|---|
| **Getting Started** | Mental model, 3-minute setup, cross-platform clients, and connection modes |
| **Core Applications** | Complete feature guides for Notes, Journal, Ledger, Daily Tracking, and Collaboration |
| **Data & Privacy** | Offline-first engine, L0–L4 storage tiers, BYOS Vault E2EE, and exports |
| **AI & MCP** | Remote MCP onboarding, 70+ tool reference, published AI knowledge base, and Skills |
| **Self-Hosting** | Docker Compose deployment, HTTPS proxy, `/admin` integrations, backups, and FAQ |
| **Developers & Extending** | System architecture, boundary rules, declarative remote JSON apps, and cross-platform builds |

{% content-ref url="getting-started/concepts.md" %}
[Next: Core Concepts](getting-started/concepts.md)
{% endcontent-ref %}
