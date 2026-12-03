---
title: Quick Start
description: Get up and running with Yoji in 3 minutes — local-only start, home widgets, sign-in options, and multi-device sync.
icon: compass
---

# Quick Start

Yoji is designed for **zero-friction starts and progressive opt-in**: open the app and start recording immediately on your device. Sign in or connect your own storage only when you want multi-device sync, shared books/groups, Git notes, or AI MCP access.

## 1. Choose How You Use Yoji

{% tabs %}
{% tab title="Web App (Recommended)" %}
Open your Yoji site and click the primary button to enter the workspace (`/#/`):

- **Desktop Widescreen (≥ 900px)**: Persistent sidebar navigation, keyboard shortcuts, and full support for **Git Notes** and **MCP Token Management**.
- **Mobile Browser**: Single-column mobile shell with PWA home-screen install and browser Web Push reminders.
- **Return to Product Home**: Click the Yoji logo at the top-left of the sidebar anytime to return to `/`.
{% endtab %}
{% tab title="WeChat Mini Program" %}
If your instance is linked to a WeChat Mini Program, scan to track habits, workouts, weight, study, expenses, anniversaries, groups, and scoreboards natively in WeChat, synced in real time with the Web App under the same account.

{% hint style="info" %}
**Notes (Git Knowledge Base)** is a web-only module and is excluded from the Mini Program build to keep the Mini Program lightweight.
{% endhint %}
{% endtab %}
{% tab title="Local-Only / BYOS" %}
Prefer not to create an account on any server?

1. Enter the app directly — all records persist locally on your device.
2. Open **Settings → Data & Storage** anytime to export backups or connect your own **WebDAV / S3 (BYOS)** bucket with a client-side AES-256-GCM encryption passphrase.
{% endtab %}
{% endtabs %}

## 2. Three Steps to Make It Yours

{% stepper %}
{% step %}
### Enable Only the Apps You Need

Open **Apps** from the sidebar or bottom bar and toggle on the modules you care about — Habit, Ledger, Workout, Weight, Study, Anniversary, Off-Work Countdown, Group, Tally, or Notes. Disabled apps stay completely out of your way.
{% endstep %}

{% step %}
### Arrange Your Home Widgets

Yoji never floods your home screen with unrequested widgets. Click **Edit Home** to curate your own layout:

- **Display Widgets**: Ledger overview, weight trend, off-work countdown, daily progress, and group check-ins with semantic sizes (`small` / `medium` / `large`).
- **Today's Items**: Explicitly pin the habits or workouts you want to see each day. Unpinning only updates the home view and never deletes historical data.
{% endstep %}

{% step %}
### Sign In or Configure Sync (Optional)

When ready for cross-device sync or AI access, open **Settings → Account & Security**:

- Sign in with **Username & Password**, **OAuth / OIDC** (GitHub, Linux.do, Gitee, QQ, Google, or any number of custom OIDC providers depending on instance settings), **WeChat QR**, or **Device Code**.
- Bind multiple sign-in methods to the same account, or point the client at your own self-hosted Yoji server.
{% endstep %}
{% endstepper %}

## 3. Everyday Tips

- **Themes & Dark Mode**: Switch between light, dark, and system themes — your preference syncs across devices.
- **Remove ≠ Delete**: Removing a widget or unpinning an item from Home only changes layout; deleting records always happens explicitly inside the module.

{% content-ref url="features/sync-privacy.md" %}
[Sync & Data Sovereignty](features/sync-privacy.md)
{% endcontent-ref %}
