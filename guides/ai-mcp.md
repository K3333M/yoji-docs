---
title: AI 助手与统一 MCP 接入
description: 通过小有纪统一 Remote MCP（POST /mcp）与 5 套方法论 AI Skill，让 Claude、Cursor、Antigravity 等助手协同记账、写笔记与做周月复盘。
icon: spark
---

# AI 助手与统一 MCP 接入

小有纪内置了 **平台级统一 Remote MCP 服务**（基于 Streamable HTTP / JSON-RPC 2.0），通过单一端点 `https://<你的小有纪域名>/mcp` 向主流 AI 客户端开放 **笔记、记账、健康与生活记录** 全部能力，无需在本地安装或运行任何 MCP 进程。

## 1. 两分钟完成接入

{% stepper %}
{% step %}
### 创建个人访问令牌（PAT）

打开网页版小有纪，进入 **笔记 → MCP 接入**（或在顶部工具栏点击 MCP 图标）：

1. 为令牌命名（例如 `Cursor 日常助手` 或 `Claude 复盘专用`）。
2. 选择读写权限：**只读（`read`）** 仅允许查询、统计与复盘；**读写（`write`）** 允许记账、打卡、写草稿与提交。
3. 按需勾选授权的应用模块：支持 **全部应用（`*`）**，或细粒度限定为 **笔记（`notes`）**、**记账（`ledger`）**、**健康与生活（`life`）** 的任意组合。
4. 点击创建并复制以 `yjn_` 开头的令牌（仅展示一次）。
{% endstep %}

{% step %}
### 在你的 AI 客户端中配置 MCP

将以下配置填入支持 Streamable HTTP Remote MCP 的客户端（如 Claude Code、Cursor、Antigravity、Windsurf、Cherry Studio 等）：

{% code title="mcp.json" lineNumbers="true" %}
```json
{
  "mcpServers": {
    "yoji": {
      "url": "https://<你的小有纪域名>/mcp",
      "headers": {
        "Authorization": "Bearer yjn_你的访问令牌"
      }
    }
  }
}
```
{% endcode %}
{% endstep %}

{% step %}
### 安装配套方法论 Skill（强烈推荐）

MCP 只负责「让 AI 能调用工具」，而 **Skill 教会 AI 怎么用好这些工具**（例如怎么拆分一本结构清晰的书、怎样不误判内部转账、如何用 7 天趋势解读体重波动）。

无需登录即可直接在本页下载全部 5 套官方 Skill（已自动写入当前站点的统一 `/mcp` 地址）：

- **[一键打包下载全部 5 套 Skill（`yoji-skills.zip`）](/docs/~skills/yoji-skills.zip)** — 解压后即标准的 `yoji-*/SKILL.md` 目录结构，直接放入 AI 客户端的 skills 目录即可生效。
- 也可在下方「五套官方配套 Skill」中按需单独下载任意一份 `SKILL.md`。
{% endstep %}
{% endstepper %}

## 2. 统一 MCP 工具全景

所有工具按应用加统一前缀，令牌未授权的模块既不会出现在 `tools/list` 中，也无法被调用：

### 笔记模块（`notes_*`）

| 工具 | 权限 | 用途 |
|---|---|---|
| `notes_list_books` / `notes_list_workspaces` | 只读 | 列出书架上的全部书籍与可写 Git 工作区 |
| `notes_get_book_tree` / `notes_read_page` / `notes_search_notes` | 只读 | 读取目录（`SUMMARY.md`）、多语言配置、本书专属写作规范（`AGENTS.md`）、页面原文与全文检索 |
| `notes_list_drafts` / `notes_list_untranslated_pages` / `notes_list_shares` | 只读 | 查看未提交草稿、多语言缺译清单与公开链接 |
| `notes_get_history` / `notes_read_page_at` / `notes_get_share_stats` / `notes_check_links` | 只读 | 查看提交历史、指定版本原文、分享访问统计，以及书内断链与孤儿文件巡检 |
| `notes_create_book` / `notes_sync_book` | 读写 | 新建书籍或拉取远端 Git 最新提交 |
| `notes_rename_book` / `notes_move_book` / `notes_delete_book` | 读写 | 一步重命名书名与 Git 目录（同仓库原子迁移且分享不断链）、跨工作区迁移或移出书架 |
| `notes_save_page_draft` / `notes_append_page_draft` / `notes_upload_asset` / `notes_update_summary_draft` / `notes_move_page_draft` / `notes_delete_page_draft` / `notes_discard_draft` | 读写 | 页面新建/编辑/分段追加/上传图片附件/移动改名/删除写入草稿并同步维护 `SUMMARY.md`，或撤销草稿 |
| `notes_translate_page_draft` / `notes_configure_book_langs` | 读写 | 单页一键生成镜像译文草稿、无损开启/更新 `LANGS.md` |
| `notes_commit_drafts` / `notes_publish_share` / `notes_update_share` / `notes_revoke_share` | 读写 | 将确认后的草稿原子提交到 Git，或发布、修改/轮换、撤销公开分享链接 |

### 记账模块（`ledger_*`）

| 工具 | 权限 | 用途 |
|---|---|---|
| `ledger_list_books` / `ledger_list_categories` | 只读 | 列出个人与共享账本，以及内置支出/收入分类列表 |
| `ledger_list_bills` | 只读 | 按时间段、账本、分类、收支方向与关键词查询明细 |
| `ledger_summary` / `ledger_trend` | 只读 | 汇总区间收支总额、净结余、分类排行，以及近数月收支趋势对比 |
| `ledger_add_bill` / `ledger_batch_add_bills` | 读写 | 单笔或批量（最多 50 笔）记录支出/收入（支持中文分类名与共享账本） |
| `ledger_update_bill` / `ledger_delete_bill` | 读写 | 修改已有账单或按 ID 删除误记账单（个人账本采用 LWW 墓碑安全同步） |

