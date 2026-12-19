---
title: 小有纪是什么
description: 每天一点，小有所成。认识小有纪（Yoji）——数据私有化、全端原生覆盖、集 Git 知识库笔记与 A5 图文手帐于一体、支持应用商店式扩展与 AI 统一 MCP 无缝接入的个人生活与知识工作台。
icon: book
tags:
  - Yoji
  - 数据私有化
  - 全端原生
  - 手帐
  - 笔记
  - MCP
---

# 小有纪（Yoji）

> 每天一点，小有所成。 / Little steps, lasting growth.

**小有纪（Yoji）** 是一个强调 **数据私有化、全端原生覆盖、重磅双旗舰应用（Git 笔记 & A5 图文手帐）、应用商店式热扩展与 AI 无缝接入** 的个人成长、生活记录与知识工作台。

它用同一套工程底座覆盖 **macOS / Windows / Linux / Android / iOS 原生客户端（Tauri v2）**、**网页版（桌面宽屏 + 移动 PWA）** 与 **微信小程序**，让你<mark>免登录即可离线使用，官方全端壳可随时直连自己的 All-in-One 私有后端或 BYOS 加密云盘，并与 Claude / Cursor / Antigravity 等 AI 助手通过统一 MCP 深度协同</mark>。

{% hint style="info" %}
你正在阅读的这份官方文档，本身就是通过小有纪 **笔记模块** 编写、与 Git 仓库双向同步并由内置 SSR 引擎直接发布的公开文档站。
{% endhint %}

## 五大核心亮点

<table data-view="cards">
  <thead>
    <tr>
      <th>核心亮点</th>
      <th>为什么值得托付十年数据</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>数据私有化（L0–L4 自由选择）</strong></td>
      <td>纯本地离线、统一 <strong>BYOS Vault（WebDAV / S3 + 客户端 AES-256-GCM 端到端加密）</strong>、三分钟 Docker All-in-One 自建，以及原生 Git 仓库与 Immich 私有相册直连；支持免密家人空间分享，随时一键迁移。</td>
    </tr>
    <tr>
      <td><strong>全端原生覆盖</strong></td>
      <td>基于 <strong>Tauri v2</strong> 提供 macOS / Windows / Linux / Android / iOS 全端轻壳，搭配 Web / PWA 与微信小程序；官方壳支持「纯本地 / 自建后端（免配 CORS）/ 官方云」随时一键切换。</td>
    </tr>
    <tr>
      <td><strong>双旗舰重磅应用：笔记 & 手帐</strong></td>
      <td><strong>Git 知识库笔记</strong>（GitBook 富内容块、安全草稿、<code>LANGS.md</code> 多语言、SSR 公开站）与 <strong>A5 纸面图文手帐</strong>（5 套纸张色板 + 深色纸面适配、照片流、那年今日、年度回顾）双核驱动。</td>
    </tr>
    <tr>
      <td><strong>应用商店式拓展</strong></td>
      <td>习惯、运动、体重、学习、智能记账与共享分账、纪念日、小组、计分板按需启停；支持后台提交<strong>声明式 JSON 零代码热上架</strong>新应用，或用 TypeScript SDK 开发隔离内置模块。</td>
    </tr>
    <tr>
      <td><strong>AI 无缝接入</strong></td>
      <td>统一 Remote MCP（<code>POST /mcp</code>，支持 OAuth 2.1 + PKCE 与细粒度令牌）开放 70+ 工具贯通笔记、手帐、记账与健康生活；每本公开文档原生输出 <code>llms.txt</code> 与只读 MCP；记账支持任意 OpenAI 兼容 API 或本地离线 OCR + LLM。</td>
    </tr>
  </tbody>
</table>

## 怎么开始用？

