---
title: 自有存储同步（BYOS Vault）
description: 配置个人 WebDAV 或 S3 兼容存储作为统一私有库，开启客户端 AES-256-GCM 端到端加密、配置模块级 Immich/Git 覆写与免密家人空间分享。
icon: lock
---

# 自有存储同步（BYOS Vault）

**BYOS（Bring Your Own Storage）Vault** 允许你在不依赖托管数据库的情况下，直接用自己的网盘、家用 NAS 或对象存储完成全端同步与媒体归档。

## 1. 统一 Vault 的作用范围

只需在 **「设置 → 数据与存储 → 自有存储同步」** 中配置一次连接，以下数据会自动复用同一套私有存储空间：

- 日常记录分片（习惯、运动、体重、学习、纪念日、记账等）；
- 模块配置与主题偏好；
- **手帐文字与图片附件**。

## 2. 支持的存储协议

{% tabs %}
{% tab title="WebDAV" %}
兼容主流个人网盘与自建服务：

- **家用 NAS / 自建**：Nextcloud、OwnCloud、群晖 / 飞牛 WebDAV、Alist / OpenList、Caddy WebDAV；
- **公共云盘**：坚果云等支持标准 WebDAV 协议的服务。

填写参数：服务器地址（含路径前缀）、用户名、应用专用密码。
{% endtab %}
{% tab title="S3 兼容对象存储" %}
兼容标准 S3 协议对象存储：

- **自建**：MinIO、RustFS、Garage、Ceph RGW；
- **云厂商**：Cloudflare R2、AWS S3、阿里云 OSS、腾讯云 COS、Backblaze B2。

填写参数：Endpoint、Bucket 名称、Region、Access Key ID、Secret Access Key 以及可选的路径前缀。
{% endtab %}
{% endtabs %}

## 3. 客户端 AES-256-GCM 零知识加密

在 BYOS 配置中填写自定义 **加密口令（Passphrase）** 后：

1. 客户端使用口令在本地派生加密密钥（基于 Web Crypto / 原生加密接口）；
2. 所有数据分片在离开当前设备前即完成 **AES-256-GCM** 加密；
3. 云盘服务商、对象存储服务商及任何中转节点均只能看到密文，无法读取明文内容。

{% hint style="warning" %}
**请妥善备份你的加密口令**。由于采用纯客户端零知识设计，任何服务器都不会保存该口令；一旦遗忘，云盘中的历史密文将无法解密恢复。
{% endhint %}

## 4. 跨域（CORS）与网络直连说明

- **桌面与移动原生客户端（Tauri v2）**：直接通过本地宿主网络层访问你的 WebDAV / S3 服务，**不受浏览器 CORS 限制**，家庭局域网 NAS 或自建 MinIO 开箱即连。
- **网页版（浏览器）**：若目标 WebDAV 未配置浏览器 CORS 响应头，站点管理员可在 `/admin/` 中按需开启同源加密中继 `/v1/sync/relay`（仅透传已加密密文，不接触口令与密钥）。

## 5. 模块级专业后端覆写与家人分享

- **模块级覆写**：启用统一 BYOS Vault 后，特定模块仍可独立指向更专业的存储——例如将 **笔记** 绑定到个人 Git 仓库、将 **手帐照片** 指向自建 **Immich** 相册，二者互不冲突。
- **免密家人空间分享**：通过统一存储层的受控空间派生机制，你可以把家庭手帐或共同记录分享给家人浏览或协作，而无需把主 Vault 的存储账号密码或主加密口令交给对方。

{% content-ref url="ai-mcp.md" %}
[下一步：接入 AI 助手](ai-mcp.md)
{% endcontent-ref %}