### 健康、习惯、学习与跨应用复盘（`life_*`）

| 工具 | 权限 | 用途 |
|---|---|---|
| `life_list_items` / `life_create_item` | 只读 / 读写 | 列出运动、体重、习惯、学习、纪念日条目，或新建习惯/学习条目 |
| `life_log_workout` / `life_workout_stats` | 读写 / 只读 | 记录跑步/游泳/力量/自由运动等运动并统计区间训练量 |
| `life_log_weight` / `life_weight_trend` | 读写 / 只读 | 记录体重（kg）并查询近期趋势、区间极值与均值 |
| `life_habit_checkin` / `life_habit_summary` | 读写 / 只读 | 习惯打卡与周期活跃统计 |
| `life_log_study` / `life_study_summary` | 读写 / 只读 | 记录学习时长与要点笔记，汇总学习投入 |
| `life_list_anniversaries` / `life_add_anniversary` | 只读 / 读写 | 查看或新增纪念日与倒数日（支持阳历/农历与按年重复） |
| `life_list_logs` / `life_delete_log` | 只读 / 读写 | 查询最近原始打卡明细，或按 ID 删除误记的运动/体重/习惯/学习记录 |
| `life_overview` | 只读 | **一站式跨应用复盘聚合**：单次调用返回指定区间的收支、运动、体重、习惯、学习与近期纪念日全貌 |

## 3. 五套官方配套 Skill（直接下载）

{% hint style="success" %}
**打包下载全部 Skill**：[下载 `yoji-skills.zip`（含 README 与全部 5 套 Skill）](/docs/~skills/yoji-skills.zip)

所有下载文件均由当前小有纪站点实时生成，已自动填充本站的统一 MCP 端点，开箱即用。
{% endhint %}

<table data-view="cards">
  <thead>
    <tr>
      <th>Skill</th>
      <th>方法论与适用场景</th>
      <th>直接下载</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><code>yoji-notes</code></td>
      <td>信息架构拆书、去水重构、多语言地道意译与 GitBook 富内容克制排版；默认先写草稿供审阅再提交。</td>
      <td><a href="/docs/~skills/yoji-notes/SKILL.md">下载 SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-ledger</code></td>
      <td>高频生活消费准确归类、异常大额与订阅审计、月度收支复盘与多人共享账本对账。</td>
      <td><a href="/docs/~skills/yoji-ledger/SKILL.md">下载 SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-health</code></td>
      <td>可持续运动配速、自由运动记录规范、用 7 日均值平滑体重波动，以及低阻力习惯养成辅导。</td>
      <td><a href="/docs/~skills/yoji-health/SKILL.md">下载 SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-study</code></td>
      <td>刻意练习与费曼输出法记录学习，将零散学习日志转化为复述自测题与阶段里程碑规划。</td>
      <td><a href="/docs/~skills/yoji-study/SKILL.md">下载 SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-review</code></td>
      <td>联动 <code>life_overview</code> + <code>ledger_*</code> + <code>notes_*</code>，一键生成客观数据驱动的个人周/月复盘并沉淀到笔记书架。</td>
      <td><a href="/docs/~skills/yoji-review/SKILL.md">下载 SKILL.md</a></td>
    </tr>
  </tbody>
</table>

### 命令行一键安装

习惯终端的用户，可以直接用 `curl` 拉取并解压到对应 AI 工具的 skills 目录：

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

{% hint style="info" %}
**实时流式写作体验**：当你在网页端打开一本书时，客户端会自动建立 SSE 实时通道。AI 通过 `notes_save_page_draft` 或 `notes_append_page_draft` 写入内容时，页面无需刷新即可实时看到 AI 以打字机方式逐字写入，也可随时一键跳过动画。

**安全边界**：所有写入工具均遵循「最小权限」与「可追溯」原则。例如 `notes_*` 默认只写草稿，只有当你明确要求提交到 Git 或发布链接时，AI 才会调用 `notes_commit_drafts` / `notes_publish_share`。你也可以随时在 MCP 面板一键吊销任意令牌。
{% endhint %}

## 4. 将已发布文档直接作为 AI 知识库

每一本通过小有纪发布的公开文档（系统文档站 `/docs/` 及任意无密码公开分享站 `/s/<token>/`）都原生内置了面向 AI 与 Agent 的标准知识库接口，也可在公开阅读页右上角的 **「AI 知识库」** 菜单一键复制使用：

| 入口 | 地址示例 | 适用场景 |
|---|---|---|
| **`llms.txt` 索引** | `/docs/llms.txt` · `/s/<token>/llms.txt` | 标准 AI 文档索引（支持 `?lang=en` 切换语言），适合 Cursor `@Docs`、Claude、Perplexity 抓取 |
| **`llms-full.txt` 全文** | `/docs/llms-full.txt` · `/s/<token>/llms-full.txt` | 按目录顺序拼接的整书纯 Markdown 全文，一个链接直接喂给 NotebookLM、ChatGPT / Claude Projects 或 Dify |
| **单页纯 Markdown** | 任意页面 URL 后加 `.md`（或请求头 `Accept: text/markdown`） | 直接返回无 HTML 噪音的干净 Markdown 原文，大幅节省上下文 Token |
| **免登录只读 MCP** | `POST /docs/mcp` · `POST /s/<token>/mcp` | 零鉴权只读知识库 MCP（内置 `get_tree`、`search`、`read_page`），直接填进 `mcp.json` 即可让任意 AI 客户端在线检索并翻阅整本书 |

{% code title="将公开书籍接入为只读知识库 MCP" %}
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
