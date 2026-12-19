---
title: AI 助手与统一 MCP 接入
description: 通过小有纪统一 Remote MCP（POST /mcp，支持 OAuth 2.1 + PKCE 与细粒度令牌）、70+ 全应用工具（笔记、手帐、记账、健康生活）与云端活指南，让 Claude、Cursor、Antigravity 等助手无缝协同。
icon: spark
---

# AI 助手与统一 MCP 接入

小有纪内置了 **平台级统一 Remote MCP 服务**（基于 Streamable HTTP / JSON-RPC 2.0，兼容 **OAuth 2.1 + PKCE** 与个人访问令牌），通过单一端点 `https://<你的小有纪域名>/mcp` 向主流 AI 客户端开放 **笔记、手帐、记账、健康与生活记录** 70+ 项工具，无需在本地安装或运行任何 MCP 进程。

{% hint style="success" %}
**只接 MCP 即可开箱即用，无需强制下载本地 Skill**：服务端现已内置云端实时指南工具 `yoji_get_guide(topic)` 与原生资源 `yoji://guides/{topic}`。AI 平时保持极低上下文占用，真正需要写笔记、排版富内容语法、审账单或做复盘时会自动按需拉取服务端最新版指南，彻底告别手动下载和版本过期。
{% endhint %}

## 1. 两分钟完成接入

{% stepper %}
{% step %}
### 方式 A：OAuth 2.1 一键登录（支持动态客户端注册的 AI 客户端推荐）

在支持 Remote MCP OAuth 2.1 的客户端（如 Claude、Cursor、Antigravity 等）中直接填入服务地址 `https://<你的小有纪域名>/mcp`，客户端会自动发现 `/.well-known/oauth-protected-resource` 与授权端点，弹出小有纪授权页勾选权限范围后即可完成接入，**无需手动复制令牌**。

### 方式 B：创建个人访问令牌（PAT）

打开小有纪，进入 **笔记 → MCP 接入**（或在顶部工具栏点击 MCP 图标）：

1. 为令牌命名（例如 `Cursor 日常助手`、`AI 审阅写手` 或 `Claude 复盘专用`）。
2. 选择三档细粒度权限：
   - **只读（`read`）**：仅允许查询、检索、巡检与统计复盘；
   - **仅写草稿（`draft`）**：可改草稿、上传资源、处理页内批注，**但严格禁止提交 Git、删书或改动公开分享**，最适合放手让 AI 改稿后由你逐块审阅；
   - **完全读写（`write`）**：允许提交 Git、发布分享、写手帐、记账、打卡与管理书籍。
3. 按需勾选授权的应用模块（**全部应用 `*`** 或 **笔记 `notes`** / **手帐 `journal`** / **记账 `ledger`** / **健康与生活 `life`** 任意组合），并可为笔记模块进一步勾选 **书籍空间白名单（`spaceIds`）**，把 AI 限制在指定几本书内。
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
### 开始协作（云端活指南自动按需生效）

配置完成后直接对话即可——连接握手时服务端会下发轻量导航地图与 `yoji_get_guide` 指针，AI 在写稿、排版、审账或复盘前会自动从服务端拉取最新版方法论与富内容语法速查。

如果你希望在**未提及“小有纪 / Yoji”**时也能隐式自动触发，或在离线/弱客户端环境做兜底，仍可在下方按需下载可选的本地 `SKILL.md`。
{% endstep %}
{% endstepper %}

## 2. 统一 MCP 工具全景

所有工具按应用加统一前缀，令牌未授权的模块、权限或书籍空间会自动裁剪并拦截：

### 平台内置云端指南（1 个）

| 工具 | 权限 | 用途 |
|---|---|---|
| `yoji_get_guide` | 只读 | 按需拉取服务端最新官方方法论与富内容语法速查（`notes` / `ledger` / `health` / `study` / `review`），自动按令牌授权模块裁剪，免下载本地 Skill |

### 笔记模块（`notes_*`，45 个）

