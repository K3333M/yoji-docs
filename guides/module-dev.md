---
title: 应用商店扩展与模块开发
description: 通过声明式 JSON 零代码热上架远程应用、按规范开发隔离内置模块，以及使用统一脚本编译和归档全平台 Tauri v2 安装包。
icon: terminal
---

# 应用商店扩展与模块开发

小有纪支持两种层次的功能扩展：面向轻量记录场景的 **零代码声明式远程模块**，以及面向复杂交互与专属页面的 **内置 TypeScript 模块**。工程分层与边界约束请先参阅 [设计原则与架构概览](../philosophy.md)。

## 1. 声明式远程模块（JSON 热上架）

对于读书打卡、喝水、冥想、单词复习等表单或打卡类新应用，无需修改客户端代码或重新发版——管理员在 `/admin/`「应用 → 模块配置」中提交一份声明式 JSON 即可即时下发到全端应用商店：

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

- **支持能力**：自定义模板、动态表单（含 `group` 子表）、日/周/周期目标、读数型 `metric`、白名单安全 SVG 图标与后台开关配置。
- **内置模块补丁（`patch: true`）**：无需发版即可为已有内置模块微调模板字段、选项或新增预设。
- **灰度放量**：支持按白名单 UID 在网页端验证通过后再全量下发。

## 2. 内置模块开发规范

当新应用需要专属交互页、首页小组件（`widgets.tsx`）、可固定底栏入口（`tab.tsx`）或细粒度云端权限（`permissions`）时，在 `src/modules/<id>/` 下创建标准模块目录：

```text
src/modules/<id>/
├── manifest.ts            # defineModule({...}) 声明与轻量钩子（主包）
├── widgets.tsx            # 可选：defineModuleWidgets(...) 首页小组件（主包）
├── tab.tsx                # 可选：底部导航入口（主包）
├── copy.ts                # 模块文案集中管理
├── web-only / mp-only     # 可选空文件：构建期单端裁剪标记
└── ui/
    ├── home/index.tsx     # 模块独立分包页面（短路由 /#/<id>）
    └── parts/ & lib/      # 分包内共享组件与纯逻辑
```

### 本地开发与 CI 检查

```bash
# 1. 启动内嵌开发数据库与 Go API
cd server && go run ./cmd/devdb
cd server && go run ./cmd/api

# 2. 启动网页版 H5 与管理后台
pnpm dev:h5
pnpm dev:admin

# 3. 增删模块或页面后自动更新路由与注册表
pnpm gen

# 4. 运行与 CI 一致的完整质量检查（代码生成、架构边界、类型、Lint、单测、包体积）
pnpm ci:check
```

## 3. 全端版本同步与打包归档

仓库内置统一版本号同步与跨端构建归档脚本，所有平台产物自动整理至 `releases/v<version>/` 并生成 `SHA256SUMS.txt` 与 `manifest.json`：

```bash
# 1. 同步全端统一版本号（package.json / tauri.conf.json / Cargo.toml / Go 后端）
pnpm version:sync 1.7.8

# 2. 按平台编译并自动归档至 releases/v1.7.8/
pnpm build:tauri:macos
pnpm build:tauri:android
pnpm build:tauri:windows
pnpm build:tauri:linux
pnpm build:tauri:ios
```

{% hint style="info" %}
更多底层契约与工程专题文档（`docs/README.md`、`docs/STORAGE.md`、`docs/AI_MCP.md`、`docs/RELEASE.md`、`docs/MODULES.md`、`docs/ARCHITECTURE.md`）位于源码仓库的 `docs/` 目录中。
{% endhint %}
