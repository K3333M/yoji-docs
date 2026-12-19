---
title: 全端原生覆盖与多模式连接
description: 基于 Tauri v2 打造的 macOS / Windows / Linux / Android / iOS 全端原生壳，配合 Web / PWA 与微信小程序；支持本地离线、直连自建 All-in-One 后端（免 CORS）与官方云三种模式随时切换。
icon: monitor
tags:
  - 跨端
  - Tauri
  - macOS
  - Android
  - iOS
---

# 全端原生覆盖与多模式连接

小有纪用**同一套代码底座**覆盖桌面端、移动端与在线端，让你无论在电脑前写长文文档、在手机上拍手帐与记一笔，还是在微信里顺手打卡，都享有统一、克制、原生顺滑的体验。

## 1. 全端覆盖矩阵

<table data-view="cards">
  <thead>
    <tr>
      <th>终端平台</th>
      <th>技术方案与打包产物</th>
      <th>适用场景</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>桌面端（macOS / Windows / Linux）</strong></td>
      <td>基于 <strong>Tauri v2</strong> 原生轻壳，输出 macOS 双架构 <code>.dmg</code>（Apple Silicon + Intel）、Windows <code>.msi / .exe</code>、Linux <code>.AppImage / .deb</code>。</td>
      <td>宽屏侧栏高效写作（Git 笔记、A5 手帐、账本对账）、原生系统图标、零浏览器标签页干扰。</td>
    </tr>
    <tr>
      <td><strong>移动端（Android / iOS）</strong></td>
      <td>基于 <strong>Tauri v2 Mobile</strong>，Android 提供分架构 <code>arm64-v8a</code> / <code>armeabi-v7a</code> APK，iOS 支持 Xcode 真机签名与 <code>.ipa</code>。</td>
      <td>随手记账、打卡、拍照写手帐、防双指误缩放原生手感、移动端扫码登录自动识别设备类型。</td>
    </tr>
    <tr>
      <td><strong>网页版 & 微信小程序</strong></td>
      <td>同源响应式 <strong>Web / PWA</strong>（免安装即开即用）+ 轻量 <strong>微信小程序</strong>。</td>
      <td>任意设备临时访问、微信生态高频打卡与共享分账。</td>
    </tr>
  </tbody>
</table>

## 2. 官方原生壳：三种连接模式随时切换

你不需要为了自建后端而自己重新编译一整套 App。下载官方发布的全端客户端后，首次启动即可在以下三种模式中自由选择，之后随时可以在 **「设置 → 服务与连接」** 中一键切换：

{% stepper %}
{% step %}
### 模式一：纯本地离线（零账号、零服务器）

所有数据只保存在当前设备本地存储中，不向任何服务器发起登录或同步请求；你依然可以随时配置自己的 **WebDAV / S3（BYOS Vault）** 进行端到端加密同步。
{% endstep %}

{% step %}
### 模式二：直连你的自建 All-in-One 后端（推荐自建玩家）

填入你自己部署的后端地址（例如 `https://yoji.example.com` 或内网 NAS 地址），原生客户端立即切换为你的专属私有 App。

{% hint style="success" %}
**原生端直连自建免配 CORS**：与浏览器不同，Tauri v2 原生客户端通过本地宿主网络桥接直连你的自建后端，无需在反向代理或后台反复折腾跨域（CORS）策略，内网自建开箱即连。
{% endhint %}
{% endstep %}

{% step %}
### 模式三：连接官方托管服务

选择官方服务即可零运维体验全部云同步、协作账本、Git 笔记、手帐与远程 MCP 能力；未来任何一天想迁移到自建服务器，导出备份并切换地址即可平滑带走。
{% endstep %}
{% endstepper %}

## 3. 原生细节打磨

- **全端统一视觉与图标**：macOS、Windows、Linux、Android、iOS 统一使用同一套圆角微质感品牌图标与轻芽系深浅主题。
- **防误触与原生交互**：全端（Android / iOS / 触控板）禁用非预期的页面双指缩放，保留图片查看器等局部缩放能力；骨架屏与深色主题严格对齐各端视口。
- **扫码登录按端识别**：手机扫码登录桌面端或网页端时，确认页会精准展示当前待授权的终端类型（如 `macOS 桌面端`、`Windows 桌面端`、`Android 客户端`、`Web 网页版`），告别一律提示“Web 端”的困惑。

## 4. 自行编译与标准化发版

如果你希望自行签名、二次定制或为团队分发内网安装包，仓库已内置标准化的跨端构建脚本与版本归档体系：

```bash
# 查看或同步全端统一版本号（package.json / tauri.conf.json / Cargo.toml / Go 后端）
pnpm version:sync 1.7.8

# 编译并按版本号归档至 releases/v<ver>/（自动生成 SHA256SUMS.txt 与 manifest.json）
pnpm build:tauri:macos
pnpm build:tauri:android
pnpm build:tauri:windows
pnpm build:tauri:linux
pnpm build:tauri:ios
```

{% content-ref url="../guides/self-host.md" %}
[查看自建部署与客户端直连指南](../guides/self-host.md)
{% endcontent-ref %}
