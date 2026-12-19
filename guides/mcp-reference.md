---
title: MCP 工具与资源参考
description: 小有纪统一 Remote MCP（POST /mcp）完整 API 参考：内置云端指南、笔记（45）、手帐（12）、记账（9）、健康与生活（15）工具矩阵，以及内置 Prompts 与 Resources。
icon: terminal
---

# MCP 工具与资源参考

本文档列出 `POST /mcp` 暴露的全部工具、内置工作流 Prompts 与原生 Resources。实际连接时，服务端会根据当前授权的权限档位、模块范围与书籍白名单自动裁剪可见工具列表。

## 1. 平台内置云端指南（1 个）

| 工具 | 权限 | 说明 |
|---|---|---|
| `yoji_get_guide` | `read` | 按需拉取服务端最新官方方法论与语法速查（`notes` / `ledger` / `health` / `study` / `review`），自动按授权模块裁剪 |

## 2. 笔记模块（`notes_*`，45 个）

| 工具 | 权限 | 说明 |
|---|---|---|
| `notes_list_books` / `notes_list_workspaces` | `read` | 列出书架上的书籍与可写 Git 工作区 |
| `notes_get_book_tree` / `notes_search_notes` | `read` | 获取 `SUMMARY.md` 目录、多语言配置、`AGENTS.md` 与全书搜索；支持 `query` / `pathPrefix` / `compact` 与 `titleOnly` |
| `notes_read_page` / `notes_batch_read_pages` / `notes_read_section` | `read` | 读取单页、批量读最多 20 页或按标题读取小节；支持 `mode="raw\|clean\|outline"` 与行范围切片 |
| `notes_read_asset` | `read` | 读取 `.gitbook/assets/*`：文本类返回原文，位图返回 MCP 多模态图块 |
| `notes_get_backlinks` / `notes_check_links` / `notes_lint_book` | `read` | 反向链接查询、断链与孤儿页巡检，以及语法块/标题/滞后译文全面体检 |
| `notes_list_drafts` / `notes_list_untranslated_pages` / `notes_list_shares` / `notes_list_asset_locks` | `read` | 查看未提交草稿、缺译或滞后译文、公开分享与附件密码锁清单 |
| `notes_get_history` / `notes_read_page_at` / `notes_get_share_stats` / `notes_get_analytics` | `read` | 查看 Git 历史提交、指定版本原文、分享趋势与阅读分析 |
| `notes_patch_page_draft` | `draft` | **推荐编辑工具**：精确片段替换、按标题替换与 frontmatter 局部更新，支持 `expectedHash` 乐观锁与 `changeNote` |
| `notes_save_page_draft` / `notes_append_page_draft` / `notes_update_summary_draft` / `notes_move_page_draft` / `notes_delete_page_draft` / `notes_discard_draft` | `draft` | 新建/重写页面草稿、文末追加、更新 `SUMMARY.md`、移动/删除或撤销草稿 |
| `notes_list_comments` / `notes_add_comment` / `notes_resolve_comment` | `read` / `draft` | 页内 AI 批注闭环：读取段落批注指令，改稿后标记已解决 |
| `notes_upload_asset` / `notes_create_upload_url` | `draft` | 小文件直接上传，或为本地大文件（PDF/视频/大图）签发 10 分钟一次性直传上传券 |
| `notes_translate_page_draft` / `notes_configure_book_langs` | `draft` / `write` | 生成镜像译文草稿、无损配置 `LANGS.md` |
| `notes_create_book` / `notes_sync_book` / `notes_rename_book` / `notes_move_book` / `notes_delete_book` | `write` | 创建书籍、同步远端、重命名（保持分享不断链）、跨工作区迁移或删除 |
| `notes_lock_asset` / `notes_unlock_asset` | `write` | 为附件设置或移除下载密码锁（服务端哈希存库，不写入 Git） |
| `notes_commit_drafts` / `notes_publish_share` / `notes_update_share` / `notes_revoke_share` / `notes_clone_share` | `write` | 原子提交草稿到 Git；管理分享（含独立 `downloadable` 与 `allowClone` 开关）；转存他人允许复制的分享 |

