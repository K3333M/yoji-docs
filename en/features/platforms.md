---
title: Cross-Platform Native Clients
description: Native Tauri v2 apps for macOS, Windows, Linux, Android, and iOS alongside Web/PWA and WeChat Mini Program — switch anytime between Local-Only, Self-Hosted (no CORS needed), and Official Cloud.
icon: monitor
tags:
  - Cross-Platform
  - Tauri
  - macOS
  - Android
  - iOS
---

# Cross-Platform Native Clients

Yoji runs across desktop, mobile, and web from a **single unified codebase**, giving you the same calm, responsive experience whether you are writing long-form docs on desktop, capturing journal photos on your phone, or logging a quick expense in WeChat.

## 1. Platform Coverage Matrix

<table data-view="cards">
  <thead>
    <tr>
      <th>Platform</th>
      <th>Runtime & Artifacts</th>
      <th>Best For</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>Desktop (macOS / Windows / Linux)</strong></td>
      <td>Lightweight <strong>Tauri v2</strong> native shell shipping macOS dual-arch <code>.dmg</code> (Apple Silicon + Intel), Windows <code>.msi / .exe</code>, and Linux <code>.AppImage / .deb</code>.</td>
      <td>Widescreen Git Notes writing, A5 paper journaling, budget reconciliation, and distraction-free native windows.</td>
    </tr>
    <tr>
      <td><strong>Mobile (Android / iOS)</strong></td>
      <td><strong>Tauri v2 Mobile</strong> with split-ABI Android APKs (<code>arm64-v8a</code> / <code>armeabi-v7a</code>) and Xcode-signed iOS builds (<code>.ipa</code>).</td>
      <td>On-the-go expenses, habits, photo journaling, pinch-zoom lock for native touch feel, and accurate device-type labels during QR sign-in.</td>
    </tr>
    <tr>
      <td><strong>Web / PWA & WeChat Mini Program</strong></td>
      <td>Same-origin responsive <strong>Web / PWA</strong> (zero install) + lightweight <strong>WeChat Mini Program</strong>.</td>
      <td>Instant browser access on any machine and effortless check-ins or shared ledgers inside WeChat.</td>
    </tr>
  </tbody>
</table>

## 2. One Official Shell, Three Connection Modes

You never need to compile your own mobile or desktop app just to self-host Yoji. Install the official client, pick a mode on first launch, and switch anytime under **Settings → Server & Connection**:

{% stepper %}
{% step %}
### Local-Only (Zero Account, Zero Server)

All records stay strictly on your device. Whenever you want cross-device sync without a backend server, attach your own **WebDAV / S3 (BYOS Vault)** with client-side end-to-end encryption.
{% endstep %}

{% step %}
### Connect to Your Self-Hosted All-in-One Backend (Recommended for Self-Hosters)

Enter your self-hosted URL (e.g., `https://yoji.example.com` or a home LAN NAS address), and the official native shell becomes your private client immediately.

{% hint style="success" %}
**Zero CORS Headaches on Native Clients**: Unlike browser origins, Tauri v2 native shells talk directly to your self-hosted backend via the native host bridge — no reverse-proxy CORS tuning needed.
{% endhint %}
{% endstep %}

{% step %}
### Connect to Official Hosted Cloud

Start with zero server maintenance and full cloud sync, shared ledgers, Git Notes, Journal, and Remote MCP. If you move to self-hosting later, export your data and point the same app to your own URL.
{% endstep %}
{% endstepper %}

## 3. Native Polish Across Every Device

- **Unified Visual Identity**: Consistent adaptive app icon and Soft Growth light/dark palettes across macOS, Windows, Linux, Android, and iOS.
- **Native Touch Behavior**: Accidental viewport pinch-to-zoom is locked globally on mobile/trackpad while preserving intentional zoom inside image viewers.
- **Device-Aware QR Sign-In**: Scanning a QR code displays the exact target client (`macOS Desktop`, `Windows Desktop`, `Android App`, `Web Browser`, etc.) instead of a generic "Web" prompt.

## 4. Standardized Self-Builds & Release Packaging

Want to sign builds with your own certificates or distribute custom binaries? The repository includes unified version syncing and release archiving:

```bash
# Sync version across package.json, tauri.conf.json, Cargo.toml, and Go backend
pnpm version:sync 1.7.8

# Build and archive into releases/v<ver>/ with SHA256SUMS.txt & manifest.json
pnpm build:tauri:macos
pnpm build:tauri:android
pnpm build:tauri:windows
pnpm build:tauri:linux
pnpm build:tauri:ios
```

{% content-ref url="../guides/self-host.md" %}
[Read Self-Hosting & Native Client Connection Guide](../guides/self-host.md)
{% endcontent-ref %}
