---
title: 欢迎使用小有纪
description: 小有纪（Yoji）官方文档：跨端覆盖、数据自主、集 Git 知识库、图文手帐、智能记账与日常追踪于一体的个人记录与知识工作台。
icon: book
---

# 小有纪官方文档

**小有纪（Yoji）** 是一个面向长期使用的个人生活记录与知识管理平台，原生覆盖 **macOS / Windows / Linux / Android / iOS** 客户端、**网页版（PWA）** 与 **微信小程序**。

平台采用模块化工作台架构，将 **Git 知识库笔记、A5 图文手帐、智能记账与分账、习惯与健康追踪、多人协作空间** 整合在统一运行时中，支持 **纯本地离线、自有网盘端到端加密（BYOS Vault）与 Docker 私有化部署**，并通过统一 Remote MCP 协议向主流 AI 助手开放读写能力。

{% hint style="info" %}
本文档站由小有纪 **笔记模块** 与 Git 仓库双向同步生成。你可以直接通过阅读页右上角菜单获取 `llms.txt`、纯 Markdown 原文或只读 MCP 接口。
{% endhint %}

## 按场景开始阅读

<table data-view="cards">
  <thead>
    <tr>
      <th>目标场景</th>
      <th>推荐入口</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>首次使用</strong></td>
      <td>了解工作台结构并完成初始化配置 → <a href="getting-started/concepts.md">核心概念</a> · <a href="quickstart.md">三分钟快速上手</a></td>
    </tr>
    <tr>
      <td><strong>多端安装</strong></td>
      <td>获取桌面端与移动端原生壳，切换本地 / 自建 / 云端连接 → <a href="features/platforms.md">客户端与连接模式</a></td>
    </tr>
    <tr>
      <td><strong>保护数据主权</strong></td>
      <td>了解离线分片存储与 WebDAV / S3 端到端加密同步 → <a href="features/sync-privacy.md">存储架构与数据同步</a> · <a href="guides/byos-vault.md">BYOS Vault 配置</a></td>
    </tr>
    <tr>
      <td><strong>连接 AI 助手</strong></td>
      <td>通过 OAuth 2.1 或令牌接入 Claude、Cursor、Antigravity → <a href="guides/ai-mcp.md">接入 AI 助手</a> · <a href="guides/mcp-reference.md">MCP 工具参考</a></td>
    </tr>
    <tr>
      <td><strong>私有化部署</strong></td>
      <td>在个人 VPS 或家用 NAS 上启动 All-in-One 容器 → <a href="guides/self-host.md">Docker 快速部署</a> · <a href="guides/admin-integrations.md">后台配置与集成</a></td>
    </tr>
    <tr>
      <td><strong>二次开发与扩展</strong></td>
      <td>零代码热上架远程 JSON 模块或扩展内置模块 → <a href="philosophy.md">架构概览</a> · <a href="guides/module-dev.md">模块开发指南</a></td>
    </tr>
  </tbody>
</table>

## 文档结构总览

| 板块 | 说明 |
|---|---|
| **快速入门** | 产品基础概念、三分钟上手步骤、全端客户端安装与连接模式说明 |
| **核心应用** | 笔记、手帐、记账、日常追踪与成长、协作小组与计分板的完整功能手册 |
| **数据与隐私** | 离线优先引擎、L0–L4 存储层级、BYOS Vault 端到端加密与导出迁移 |
| **AI 与 MCP** | Remote MCP 接入流程、70+ 工具参考手册、公开知识库接口与官方 Skills |
| **私有化部署** | Docker Compose 部署、反向代理、后台第三方集成、备份升级与排障 FAQ |
| **开发者与扩展** | 系统架构、工程边界、声明式远程模块、内置模块开发与跨端构建发版 |

{% content-ref url="getting-started/concepts.md" %}
[下一步：核心概念](getting-started/concepts.md)
{% endcontent-ref %}