## 3. 手帐模块（`journal_*`，12 个）

| 工具 | 权限 | 说明 |
|---|---|---|
| `journal_list_books` / `journal_list_entries` | `read` | 列出手帐本并按手帐本或时间范围筛选条目 |
| `journal_search` / `journal_on_this_day` | `read` | 全文搜索手帐内容，或查询「那年今日」历年记录 |
| `journal_stats` / `journal_summary` | `read` | 汇总书写频率、字数、心情分布与周期手帐摘要 |
| `journal_add_entry` / `journal_update_entry` | `write` | 创建或编辑手帐条目（含日期、心情、天气、标签与正文） |
| `journal_search_photos` / `journal_attach_photos` | `read` / `write` | 检索手帐照片库并将照片关联至指定手帐条目 |
| `journal_add_photo` / `journal_create_photo_upload_url` | `write` | 上传照片或签发一次性大尺寸照片直传上传券 |

## 4. 记账模块（`ledger_*`，9 个）

| 工具 | 权限 | 说明 |
|---|---|---|
| `ledger_list_books` / `ledger_list_categories` | `read` | 列出个人/共享账本与支出/收入分类 |
| `ledger_list_bills` | `read` | 按时间、账本、分类、收支方向与关键词查询明细 |
| `ledger_summary` / `ledger_trend` | `read` | 汇总收支结余、分类排行、月度预算超支预警、账户余额与多月趋势 |
| `ledger_add_bill` / `ledger_batch_add_bills` | `write` | 单笔或批量（最多 50 笔）记账，支持共享账本 |
| `ledger_update_bill` / `ledger_delete_bill` | `write` | 修改已有账单或按 ID 删除账单（采用 LWW 墓碑安全同步） |

## 5. 健康、习惯、学习与跨应用复盘（`life_*`，15 个）

| 工具 | 权限 | 说明 |
|---|---|---|
| `life_list_items` / `life_create_item` | `read` / `write` | 列出运动/体重/习惯/学习/纪念日条目，或新建习惯/学习条目 |
| `life_log_workout` / `life_workout_stats` | `write` / `read` | 记录运动（含自由运动）并统计周期训练量 |
| `life_log_weight` / `life_weight_trend` | `write` / `read` | 记录体重（kg）并查询趋势、极值与均值 |
| `life_habit_checkin` / `life_habit_summary` | `write` / `read` | 习惯打卡与周期完成统计 |
| `life_log_study` / `life_study_summary` | `write` / `read` | 记录学习时长与要点笔记，汇总学习投入 |
| `life_list_anniversaries` / `life_add_anniversary` | `read` / `write` | 查看或创建阳历/农历纪念日与倒数日 |
| `life_list_logs` / `life_delete_log` | `read` / `write` | 查询最近原始打卡明细或删除误记日志 |
| `life_overview` | `read` | **跨应用聚合复盘**：单次调用返回指定区间的收支、运动、体重、习惯、学习与纪念日总览 |

## 6. 内置 Prompts 与原生 Resources

- **5 个内置工作流 Prompts**：`notes_organize_book`（整理目录）、`notes_process_comments`（批量处理批注）、`notes_lint_and_fix`（体检并修复）、`notes_translate_book`（整书增量翻译）、`notes_review_with_agents`（对照 `AGENTS.md` 审阅全书）。
- **6 类原生 Resources**：`yoji://guides/{topic}`、`yoji://notes/books`、`yoji://notes/{spaceId}/summary`、`yoji://notes/{spaceId}/agents`、`yoji://notes/{spaceId}/comments`、`yoji://notes/{spaceId}/page/{path}`、`yoji://notes/{spaceId}/asset/{path}`。

{% content-ref url="ai-knowledge-skills.md" %}
[下一步：公开知识库与官方 Skills](ai-knowledge-skills.md)
{% endcontent-ref %}
