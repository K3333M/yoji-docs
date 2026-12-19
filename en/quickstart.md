---
title: 3-Minute Quick Start
description: Get up and running with Yoji in 3 minutes — native apps across 5 OSes or Web, Local/Self-Hosted/Official connection modes, home widgets, and multi-device sync.
icon: compass
---

# 3-Minute Quick Start

Yoji is built for **zero-friction starts and progressive opt-in**: open a native app or browser and start recording locally immediately. Switch to your own BYOS vault, self-hosted server, or cloud sync whenever you are ready.

## 1. Choose Your Platform

{% tabs %}
{% tab title="Native Clients (Recommended)" %}
Install the lightweight **Tauri v2 native app** on **macOS, Windows, Linux, Android, or iOS**:

- **Pick Your Mode on First Launch**: Choose **Local-Only**, **Connect to Self-Hosted Server** (zero CORS configuration needed), or **Official Cloud**.
- **Switch Anytime**: Changed your mind later? Switch modes or server URLs anytime under **Settings → Server & Connection**.
- **Native Polish**: Unified app icon across all OSes, pinch-zoom protection on mobile, and device-aware QR sign-in prompts (`macOS Desktop`, `Android App`, etc.).
{% endtab %}
{% tab title="Web App (Zero Install)" %}
Open your Yoji site and click the primary button to enter the workspace (`/#/`):

- **Desktop Widescreen (≥ 900px)**: Persistent sidebar navigation, keyboard shortcuts, and full support for **Git Notes**, **A5 Paper Journal**, and **MCP Token Management**.
- **Mobile Browser**: Single-column mobile shell with PWA home-screen install and browser Web Push reminders.
- **Return to Product Home**: Click the Yoji logo at the top-left of the sidebar anytime to return to `/`.
{% endtab %}
{% tab title="WeChat Mini Program" %}
If your instance is linked to a WeChat Mini Program, scan to track habits, workouts, weight, study, expenses, journal entries, anniversaries, groups, and scoreboards natively in WeChat, synced in real time with your desktop and web apps.

{% hint style="info" %}
**Notes (Git Knowledge Base)** is excluded from the Mini Program build to keep the Mini Program fast and within bundle limits.
{% endhint %}
{% endtab %}
{% tab title="Local-Only + BYOS Vault" %}
Prefer not to create an account on any server?

1. Pick **Local-Only** on launch — all records persist locally on your device.
2. Open **Settings → Data & Storage** anytime to export full backups or connect your **Unified BYOS Vault (WebDAV / S3)** with client-side AES-256-GCM encryption for both logs and journal photos.
{% endtab %}
{% endtabs %}

## 2. Three Steps to Make It Yours

{% stepper %}
{% step %}
### Enable Only the Apps You Need

Open **Apps** from the sidebar or bottom bar and toggle on the modules you care about — **Git Notes**, **Paper Journal**, **Smart Ledger**, **Habit**, **Workout**, **Weight**, **Study**, **Anniversary**, **Off-Work Countdown**, **Group**, **Tally**, or any remote JSON module. Disabled apps stay invisible.
{% endstep %}

{% step %}
### Arrange Your Home Widgets

Yoji never floods your home screen with unrequested cards. Click **Edit Home** to curate your own layout:

- **Display Widgets**: Ledger overview, weight trend, off-work countdown, daily progress, and group check-ins with semantic sizes (`small` / `medium` / `large`).
- **Today's Items**: Explicitly pin the habits or workouts you want to see each day. Unpinning only changes home layout and never deletes historical records.
{% endstep %}

{% step %}
### Sign In or Configure Sync (Optional)

When ready for cross-device sync or AI access, open **Settings → Account & Security**:

- Sign in with **Username & Password**, **OAuth / OIDC** (GitHub, Linux.do, Gitee, QQ, Google, or any number of custom OIDC providers), **WeChat QR**, or **Device Code**.
- Bind multiple sign-in methods to the same account, or switch anytime to your own self-hosted All-in-One backend under **Settings → Server & Connection**.
{% endstep %}
{% endstepper %}

## 3. Everyday Tips

- **Themes & Adaptive Dark Paper**: Switch between light, dark, and system themes — Journal paper palettes automatically adapt for comfortable night reading, and your preference syncs across devices.
- **Remove ≠ Delete**: Removing a widget or unpinning an item from Home only updates layout; deleting records always requires explicit confirmation inside the module.

{% content-ref url="features/sync-privacy.md" %}
[Data Privacy & Unified Storage (BYOS Vault)](features/sync-privacy.md)
{% endcontent-ref %}