| 工具 | 权限 | 用途 |
|---|---|---|
| `notes_list_books` / `notes_list_workspaces` | 只读 | 列出书架上的全部书籍与可写 Git 工作区 |
| `notes_get_book_tree` / `notes_search_notes` | 只读 | 获取目录（`SUMMARY.md`）、多语言配置、`AGENTS.md` 与全书搜索；大书定位章节支持 `query` / `pathPrefix` / `compact`（默认隐藏资源列表避免刷屏）及 `search(titleOnly=true)` |
| `notes_read_page` / `notes_batch_read_pages` / `notes_read_section` | 只读 | 读取单页、批量扫多页（最多 20 页）或按标题精读小节；支持 `mode="raw\|clean\|outline"`、`startLine`/`endLine` 行切片，纯阅读零排版干扰 |
| `notes_read_asset` | 只读 | 读取 `.gitbook/assets/*` 资源：SVG/CSV/JSON/TXT 返回原文，位图图片直接返回 MCP 多模态图块供模型看图 |
| `notes_get_backlinks` / `notes_check_links` / `notes_lint_book` | 只读 | 反向链接图谱查询、断链与孤儿页巡检，以及全书语法块/缺标题/滞后译文全面体检 |
| `notes_list_drafts` / `notes_list_untranslated_pages` / `notes_list_shares` / `notes_list_asset_locks` | 只读 | 查看未提交草稿与来源、多语言缺译及滞后页、分享链接清单、附件下载密码锁清单 |
| `notes_get_history` / `notes_read_page_at` / `notes_get_share_stats` / `notes_get_analytics` | 只读 | 查看提交历史、历史版本原文、单条分享趋势，以及全站/单书浏览分析与环比对比 |
| `notes_patch_page_draft` | 草稿 | **推荐编辑方式**：精确片段替换、按标题小节替换、局部修改 frontmatter，支持 `expectedHash` 乐观锁与 `changeNote` 供网页端逐块 Accept/Reject 审阅 |
| `notes_save_page_draft` / `notes_append_page_draft` / `notes_update_summary_draft` / `notes_move_page_draft` / `notes_delete_page_draft` / `notes_discard_draft` | 草稿 | 新建或整页改写、文末追加、维护 `SUMMARY.md`、移动/删除页面草稿或撤销草稿 |
| `notes_list_comments` / `notes_add_comment` / `notes_resolve_comment` | 只读 / 草稿 | **页内 AI 批注双向闭环**：读取作者在段落旁留下的批注指令，改完草稿后一键标记已解决 |
| `notes_upload_asset` / `notes_create_upload_url` | 草稿 | 小文件支持 Base64 / `sourceUrl` 上传；**本地大文件（PDF/视频/大图）可签发 10 分钟一次性直传上传券**（终端 `curl` 二进制直传或浏览器拖拽页，零上下文膨胀）；均支持 `overwrite: true` 原地覆盖与上传即上锁 |
| `notes_translate_page_draft` / `notes_configure_book_langs` | 草稿 / 读写 | 单页一键生成镜像译文草稿、无损开启或调整 `LANGS.md` |
| `notes_create_book` / `notes_sync_book` / `notes_rename_book` / `notes_move_book` / `notes_delete_book` | 读写 | 新建书籍、同步远端、一步重命名书名与 Git 目录（分享不断链）、跨工作区迁移或删除 |
| `notes_lock_asset` / `notes_unlock_asset` | 读写 | 为指定附件单独设置或移除下载密码锁（密码仅服务端哈希存库，不进 Git） |
| `notes_commit_drafts` / `notes_publish_share` / `notes_update_share` / `notes_revoke_share` / `notes_clone_share` | 读写 | 将审阅后的草稿原子提交到 Git；发布/更新/轮换/撤销分享（支持独立 `downloadable` 与 `allowClone` 开关）；一键将他人允许转存的分享复制到自己笔记库 |

### 记账模块（`ledger_*`，9 个）

| 工具 | 权限 | 用途 |
|---|---|---|
| `ledger_list_books` / `ledger_list_categories` | 只读 | 列出个人与共享账本，以及内置支出/收入分类列表 |
| `ledger_list_bills` | 只读 | 按时间段、账本、分类、收支方向与关键词查询明细 |
| `ledger_summary` / `ledger_trend` | 只读 | 汇总收支总额、净结余、分类排行、大额 Top，**自动附带已配置的月度预算剩余/超支预警与各账户实时余额**，以及近数月收支趋势 |
| `ledger_add_bill` / `ledger_batch_add_bills` | 读写 | 单笔或批量（最多 50 笔）记录支出/收入（支持中文分类名与共享账本） |
| `ledger_update_bill` / `ledger_delete_bill` | 读写 | 修改已有账单或按 ID 删除误记账单（个人账本采用 LWW 墓碑安全同步） |

### 健康、习惯、学习与跨应用复盘（`life_*`，15 个）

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

### 手帐模块（`journal_*`，12 个）

