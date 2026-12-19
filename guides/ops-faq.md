---
title: 备份、升级与常见问题
description: PostgreSQL 数据库备份与恢复命令、零停机版本升级流程，以及部署、同步、客户端连接与 MCP 常见问题排查清单。
icon: help-circle
---

# 备份、升级与常见问题

## 1. 数据库备份与恢复

建议通过定时任务（cron）每日备份 PostgreSQL 数据库，并异地留存：

```bash
# 1. 导出压缩备份
docker compose exec -T db pg_dump -U yoji yoji | gzip > yoji-backup-$(date +%Y%m%d).sql.gz

# 2. 恢复到全新空库
gunzip -c yoji-backup-20261219.sql.gz | docker compose exec -T db psql -U yoji -d yoji
```

{% hint style="warning" %}
**备份范围提醒**：PostgreSQL 存储业务记录、账号与加密配置；请同时妥善备份 `.env` 中的 **`JWT_SECRET`**（用于解密数据库中的第三方集成密钥）以及本地挂载的存储卷目录（`/data/storage`）。
{% endhint %}

## 2. 升级到最新版本

小有纪在启动时自动执行幂等增量数据库迁移，升级只需两步：

```bash
git pull
docker compose up -d --build
```

升级完成后，验证 `/healthz` 返回最新版本号即可：

```bash
curl http://127.0.0.1:18787/healthz
```

## 3. 常见问题排查（FAQ）

### 网页端连接 WebDAV 报跨域（CORS）错误？

- **优先方案**：在桌面或移动设备使用官方 **Tauri v2 原生客户端**，宿主网络桥接天然绕过浏览器 CORS 限制。
- **网页端方案**：在 `/admin/`「站点与自建配置」中开启 BYOS 同源同步中继（`/v1/sync/relay`）；若目标是家庭局域网 NAS，同时开启「允许内网上游」。

### 官方原生客户端选错了连接模式，如何修改？

在客户端内进入 **「设置 → 服务与连接」**，随时可以在「纯本地离线 / 自建后端 / 官方托管」之间重新切换，无需重装应用。

### 修改 `JWT_SECRET` 后第三方登录或集成失效？

后台保存的 OAuth Secret、GitHub App 私钥等均使用 `JWT_SECRET` 派生密钥加密存储。迁移服务器时请**保持 `JWT_SECRET` 不变**；若必须轮换，请在轮换后重新在 `/admin/#/integrations` 保存一次对应密钥。

### AI 客户端连接 `/mcp` 提示未授权或找不到工具？

1. 确认 URL 为 `https://<你的域名>/mcp`（不含多余路径前缀）且对外启用了 HTTPS；
2. 若使用 PAT，检查请求头是否为 `Authorization: Bearer yjn_...`；
3. 检查该令牌勾选的 **模块范围**（`notes` / `journal` / `ledger` / `life`）与 **权限档位**（`read` 令牌不会暴露写入类工具）。

{% content-ref url="../philosophy.md" %}
[下一步：设计原则与架构概览](../philosophy.md)
{% endcontent-ref %}
