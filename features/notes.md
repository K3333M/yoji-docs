---
title: Git 知识库与多语言文档站
description: 基于真实 Git 仓库的 GitBook 风格写作、草稿三方合并、多语言 LANGS.md 与公开文档站发布指南。
icon: feather
---

# Git 知识库与多语言文档站

小有纪的 **笔记（Notes）** 是专为网页端打造的 Git 原生知识库与文档出版模块。你的每一本书都是真实存在于自己 Git 仓库里的标准 Markdown 目录——**没有私有锁定格式，随时可 `git clone` 带走**。

> 你正在阅读的这份小有纪官方文档，正是通过小有纪笔记模块编写、同步并直接发布的公开文档站。

## 1. 支持的 Git 平台与工作区模型

- **多平台接入**：支持 **GitHub（GitHub App 一键授权，支持自动新建仓库与 Webhook 实时同步）**、**GitLab**、**自建 Gitea / Forgejo**、**Gitee** 以及任意 **通用 HTTPS Git 仓库**。
- **工作区与书**：
  - **独立仓库成书**：整座仓库本身即是一本书（如 `yoji-docs`），根目录放置 `README.md` 与 `SUMMARY.md`。
  - **单仓多书工作区**：在一个仓库内按子目录维护多本书，随时可一键新建书籍或将书迁移到独立仓库。

## 2. 写作、草稿与防冲突机制

- **安全草稿层**：网页端编辑或 AI 助手写入的所有改动都默认保存在云端草稿（`note_drafts`），**不会静默污染 Git 提交历史**。你可以反复预览排版、查看 Diff，确认满意后一次原子提交到远端分支。
- **三方合并与冲突保护**：如果远端仓库在编辑期间有了新提交，提交时会检测 `blobSha` 冲突并提示对比，防止误覆盖他人或本地终端的改动。
- **图片与附件**：支持粘贴/拖拽上传图片至 `.gitbook/assets/`，提交时随 Markdown 一起原子推送到 Git 仓库。

## 3. GitBook 富内容语法

除了完整 CommonMark / GFM、代码高亮、Mermaid 流程图与 LaTeX 数学公式外，笔记渲染引擎原生支持 GitBook 风格的克制富内容块：

| 语法 | 典型用途 |
|---|---|
| `{% hint style="info\|success\|warning\|danger" %}` | 提示前提、避坑警告与关键结论 |
| `{% tabs sync="..." %}` / `{% tab title="..." %}` | 多系统/多工具并列对照，支持跨块联动 |
| `{% stepper %}` / `{% updates %}` | 分步操作教程与左日期/右富文本时间轴 |
| `{% code title="..." lineNumbers="true" highlight="2,5-7" %}` | 带文件名、行号与行高亮的代码块 |
| `{% columns %}` / `<table data-view="cards\|metrics">` | 多栏对比、导航卡片网格与 KPI 关键指标卡 |
| `{% spoiler %}` / `<figure><img data-spoiler="true">` | 图片与文字默认马赛克遮挡，点击才显示真实内容 |
| `{% gallery %}` / `{% compare %}` / `{% toc %}` | 多图画廊、图片前后对比滑块与页内自动目录 |
| `{% embed %}` / `{% file %}` / `{% content-ref %}` | 视频与富书签、本地音视频就地播放、页面引用卡 |
| `<mark>` / `<span data-badge>` / `<kbd>` / `<span data-spoiler>` | 多色高亮与字体色、状态徽章、按键与行内马赛克 |

{% content-ref url="notes-syntax.md" %}
[查看交互式演示：笔记语法与样式块演示](notes-syntax.md)
{% endcontent-ref %}

## 4. 多语言文档站（`LANGS.md`）

小有纪完整兼容 GitBook 的 `LANGS.md` 规范，一套仓库即可维护多语言文档：

- **双目录模式**：
  - **无损「根 + 子目录」模式**：主语言保留在仓库根目录（如 `README.md`、`quickstart.md`），译文放在语言子目录（如 `en/README.md`），已有单语书升级零破坏、外链不失效。
  - **纯子目录模式**：各语言均独立成目录（`zh/`、`en/`、`ja/`）。
- **页面级一键建译文**：在侧栏目录右键任意页面即可「新建多语言版本」，支持搜索内置语言或自定义语言代码与显示名。
- **自动语言切换与 SEO**：公开文档站顶栏自动呈现语言切换器，切换时无缝跳转到目标语言的镜像页面，并自动输出标准 `<link rel="alternate" hreflang="...">` 标签。

## 5. 公开文档站发布与访问统计

在任意书籍点击 **「公开分享」**：

- 支持分享 **整本书** 或 **单页**，可选「持续跟随最新提交（`latest`）」或「锁定当前提交快照」。
- 支持设置访问密码、过期时间、限定公开的语言范围，并在书架查看公开访问量与独立访客趋势。
- 公开页由后端直接服务端渲染（SSR），首屏极速响应，并内置全文搜索、目录导航、上一页/下一页卡片与 OpenGraph 元数据。

{% content-ref url="journal.md" %}
[下一步：图文手帐（Journal）](journal.md)
{% endcontent-ref %}
