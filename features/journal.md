---
title: 图文手帐与纸面日记
description: A5 纸面质感的图文手帐应用：5 套纸张色板与深色模式无缝适配、多图排版、照片流、那年今日、统一 BYOS Vault 与 Immich 媒体库，以及全套 AI MCP 协同。
icon: book-open
tags:
  - 手帐
  - 日记
  - 照片流
  - BYOS
---

# 图文手帐与纸面日记

**手帐（Journal）** 是小有纪与 **知识库笔记（Notes）** 并列的另一款重磅旗舰应用。如果说笔记用来沉淀结构化的知识与公开文档，那么手帐就是留给你自己的 **A5 纸面生活画册**——把每一天的文字、心情、天气、地点与照片安静地装订在一起。

## 1. 纸面质感与深色模式自适应

手帐刻意克制信息密度，还原实体纸本的呼吸感与书写节奏：

<table data-view="cards">
  <thead>
    <tr>
      <th>视觉与排版</th>
      <th>特性说明</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>5 套精选纸张色板</strong></td>
      <td>提供奶油白、米灰纸、淡苔绿、浅雾蓝、暖杏色等纸张底色与网格/点阵/横线纸纹，按手帐本独立定制。</td>
    </tr>
    <tr>
      <td><strong>深色模式原生调优</strong></td>
      <td>切换深色主题时，纸张底色、纸纹线条与墨水字色同步自适应为低眩光深纸面，保证夜间长文阅读依然舒适清晰。</td>
    </tr>
    <tr>
      <td><strong>多本手帐与自由图文</strong></td>
      <td>支持按主题建立多本手帐（日常日记、旅行手帐、育儿记录、读书随笔），每篇自动记录日期、天气、心情标签与多图排版。</td>
    </tr>
    <tr>
      <td><strong>那年今日与年度回顾</strong></td>
      <td>自动浮现往年同一天的记录与照片，配合统计视图直观回顾每月的书写频率、心情分布与相册轨迹。</td>
    </tr>
  </tbody>
</table>

## 2. 照片流与统一私有存储

照片往往是个人记录里最珍贵、也最占空间的数据。小有纪的手帐媒体体系完全收口到统一的私有存储架构：

{% tabs %}
{% tab title="统一 BYOS Vault（推荐）" %}
在「设置 → 数据与存储」中只需配置一次自己的 **WebDAV（坚果云 / Nextcloud / Alist / 家用 NAS）** 或 **S3 兼容存储（MinIO / Cloudflare R2 / AWS S3 / OSS）**，手帐的文字分片与原图照片即自动归档到你自己的存储空间，并支持客户端 **AES-256-GCM 端到端加密**。
{% endtab %}
{% tab title="Immich 私有相册直连" %}
如果你已经自建了开源相册 **Immich**，可在手帐模块内单独开启模块级覆写：直接检索并引用 Immich 相册中的照片，无需重复上传备份，原图始终留在你的家用服务器中。
{% endtab %}
{% tab title="托管 / 自建后端 + 照片检索" %}
连接自建或托管 Yoji 后端时，手帐支持跨设备实时同步、按日期与关键词检索图文内容与照片附件，并支持通过一次性直传 URL 快速上传高清图片。
{% endtab %}
{% endtabs %}

{% hint style="info" %}
**免密家人空间分享**：通过统一存储层，你可以生成受控的只读或协同空间邀请，与家人共享某本手帐或家庭相册记录，无需让对方注册复杂账号或交出主仓库密钥。
{% endhint %}

## 3. 与 AI 助手协同（`journal_*` MCP）

开启统一 Remote MCP（`POST /mcp`）并授权 `journal` 模块后，你可以在 Claude、Cursor、Antigravity 中自然对话：

- **语音/对话速写手帐**：把今天发生的事、照片或语音转写发给 AI，调用 `journal_add_entry` 自动整理成结构清晰的日记条目。
- **回顾「那年今日」与主题检索**：调用 `journal_on_this_day`、`journal_search`、`journal_stats` 与 `journal_summary`，让 AI 结合账单和健康数据生成有温度的月度/年度生活总结。
- **图文照片管理**：通过 `journal_search_photos`、`journal_attach_photos` 与 `journal_create_photo_upload_url` 实现大尺寸照片直传与图文关联。

{% content-ref url="../guides/ai-mcp.md" %}
[查看完整工具清单：AI 助手与统一 MCP](../guides/ai-mcp.md)
{% endcontent-ref %}