{% tabs %}
{% tab title="全端原生 / 网页版（0 门槛）" %}
1. 下载对应平台客户端（macOS / Windows / Linux / Android / iOS）或直接打开网页版，首次启动即可选择 **本地离线 / 直连自建 / 官方云**。
2. 在 **「应用」** 中按需启用笔记、手帐、记账、习惯、运动等模块，点击首页 **「编辑首页」** 自由编排小组件。
3. 随时在「设置 → 数据与存储」中绑定自己的 **WebDAV / S3（统一 BYOS Vault）** 开启零知识端到端加密同步，或在「服务与连接」中切换为你的自建后端。
{% endtab %}
{% tab title="AI 助手联动（统一 MCP）" %}
1. 在支持 OAuth 2.1 的 AI 客户端中直接填写 `https://<你的域名>/mcp` 一键授权，或在 **「笔记 → MCP 接入」** 创建细粒度个人访问令牌（`yjn_...`）。
2. 即可让 Claude、Cursor、Antigravity 协同写书翻译、记录手帐与照片、批量记账审预算，以及生成基于真实数据的周/月复盘。
3. 服务端内置云端活指南 `yoji_get_guide`，也可按需下载 **[全部 5 套官方 Skill 打包（`yoji-skills.zip`）](/docs/~skills/yoji-skills.zip)**。
{% endtab %}
{% tab title="三分钟私有化部署" %}
1. 任意支持 Docker Compose v2 的 1C1G VPS 或家用 NAS 均可流畅运行（基础常驻内存 `< 150 MB`）。
2. 克隆仓库并在 `.env` 中仅填写 **3 个必填项**（`POSTGRES_PASSWORD`、`JWT_SECRET`、`PUBLIC_URL`），执行 `docker compose up -d`。
3. 浏览器打开 `/admin/` 初始化首个管理员，随后即可用官方 macOS / Android / iOS / Web 壳直接填入你的域名连接（原生端直连免配 CORS）。
{% endtab %}
{% tab title="应用商店与开发者扩展" %}
- **零代码热上架**：在后台提交声明式 JSON，无需重新编译客户端即可动态下发新记录应用。
- **内置模块开发**：在 `src/modules/<id>/` 按标准清单新增应用，`pnpm gen` 自动生成路由与注册表，`pnpm ci:check` 一键校验架构边界与包体积。
{% endtab %}
{% endtabs %}

## 平台整体架构

```mermaid
flowchart LR
    U["全端客户端<br/>Tauri v2 (macOS/Win/Linux/Android/iOS)<br/>Web PWA · 微信小程序"] --> H["小有纪宿主运行时<br/>应用商店 · 首页小组件 · 本地分片 · 同步队列"]
    H --> F1["旗舰应用<br/>Git 知识库笔记 · A5 图文手帐"]
    H --> F2["生活与效率应用<br/>智能记账 · 习惯 · 运动 · 体重 · 学习 · 纪念日 · 小组 · 远程模块"]
    H -->|原生直连 / HTTPS 增量同步| API["Go All-in-One 后端<br/>API · /admin · /docs · /s 公开站"]
    H -->|统一 BYOS Vault (E2EE)| BYOS["自有存储与相册<br/>WebDAV / S3 / Immich"]
    AI["AI 助手<br/>Claude / Cursor / Antigravity"] -->|OAuth 2.1 / Bearer| MCP["统一 Remote MCP<br/>POST /mcp (70+ 工具)"]
    MCP --> API
    API --> DB["PostgreSQL 16"]
    API <--> GIT["Git 平台<br/>GitHub / Gitea / GitLab / Gitee"]
```

## 系统文档导览

- **认识小有纪**：[设计理念与五大优势](philosophy.md) · [全端原生覆盖与多模式连接](features/platforms.md)
- **重磅应用与日常能力**：[Git 知识库与文档站](features/notes.md) · [图文手帐与纸面日记](features/journal.md) · [智能记账与分账](features/ledger.md) · [日常记录与成长](features/daily-apps.md)
- **AI 与数据主权**：[AI 助手与统一 MCP](guides/ai-mcp.md) · [数据私有化与统一存储（BYOS Vault）](features/sync-privacy.md)
- **上手与自建扩展**：[三分钟快速上手](quickstart.md) · [私有化部署与运维](guides/self-host.md) · [应用商店扩展与模块开发](guides/module-dev.md)
