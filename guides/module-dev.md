---
title: 应用商店扩展与模块开发
description: 了解小有纪的「应用 + 小组件 + 宿主」运行时架构、应用商店声明式 JSON 热上架、内置模块开发与全端 Tauri v2 编译发布流水线。
icon: terminal
---

# 应用商店扩展与模块开发

小有纪在工程上是一个**模块化记录运行时**：宿主只提供条目、记录、计划、目标、统计、表单、本地分片存储与多端同步；具体记录方式由一个个完全隔离的应用模块提供。

## 1. 四条核心架构边界

为了确保长期迭代不腐化，以下四条边界由 `scripts/check-boundaries.mjs` 在 CI 中自动强制检查：

1. **宿主不感知具体应用**：宿主代码里不允许出现 `moduleId === 'ledger'` 之类的硬编码分支，特殊行为一律通过模块 `manifest` 声明。
2. **数据只经 `ModuleContext` 流动**：模块之间禁止互相 `import`，只能通过 `@/engine/runtime/sdk`、`@/engine/runtime/sdk-ui` 与 `@/ui/*` 纯设计原语访问宿主；跨模块数据共享仅通过公开读数指标（如 `ctx.metrics('weight')`）。
3. **首页不自动注入新应用数据**：首页布局与「今日小事」追踪均由用户主动选择。
4. **移除展示 ≠ 删除数据**：从首页移出小组件或取消追踪，永不触碰模块业务数据。

### 前端 8 层语义目录

`src/` 严格划分为 8 个职责清晰的顶层目录，由 `scripts/check-boundaries.mjs` 自动拦截跨层反向依赖：

```text
apps/tauri/     # Tauri v2 全端原生壳（macOS / Windows / Linux / Android / iOS）
releases/       # 标准化发版产物归档（按 v<ver>/ 自动生成 SHA256SUMS.txt & manifest.json）
src/
├── ui/         # 纯展示设计原语与样式令牌（不依赖业务、Store 或平台）
├── host/       # 宿主外壳、宽屏布局与通用业务容器
├── engine/     # 核心运行时 SDK、领域逻辑、状态存储（含统一 Vault 适配器）与同步引擎
├── platform/   # 跨端适配层（Web H5 / Tauri v2 原生桥接 / 微信小程序）
├── modules/    # 完全隔离的功能模块（笔记、手帐、记账、习惯、运动等）
├── pages/      # 主包 Tab 页面
├── subpages/   # 独立分包二级页面
└── static/     # 静态资源
```

## 2. 无需发版：声明式远程模块（JSON 热上架）

如果你只需要新增一种记录类应用（如读书打卡、喝水、冥想、英语打卡），甚至**不用写一行代码或重新编译客户端**——在管理后台「应用 → 模块配置」提交一份纯声明 JSON 即可即时下发到网页版与微信小程序：

{% code title="reading-module.json" lineNumbers="true" %}
```json
{
  "id": "reading",
  "apiVersion": 1,
  "version": "1.0.0",
  "name": "读书",
  "icon": "reading:open",
  "description": "每天读一点，记录页数与灵感",
  "category": "learning",
  "mode": "form",
  "defaultEnabled": false,
  "templates": [
    {
      "id": "daily",
      "name": "每天读书",
      "icon": "reading:open",
      "schedule": { "kind": "daily" },
      "recordFields": [
        { "key": "pages", "label": "页数", "type": "number", "unit": "页", "min": 0 },
        { "key": "book", "label": "书名", "type": "text" }
      ],
      "goal": { "agg": "sum", "field": "pages", "target": 10 }
    }
  ],
  "icons": {
    "open": "<path d=\"M2 4h6a4 4 0 0 1 4 4v13a3 3 0 0 0-3-3H2z\"/>"
  },
  "autoItems": ["daily"]
}
```
{% endcode %}

- **支持能力**：自定义模板、动态表单（含 `group` 子表）、日/周/周期目标、读数型 `metric`、安全白名单 SVG 图标与后台开关配置。
- **内置模块补丁（`patch: true`）**：无需发版即可为已有内置模块微调模板字段、选项或新增预设模板。
- **灰度发布**：配合后台「应用管理」可先在网页版按白名单 UID 自测，确认无误后再逐步放量到全量用户。

## 3. 内置模块开发与代码生成

当应用需要专属交互页面、首页小组件（`widgets.tsx`）、底部标签（`tab.tsx`）或细分云端能力（`permissions`）时，在 `src/modules/<id>/` 下创建内置模块：

```text
src/modules/<id>/
├── manifest.ts            # defineModule({...}) 声明与轻量钩子（主包）
├── widgets.tsx            # 可选：defineModuleWidgets(...) 首页小组件（主包）
├── tab.tsx                # 可选：可固定到底部的导航入口（主包）
├── copy.ts                # 模块文案集中管理
├── web-only / mp-only     # 可选空文件：构建期单端裁剪标记
└── ui/
    ├── home/index.tsx     # 模块页面（自动打入独立分包，短路由 /#/<id>）
    └── parts/ & lib/      # 分包内共享组件与纯逻辑
```

### 本地开发与提交前检查

```bash
# 1. 启动内嵌开发数据库与 Go API
cd server && go run ./cmd/devdb
cd server && go run ./cmd/api

# 2. 启动网页版 H5 / 管理后台
pnpm dev:h5
pnpm dev:admin

# 3. 增删模块或页面后重新生成注册表与路由
pnpm gen

# 4. 运行与 CI 一致的完整质量检查（代码生成、架构边界、类型、Lint、单测、包体积）
pnpm ci:check

# 5. 同步全端版本号并编译归档各平台原生安装包至 releases/v<ver>/
pnpm version:sync 1.7.8
pnpm build:tauri:macos
pnpm build:tauri:android
```

{% hint style="info" %}
关于完整的系统文档地图、统一存储架构、多端发版清单与 `ModuleContext` 契约，可参阅源码仓库中的 `docs/README.md`、`docs/STORAGE.md`、`docs/RELEASE.md`、`docs/MODULES.md` 与 `docs/ARCHITECTURE.md`。
{% endhint %}
