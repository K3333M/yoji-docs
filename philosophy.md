---
title: 设计原则与架构概览
description: 了解小有纪的产品设计原则、全栈系统架构图、前端 8 层目录职责与 CI 强制守护的四条架构边界。
icon: layers
---

# 设计原则与架构概览

本章面向希望深入理解系统内部结构、参与二次开发或评估长期可维护性的开发者与技术用户。

## 1. 产品设计原则

小有纪在产品层面守住四条基线：

- **克制反馈（Soft Growth）**：采用低饱和度的纸面与草木绿配色，提供浅色 / 深色 / 跟随系统主题与自适应深色手帐纸面；不引入断签惩罚、红点催促或弹窗打扰。
- **离线优先与数据主权**：所有记录先落本机分片存储，并由用户自由选择纯本地、BYOS 端到端加密、自建后端或 Git / Immich 专业仓库。
- **按需组合**：应用模块按需启停；新模块不擅自修改用户首页；移出首页展示永不删除历史数据。
- **开放标准优先**：笔记采用标准 Git + Markdown、公开文档输出 `llms.txt`、AI 协同采用标准 Remote MCP（OAuth 2.1 + Streamable HTTP）。

## 2. 系统总体架构

```mermaid
flowchart LR
    U["全端客户端<br/>Tauri v2 (macOS/Win/Linux/Android/iOS)<br/>Web PWA · 微信小程序"] --> H["小有纪宿主运行时<br/>应用商店 · 首页小组件 · 本地分片 · 同步队列"]
    H --> F1["知识与手帐<br/>Git 笔记 · A5 图文手帐"]
    H --> F2["生活与协作模块<br/>智能记账 · 习惯 · 运动 · 体重 · 学习 · 纪念日 · 小组 · 计分板 · 远程 JSON"]
    H -->|原生桥接 / HTTPS 增量同步| API["Go All-in-One 后端<br/>REST API · /admin · /docs · /s SSR"]
    H -->|统一 BYOS Vault (AES-256-GCM)| BYOS["个人存储与相册<br/>WebDAV / S3 / Immich"]
    AI["AI 客户端<br/>Claude / Cursor / Antigravity"] -->|OAuth 2.1 / PAT| MCP["统一 Remote MCP<br/>POST /mcp (70+ 工具)"]
    MCP --> API
    API --> DB["PostgreSQL 16"]
    API <--> GIT["Git 平台<br/>GitHub / Gitea / GitLab / Gitee"]
```

## 3. 工程分层与四条架构边界

前端源码与全端壳按职责划分为清晰目录，由 `scripts/check-boundaries.mjs` 在 CI 中自动阻断违规反向依赖：

```text
apps/tauri/     # Tauri v2 全端原生壳（macOS / Windows / Linux / Android / iOS）
releases/       # 标准化发版产物归档（按 v<ver>/ 生成 SHA256SUMS.txt 与 manifest.json）
server/         # Go All-in-One 后端（API / MCP / SSR 文档 / 统一存储与认证）
src/
├── ui/         # 纯展示设计原语与样式令牌（零业务、Store 或平台依赖）
├── host/       # 宿主外壳、宽屏布局与通用业务容器
├── engine/     # 核心运行时 SDK、领域逻辑、状态存储（含统一 Vault 适配器）与同步引擎
├── platform/   # 跨端适配层（Web H5 / Tauri v2 原生桥接 / 微信小程序）
├── modules/    # 完全隔离的功能模块（笔记、手帐、记账、习惯、运动等）
├── pages/      # 主包 Tab 页面
├── subpages/   # 独立分包二级页面
└── static/     # 静态资源
```

### 四条强制架构边界

1. **宿主不感知具体应用**：宿主代码禁止出现 `moduleId === 'ledger'` 等硬编码分支，特殊行为一律通过模块 `manifest` 声明。
2. **数据只经 `ModuleContext` 流动**：模块之间禁止互相 `import`，只能通过 `@/engine/runtime/sdk`、`@/engine/runtime/sdk-ui` 与 `@/ui/*` 原语访问宿主；跨模块数据共享仅通过具名公共指标（如 `ctx.metrics('weight')`）。
3. **首页不自动注入新应用数据**：首页小组件与「今日小事」均由用户主动编排。
4. **移除展示 ≠ 删除数据**：从首页移出小组件或停用应用入口，永不触碰模块业务数据。

{% content-ref url="guides/module-dev.md" %}
[下一步：应用商店扩展与模块开发](guides/module-dev.md)
{% endcontent-ref %}
