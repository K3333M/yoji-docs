---
title: 公开知识库与官方 Skills
description: 将小有纪发布的文档站作为 AI 知识库（llms.txt、llms-full.txt、单页 Markdown 与只读 MCP），以及下载安装 5 套可选官方 AI Skills。
icon: book
---

# 公开知识库与官方 Skills

除了通过 `/mcp` 管理你的个人数据，小有纪还针对 **公开文档喂给 AI** 与 **客户端本地方法论增强** 提供了开箱即用的标准接口。

## 1. 将已发布文档直接作为 AI 知识库

每一本通过小有纪发布的文档站（系统文档 `/docs/` 及任意公开或加密分享 `/s/<token>/`）均原生内置以下接口，可在阅读页右上角 **「AI 知识库」** 菜单一键复制：

| 接口 | 地址格式 | 适用场景 |
|---|---|---|
| **`llms.txt` 目录索引** | `/docs/llms.txt` · `/s/<token>/llms.txt` | 标准 AI 文档索引（支持 `?lang=en` 切换语言），适合 Cursor `@Docs`、Claude 与搜索引擎抓取 |
| **`llms-full.txt` 整书全文** | `/docs/llms-full.txt` · `/s/<token>/llms-full.txt` | 按目录顺序拼接的纯 Markdown 全文，单链接即可导入 NotebookLM、Claude / ChatGPT Projects 或 Dify |
| **单页纯 Markdown** | 任意页面 URL 后追加 `.md`（或带 `Accept: text/markdown`） | 返回无 HTML 噪音的干净正文，大幅节省上下文 Token |
| **只读知识库 MCP** | `POST /docs/mcp` · `POST /s/<token>/mcp` | 提供 7 个只读工具：`get_tree`、`search`、`read_page`、`read_asset`、`get_outline`、`read_section`、`get_backlinks`；加密分享解锁后支持一键复制带只读令牌的配置 |

{% code title="将任意公开文档站接入为只读 MCP" %}
```json
{
  "mcpServers": {
    "yoji-docs": {
      "url": "https://<你的小有纪域名>/docs/mcp"
    }
  }
}
```
{% endcode %}

## 2. 可选离线官方 Skills

连接统一 `/mcp` 已自带服务端实时指南（`yoji_get_guide`）。以下 5 套离线 `SKILL.md` 为**可选项**，适合希望在对话里未显式提及「小有纪」时也能自动触发方法论的用户：

- **[打包下载全部 5 套 Skill（`yoji-skills.zip`）](/docs/~skills/yoji-skills.zip)**（由当前站点实时生成，自动写入本站点 `/mcp` 地址）

<table data-view="cards">
  <thead>
    <tr>
      <th>Skill</th>
      <th>适用场景</th>
      <th>下载</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>yoji-notes</code></td>
      <td>书籍信息架构、去水重构、多语言地道意译、克制富内容排版与大文件直传。</td>
      <td><a href="/docs/~skills/yoji-notes/SKILL.md">下载 SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-ledger</code></td>
      <td>消费准确归类、预算与账户余额监控、异常大额审计与共享账本对账。</td>
      <td><a href="/docs/~skills/yoji-ledger/SKILL.md">下载 SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-health</code></td>
      <td>可持续运动配速、自由运动记录、7 日滚动均值平滑体重波动与习惯辅导。</td>
      <td><a href="/docs/~skills/yoji-health/SKILL.md">下载 SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-study</code></td>
      <td>刻意练习与费曼输出法记录学习，自动生成复述自测题与阶段规划。</td>
      <td><a href="/docs/~skills/yoji-study/SKILL.md">下载 SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-review</code></td>
      <td>联动 <code>life_overview</code> + <code>ledger_*</code> + <code>notes_*</code> 生成数据驱动的周/月复盘。</td>
      <td><a href="/docs/~skills/yoji-review/SKILL.md">下载 SKILL.md</a></td>
    </tr>
  </tbody>
</table>

### 命令行一键安装

{% tabs %}
{% tab title="Claude Code" %}
```bash
mkdir -p ~/.claude/skills
curl -fsSL https://<你的小有纪域名>/docs/~skills/yoji-skills.zip -o /tmp/yoji-skills.zip
unzip -o /tmp/yoji-skills.zip 'yoji-*' -d ~/.claude/skills
```
{% endtab %}
{% tab title="Antigravity" %}
```bash
mkdir -p ~/.gemini/config/skills
curl -fsSL https://<你的小有纪域名>/docs/~skills/yoji-skills.zip -o /tmp/yoji-skills.zip
unzip -o /tmp/yoji-skills.zip 'yoji-*' -d ~/.gemini/config/skills
```
{% endtab %}
{% tab title="Cursor / Codex（项目级）" %}
```bash
mkdir -p .agents/skills
curl -fsSL https://<你的小有纪域名>/docs/~skills/yoji-skills.zip -o /tmp/yoji-skills.zip
unzip -o /tmp/yoji-skills.zip 'yoji-*' -d .agents/skills
```
{% endtab %}
{% endtabs %}

{% content-ref url="self-host.md" %}
[下一步：Docker 快速部署](self-host.md)
{% endcontent-ref %}
