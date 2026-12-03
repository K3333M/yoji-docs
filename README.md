---
title: 小有纪是什么
description: 每天一点，小有所成。认识小有纪（Yoji）——轻量、克制、可私有化部署的个人成长与生活记录平台。
icon: book
tags:
  - Yoji
  - 个人成长
  - 私有化部署
  - MCP
---

# 小有纪（Yoji）

> 每天一点，小有所成。 / Little steps, lasting growth.

**小有纪（Yoji）** 是一个轻量、克制、可私有化部署的**个人成长与生活记录平台**，原生支持 **网页版（桌面宽屏 + 移动 PWA）** 与 **微信小程序**。

它把日常高频却常常分散在多个 App 里的记录——**习惯打卡、运动与体重、专注学习、智能记账与共享分账、纪念日、下班倒计时、约定小组、多人计分板，以及基于真实 Git 仓库的知识库与公开文档站**——统一在「应用 + 小组件 + 宿主」运行时中，让你<mark>免登录即可离线使用，登录或自建即可多端加密同步、多人协作并与 AI 助手深度联动</mark>。

{% hint style="info" %}
你正在阅读的这份官方文档，本身就是通过小有纪 **笔记模块** 编写、与 Git 仓库双向同步并由内置 SSR 引擎直接发布的公开文档站。
{% endhint %}

## 核心能力一览

<table data-view="cards">
  <thead>
    <tr>
      <th>板块</th>
      <th>能为你做什么</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><strong>日常记录与成长</strong></td>
      <td>习惯、运动（含自由运动）、体重、学习计时、纪念日、下班倒计时、约定小组与多人计分板；成长页以互动小树、8 阶段路线与 20 枚里程碑温和呈现你的坚持。</td>
    </tr>
    <tr>
      <td><strong>智能记账与分账</strong></td>
      <td>计算器键盘速记、一句话解析、截图 OCR + LLM 批量识别（支持离线模型）与公众号记账；覆盖多账本、账户转账、预算、周期账与多人共享分账。</td>
    </tr>
    <tr>
      <td><strong>Git 知识库与文档站</strong></td>
      <td>双向对接 GitHub（App 一键授权）、GitLab、Gitea / Forgejo、Gitee 与通用 Git；支持安全草稿、GitBook 富内容块、<code>LANGS.md</code> 多语言与极速 SSR 公开分享。</td>
    </tr>
    <tr>
      <td><strong>AI 助手与统一 MCP</strong></td>
      <td>单一 Remote MCP 端点（<code>POST /mcp</code>）贯通笔记、记账与健康生活记录，按应用细粒度授权，配套 5 套官方方法论 Skill。</td>
    </tr>
  </tbody>
</table>

## 怎么开始用？

{% tabs %}
{% tab title="日常使用者（0 门槛）" %}
1. 打开网页版直接点击「进入应用」，免登录即可本地记录。
2. 在 **「应用」** 中按需启用关心的模块，点击首页 **「编辑首页」** 自由编排小组件与「今日小事」。
3. 需要多端同步或协作时，支持账号密码、第三方 OAuth / 多自定义 OIDC、微信扫码登录，也支持不注册账号直接绑定自己的 **WebDAV / S3（BYOS）** 端到端加密同步。
{% endtab %}
{% tab title="AI 助手联动（MCP）" %}
1. 在网页版 **「笔记 → MCP 接入」** 创建带读写权限与模块范围的个人访问令牌（`yjn_...`）。
2. 将 `https://<你的域名>/mcp` 接入 Claude、Cursor、Antigravity、Windsurf 等客户端。
3. 直接在本站下载 **[全部 5 套官方 Skill 打包（`yoji-skills.zip`）](/docs/~skills/yoji-skills.zip)**（或前往 [AI 助手与统一 MCP](guides/ai-mcp.md) 按需单独下载），让 AI 按方法论协同记账、写书翻译与生成周/月复盘。
{% endtab %}
{% tab title="私有化部署（3 分钟）" %}
1. 任意支持 Docker Compose v2 的 1C1G VPS 或家庭 NAS 均可流畅运行。
2. 克隆仓库并在 `.env` 中仅填写 **3 个必填项**（`POSTGRES_PASSWORD`、`JWT_SECRET`、`PUBLIC_URL`），执行 `docker compose up -d`。
3. 浏览器打开 `/admin/` 初始化首个管理员，在 **「第三方集成」** 与 **「站点配置」** 中在线热配置。
{% endtab %}
{% tab title="开发者（扩展模块）" %}
- **零代码热上架**：在后台提交声明式 JSON，无需重新编译客户端即可动态下发新记录应用。
- **内置模块开发**：在 `src/modules/<id>/` 按标准清单新增应用，`pnpm gen` 自动生成路由与注册表，`pnpm ci:check` 一键校验架构边界与包体积。
{% endtab %}
{% endtabs %}

## 平台整体架构

```mermaid
flowchart LR
    U["用户终端<br/>网页版（桌面 / PWA） · 微信小程序"] --> H["小有纪宿主运行时<br/>首页小组件 · 离线分片存储 · 同步队列"]
    H --> M1["日常记录与成长<br/>习惯 · 运动 · 体重 · 学习 · 纪念日 · 计分 · 小组"]
    H --> M2["智能记账<br/>多账本 · AI 识别 · 共享分账 · 公众号"]
    H --> M3["Git 知识库<br/>安全草稿 · LANGS.md · 公开文档站"]
    H -->|HTTPS 增量同步| API["Go All-in-One 后端<br/>API · /admin · /s 公开站"]
    H -->|E2EE AES-256-GCM| BYOS["自有云盘<br/>WebDAV / S3"]
    AI["AI 助手<br/>Claude / Cursor / Antigravity"] -->|Streamable HTTP| MCP["统一 Remote MCP<br/>POST /mcp"]
    MCP --> API
    API --> DB["PostgreSQL 16"]
    API <--> GIT["Git 平台<br/>GitHub / Gitea / GitLab / Gitee"]
```

## 文档导览

- **认识小有纪**：继续阅读 [设计理念与优势](philosophy.md)，了解「轻芽系」设计原则与差异化优势。
- **能做什么**：按需浏览 [日常记录与成长](features/daily-apps.md)、[智能记账与分账](features/ledger.md)、[Git 知识库与文档站](features/notes.md) 与 [AI 助手与统一 MCP](guides/ai-mcp.md)。
- **怎么用**：查看 [三分钟快速上手](quickstart.md) 与 [数据同步与隐私自主](features/sync-privacy.md)。
- **自建与扩展**：参阅 [私有化部署与运维](guides/self-host.md) 与 [应用架构与模块开发](guides/module-dev.md)。

{% content-ref url="philosophy.md" %}
[设计理念与优势](philosophy.md)
{% endcontent-ref %}
