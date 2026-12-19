---
title: 3-Minute Quick Start
description: Launch Yoji, enable only the apps you need, arrange your home widgets, and optionally turn on multi-device sync.
icon: zap
---

# 3-Minute Quick Start

Yoji is **offline-first** by default: start recording immediately on your device with zero account, then opt into BYOS sync, self-hosting, collaboration, or AI whenever you want.

## 1. Choose Your Entry Point

{% tabs %}
{% tab title="Desktop & Mobile Native Apps" %}
Install the Tauri v2 client for **macOS, Windows, Linux, Android, or iOS**. On first launch, choose your connection mode:

1. **Local-Only**: Enter immediately with all data stored strictly on your device.
2. **Self-Hosted Backend**: Enter your instance URL (e.g., `https://yoji.example.com`) — native clients connect directly without browser CORS issues.
3. **Official Cloud**: Start with zero-ops hosted sync and collaboration.

> Switch modes anytime later under **Settings → Server & Connection**.
{% endtab %}
{% tab title="Web App (Zero Install)" %}
Open your Yoji URL in any modern browser and click **Enter App**:

- **Desktop Widescreen (≥ 900px)**: Persistent sidebar with full support for Git Notes, A5 Paper Journal, and MCP management.
- **Mobile Browser**: Single-column touch layout with PWA install and browser Web Push notifications.
{% endtab %}
{% tab title="WeChat Mini Program" %}
Scan your instance's Mini Program code to use Habits, Workouts, Weight, Study, Ledger, Journal, Anniversaries, Groups, and Scoreboards inside WeChat, synced live with your desktop and web apps under the same account.

{% hint style="info" %}
**Notes (Git Knowledge Base)** is exclusive to desktop/mobile native apps and Web to keep the Mini Program lightweight.
{% endhint %}
{% endtab %}
{% endtabs %}

## 2. Set Up Your Workspace

{% stepper %}
{% step %}
### Step 1: Enable the Apps You Want

Open **Apps** from the sidebar or bottom bar and toggle on only what you need (Notes, Journal, Ledger, Habit, Workout, etc.). Disabled apps stay completely out of sight.
{% endstep %}

{% step %}
### Step 2: Arrange Home Widgets

Click **Edit Home** to tailor your daily dashboard:

- **Display Widgets**: Ledger summary, weight trend, off-work countdown, daily progress, and group check-ins in small / medium / large sizes.
- **Today's Items**: Pin the specific habits or workouts you want to check off directly from Home.
{% endstep %}

{% step %}
### Step 3: Turn On Sync (Optional)

When ready to sync across devices:

- **Serverless Sync**: Open **Settings → Data & Storage** to connect your own WebDAV or S3 bucket with client-side E2EE (see [BYOS Vault Sync](guides/byos-vault.md)).
- **Account Sync**: Open **Settings → Account & Security** to sign in via password, OAuth / custom OIDC, WeChat QR, or device code.
{% endstep %}
{% endstepper %}

## 3. Useful Everyday Settings

- **Appearance**: Choose light, dark, or system theme under **Settings → Appearance** — Journal paper palettes adapt automatically for dark mode.
- **Local Backups**: Export or restore full local snapshots anytime under **Settings → Data & Storage**, even in Local-Only mode.

{% content-ref url="features/platforms.md" %}
[Next: Clients & Connection Modes](features/platforms.md)
{% endcontent-ref %}
