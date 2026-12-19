---
title: Clients & Connection Modes
description: Platform support matrix across macOS, Windows, Linux, Android, iOS, Web, and WeChat Mini Program, plus switching between Local-Only, Self-Hosted, and Cloud modes.
icon: monitor
---

# Clients & Connection Modes

Yoji powers desktop, mobile, and web from a single frontend codebase paired with **Tauri v2** native shells and a WeChat Mini Program target.

## 1. Platform Support Matrix

| Platform | Runtime | Packaging | Full Notes | Journal / Ledger / Daily | Self-Host Without CORS |
|---|---|---|---|---|---|
| **macOS** | Tauri v2 Native | `.dmg` (Apple Silicon / Intel) | Yes | Yes | Yes |
| **Windows** | Tauri v2 Native | `.msi` / `.exe` | Yes | Yes | Yes |
| **Linux** | Tauri v2 Native | `.AppImage` / `.deb` | Yes | Yes | Yes |
| **Android** | Tauri v2 Mobile | Split-ABI APK (`arm64-v8a` / `armeabi-v7a`) | Yes | Yes | Yes |
| **iOS** | Tauri v2 Mobile | Xcode signed build / `.ipa` | Yes | Yes | Yes |
| **Web / PWA** | Modern Browser | Zero-install same-origin site | Yes | Yes | Same-origin or CORS allowlist |
| **WeChat Mini Program** | WeChat | Scan to open | No | Yes | Allowed domain required |

## 2. Three Connection Modes in the Official Shell

Self-hosters **never need to build custom client binaries** — install the official native app and select a mode on launch:

1. **Local-Only**: No backend server required; records stay on-device (optionally synced via BYOS WebDAV / S3).
2. **Self-Hosted Backend**: Point to your own public domain or home LAN NAS address.
3. **Official Cloud**: Use the managed service with zero server maintenance.

### Switching Modes Later

Open **Settings → Server & Connection** anytime to switch between Local-Only, Self-Hosted, and Official Cloud or test a new server URL. Back up locally or allow pending sync queues to flush before switching.

## 3. Native Shell Highlights

- **Direct Host Networking**: Tauri v2 talks to your self-hosted API and LAN WebDAV/MinIO via the native host bridge, eliminating browser CORS headaches.
- **Pinch-Zoom Lock**: Global accidental viewport zoom is disabled across Android, iOS, and trackpads while preserving intentional zoom inside image viewers.
- **Device-Aware QR Sign-In**: Scanning a QR code displays the exact target client (`macOS Desktop`, `Windows Desktop`, `Android App`, `Web Browser`, etc.).
- **Unified Visual Identity**: Consistent adaptive app icon, themes, and skeleton loaders across all five native operating systems.

{% hint style="info" %}
To build and sign your own installers, see [App Store Extensions & Module Dev](../guides/module-dev.md).
{% endhint %}

{% content-ref url="notes.md" %}
[Next: Git Knowledge Base (Notes)](notes.md)
{% endcontent-ref %}