| 工具 | 权限 | 用途 |
|---|---|---|
| `journal_list_books` / `journal_list_entries` | 只读 | 列出手帐本与按时间/手帐本筛选手帐条目 |
| `journal_search` / `journal_on_this_day` | 只读 | 全文搜索手帐内容，或回顾「那年今日」的历年记录 |
| `journal_stats` / `journal_summary` | 只读 | 汇总区间书写频率、字数、心情分布与手帐摘要，方便与周/月/年复盘联动 |
| `journal_add_entry` / `journal_update_entry` | 读写 | 新建或修改手帐条目（支持日期、心情、天气、标签与正文） |
| `journal_search_photos` / `journal_attach_photos` | 只读 / 读写 | 检索手帐照片库并将指定照片关联到对应手帐页 |
| `journal_add_photo` / `journal_create_photo_upload_url` | 读写 | 直接上传照片，或签发一次性大尺寸照片直传上传券（零上下文膨胀） |

### 内置 MCP Prompts 与原生 Resources

支持 MCP Prompts 与 Resources 的客户端（如 Claude Code、Cursor、Antigravity）可直接使用斜杠工作流与 `@` 上下文挂载：

- **5 个内置写作工作流（Prompts）**：`notes_organize_book`（整理目录）、`notes_process_comments`（批量处理页内批注）、`notes_lint_and_fix`（体检并修复）、`notes_translate_book`（整书增量翻译）、`notes_review_with_agents`（对照 `AGENTS.md` 审阅全书）。
- **6 类原生资源（Resources）**：`yoji://guides/{topic}`（云端实时指南）、`yoji://notes/books`、`yoji://notes/{spaceId}/summary`、`yoji://notes/{spaceId}/agents`、`yoji://notes/{spaceId}/comments`、`yoji://notes/{spaceId}/page/{path}` 与 `yoji://notes/{spaceId}/asset/{path}`。

{% hint style="info" %}
**实时流式写作与逐块审阅**：打开网页端书籍工作区时会自动建立 SSE 实时通道。AI 写入或局部修改草稿时，页面无需刷新即可实时看到变更；审阅面板会对 AI 改动提供清晰的来源标注与**逐块 Accept / Reject**，确认无误后再提交到 Git。

**安全边界**：所有工具均附带 `ToolAnnotations`（只读/危险操作标注）。建议日常给 AI 签发 `draft` 仅草稿权限 + 指定书籍白名单，彻底杜绝误提交或越权改写。
{% endhint %}

## 3. 可选离线 Skill（免装也可用）

接入 `/mcp` 已自带最新云端指南（`yoji_get_guide`）。以下 5 套离线 `SKILL.md` 为**可选项**，适合希望在对话里未提及“小有纪”时也能自动触发、或离线查看方法论的用户：

- **[打包下载全部 5 套 Skill（`yoji-skills.zip`）](/docs/~skills/yoji-skills.zip)**（服务端实时生成，自动写入当前站点 `/mcp` 地址）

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
      <td>信息架构拆书、去水重构、多语言地道意译、GitBook 富内容克制排版、大文件直传与降噪查章。</td>
      <td><a href="/docs/~skills/yoji-notes/SKILL.md">下载 SKILL.md</a></td>
    </tr>
    <tr>
      <td><code>yoji-ledger</code></td>
      <td>高频生活消费准确归类、预算与账户余额监控、异常大额与订阅审计、多人共享账本对账。</td>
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

### 命令行一键安装（可选）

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

## 4. 将已发布文档直接作为 AI 知识库

每一本通过小有纪发布的文档（系统文档站 `/docs/` 及任意公开/加密分享站 `/s/<token>/`）都原生内置了面向 AI 与 Agent 的标准知识库接口，可在阅读页右上角的 **「AI 知识库」** 菜单一键复制使用：

| 入口 | 地址示例 | 适用场景 |
|---|---|---|
| **`llms.txt` 索引** | `/docs/llms.txt` · `/s/<token>/llms.txt` | 标准 AI 文档索引（支持 `?lang=en` 切换语言），适合 Cursor `@Docs`、Claude、Perplexity 抓取 |
| **`llms-full.txt` 全文** | `/docs/llms-full.txt` · `/s/<token>/llms-full.txt` | 按目录顺序拼接的整书纯 Markdown 全文，一个链接直接喂给 NotebookLM、ChatGPT / Claude Projects 或 Dify |
| **单页纯 Markdown** | 任意页面 URL 后加 `.md`（或请求头 `Accept: text/markdown`） | 直接返回无 HTML 噪音的干净 Markdown 原文，大幅节省上下文 Token |
| **只读知识库 MCP** | `POST /docs/mcp` · `POST /s/<token>/mcp` | 7 个只读工具：`get_tree`（支持 `query`/`pathPrefix` 筛选）、`search`（支持 `titleOnly`）、`read_page`（支持 `mode=clean\|outline` 与行切片）、`read_asset`（看公开 SVG/截图，严格拦截加密锁附件）、`get_outline`、`read_section`、`get_backlinks`；加密分享在浏览器解锁后也可一键复制带只读令牌的配置 |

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
