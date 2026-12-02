---
title: 小有纪（Yoji）官方文档
description: 每天一点，小有所成。轻量、克制、可私有化部署的个人成长与生活记录平台。
icon: sprout
tags:
  - Yoji
  - 个人成长
  - 私有化部署
  - MCP
---

# 小有纪（Yoji）

> 每天一点，小有所成。 / Little steps, lasting growth.

**小有纪（Yoji）** 是一个轻量、克制、可私有化部署的个人成长与生活记录平台，支持 **网页版（含桌面宽屏布局）** 与 **微信小程序**。它将习惯、运动、体重、学习、记账、纪念日、计分、约定小组与 Git 知识库整合在统一的「应用 + 小组件 + 宿主」运行时中，让你<mark>不登录即可离线使用，登录或自建即可多端加密同步与 AI 联动</mark>。

## 核心特色

<table data-view="cards">
  <thead>
    <tr>
      <th>特性</th>
      <th>说明</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>离线优先与数据自主</strong></td>
      <td>免登录即纯本地运行；支持自有后端多端同步、BYOS（WebDAV / S3 + 客户端 AES-256-GCM 端到端加密）以及原生 Git 仓库存储。</td>
    </tr>
    <tr>
      <td><strong>统一平台 Remote MCP</strong></td>
      <td>单一 <code>/mcp</code> 端点贯通笔记、记账、运动、体重、习惯、学习与跨应用复盘，按应用细粒度授权，配套 5 套方法论 AI Skill。</td>
    </tr>
    <tr>
      <td><strong>Git 知识库与公开文档站</strong></td>
      <td>双向同步 GitHub / GitLab / Gitea / Gitee / 通用 Git，支持 GitBook 富内容、草稿冲突合并、<code>LANGS.md</code> 多语言文档站与 SEO 公开分享（你正在阅读的本站即由它生成）。</td>
    </tr>
    <tr>
      <td><strong>开箱即用的私有化部署</strong></td>
      <td>单容器 All-in-One 镜像 + PostgreSQL，无需微信小程序，仅需 3 个环境变量启动，其余全部配置均可在 <code>/admin</code> 网页后台在线热改。</td>
    </tr>
  </tbody>
</table>

## 平台整体架构

```mermaid
flowchart LR
    U["用户终端<br/>网页版 / 微信小程序"] --> H["小有纪宿主运行时<br/>首页小组件 · 离线存储 · 同步队列"]
    H --> M1["日常记录应用<br/>习惯 · 运动 · 体重 · 学习 · 纪念日 · 计分 · 小组"]
    H --> M2["智能记账<br/>多账本 · AI 识别 · 共享分账 · 公众号"]
    H --> M3["Git 知识库<br/>草稿 · LANGS.md · 公开文档站"]
    H -->|HTTPS Sync| API["Go 后端服务<br/>API · /admin · /s 公开站"]
    H -->|E2EE AES-256-GCM| BYOS["自有云盘<br/>WebDAV / S3"]
    AI["AI 助手<br/>Claude / Cursor / Antigravity"] -->|Streamable HTTP| MCP["统一 Remote MCP<br/>POST /mcp"]
    MCP --> API
    API --> DB["PostgreSQL 16"]
    API <--> GIT["Git 平台<br/>GitHub / Gitea / GitLab / Gitee"]
```

## 推荐阅读路径

- **第一次使用小有纪**：先看 [快速开始](quickstart.md)，3 分钟了解免登录体验、账号登录与首页小组件编排。
- **想了解各应用怎么用**：依次浏览 [日常记录与成长](features/daily-apps.md)、[智能记账与共享分账](features/ledger.md)、[Git 知识库与多语言文档站](features/notes.md)。
- **关心隐私与数据归属**：查看 [离线优先与数据自主](features/sync-privacy.md) 了解云同步、BYOS 端到端加密与自定义服务器。
- **用 AI 帮你记账、写笔记、做周复盘**：直接阅读 [AI 助手与统一 MCP 接入](guides/ai-mcp.md)。
- **想自己部署一台实例或开发新应用**：参考 [私有化部署与运维指南](guides/self-host.md) 与 [应用架构与模块开发](guides/module-dev.md)。

{% content-ref url="quickstart.md" %}
[快速开始](quickstart.md)
{% endcontent-ref %}
