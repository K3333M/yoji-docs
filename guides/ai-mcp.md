---
title: 接入 AI 助手
description: 通过统一 Remote MCP（POST /mcp）以 OAuth 2.1 一键授权或细粒度个人令牌（PAT）连接 Claude、Cursor、Antigravity 等 AI 客户端。
icon: spark
---

# 接入 AI 助手

小有纪内置平台级 **统一 Remote MCP 服务**（基于 Streamable HTTP / JSON-RPC 2.0），通过单一端点 `https://<你的小有纪域名>/mcp` 向 AI 客户端开放 **笔记、手帐、记账、健康与生活记录** 全部读写能力，无需在本地安装或维护任何 MCP 代理进程。

{% hint style="success" %}
**内置云端活指南（免装 Skill 即可开箱用）**：连接 `/mcp` 后，服务端会自动提供轻量导航地图与 `yoji_get_guide(topic)` 工具。AI 在需要写笔记、排版富内容块、审账单或做周月复盘时，会按需拉取服务端最新版方法论，既不占用日常上下文，也不会版本过期。
{% endhint %}

## 1. 选择认证方式

{% tabs %}
{% tab title="方式一：OAuth 2.1 一键登录（推荐）" %}
适用于支持 Remote MCP OAuth 2.1 与动态客户端注册的客户端（如 Claude、Cursor、Antigravity 等）：

1. 在客户端的 MCP 配置中直接添加 URL：`https://<你的小有纪域名>/mcp`。
2. 客户端会自动发现 `/.well-known/oauth-protected-resource` 与授权端点，并在浏览器弹出小有纪授权确认页。
3. 勾选要授予的权限档位与模块范围后确认，客户端自动获取并维护令牌，**无需手动复制密钥**。
{% endtab %}
{% tab title="方式二：个人访问令牌（PAT）" %}
适用于手动配置 `mcp.json` 或自动化脚本场景：

1. 在小有纪中打开 **「笔记 → MCP 接入」**（或顶部工具栏 MCP 图标）。
2. 新建令牌并命名（如 `Cursor 日常助手`、`AI 审稿专用`）。
3. 选择权限档位与模块白名单，复制生成的 `yjn_...` 令牌（仅展示一次）。
4. 将以下配置填入 AI 客户端：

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
{% endtab %}
{% endtabs %}

## 2. 权限沙箱与安全最佳实践

为避免 AI 误操作核心数据，所有令牌与 OAuth 授权均支持三层细粒度隔离：

| 控制维度 | 可选项 | 建议用法 |
|---|---|---|
| **权限档位** | `read`（只读）/ `draft`（仅写草稿）/ `write`（完全读写） | 日常让 AI 改写知识库建议仅签发 **`draft`**，严格禁止提交 Git、删书或改动公开分享 |
| **应用模块范围** | 全部 `*`，或 `notes` / `journal` / `ledger` / `life` 任意组合 | 复盘类助手只勾只读权限；记账助手仅勾 `ledger` |
| **书籍白名单（`spaceIds`）** | 仅允许访问指定的若干本书籍 | 为特定写作项目签发单书令牌，彻底杜绝越权改写 |

## 3. 实时流式写作与逐块审阅

- **SSE 实时同步**：在网页端或桌面端打开书籍工作区时，页面会自动保持 SSE 实时通道。AI 修改草稿时，页面无需刷新即可即时看到变更。
- **来源标注与逐块审阅**：所有来自 AI 的草稿改动均带来源标记与变更说明（`changeNote`），支持逐块 **Accept / Reject**，确认无误后再由你手动原子提交到 Git。
- **大文件零膨胀直传**：上传大尺寸 PDF、视频或手帐原图时，AI 可调用一次性直传上传券工具，由本地终端或浏览器直接上传二进制文件，避免撑爆对话上下文。

## 4. 继续阅读

- 查看 70+ 个工具、内置 Prompts 与原生 Resources 清单 → [MCP 工具与资源参考](mcp-reference.md)
- 将公开文档站作为 AI 知识库或下载离线官方 Skills → [公开知识库与官方 Skills](ai-knowledge-skills.md)

{% content-ref url="mcp-reference.md" %}
[下一步：MCP 工具与资源参考](mcp-reference.md)
{% endcontent-ref %}
