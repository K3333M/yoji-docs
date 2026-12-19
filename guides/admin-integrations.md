---
title: 后台配置与第三方集成
description: 在 /admin/ 网页后台在线热配置站点参数、GitHub App 一体化集成、OAuth2 / 自定义 OIDC、微信集成以及记账 AI / 本地离线识别服务。
icon: sliders
---

# 后台配置与第三方集成

除启动前的 3 个必填环境变量外，小有纪的所有站点参数与第三方凭据均可在 `/admin/` 网页后台在线配置并**即时热生效**，无需修改 `.env` 或重启容器。所有敏感密钥均使用由 `JWT_SECRET` 派生的 **AES-256-GCM** 加密落库。

## 1. 站点与自建设置

在 `/admin/` 的 **「站点与自建配置」** 中可调整：

- **产品首页导航**：配置开源仓库地址（Repo URL）与系统文档站 Git 源（`DOCS_REPO_URL` / 分支 / 子目录），可一键触发官方文档强制同步。
- **浏览器 Web Push**：一键启用通知推送，系统自动生成持久化 VAPID 密钥对。
- **同步中继与内网上游**：
  - 开关网页版未登录 BYOS 同步中继 `/v1/sync/relay`；
  - 允许访问私有局域网地址（用于连接家庭 NAS 的 WebDAV / MinIO / 自建 Gitea / Immich）；
  - 按需维护网页版跨域白名单（CORS）。

## 2. 身份认证与第三方集成（`/admin/#/integrations`）

| 集成类型 | 配置说明 |
|---|---|
| **GitHub 一体化集成** | 支持在后台点击 **「一键创建 GitHub App」**，Manifest 自动注册笔记仓库与登录回调；开启「复用此 GitHub App 凭据用于登录」后无需再单独维护 OAuth App |
| **内置 OAuth2 提供商** | 按需启用 Linux.do（支持信任等级门禁与沉默账号拦截）、Gitee、QQ 互联、Google |
| **多自定义 OIDC** | 支持添加任意多个 OIDC 提供商（Authing、Keycloak、Authentik、Casdoor、企业 SSO），标识为 `oidc-<slug>`，支持 `.well-known/openid-configuration` 自动发现 |
| **微信小程序与公众号** | 填写 AppID、AppSecret、消息推送 Token 与每日提醒模板，支持一键连通性测试 |

{% hint style="info" %}
Git 笔记模块接入 **GitLab、自建 Gitea / Forgejo、Gitee 与通用 HTTPS Git** 时无需任何后台配置，用户在客户端「笔记 → 账号与仓库」直接连接即可。
{% endhint %}

## 3. 记账 AI 识别与本地离线模型

前往后台 **「应用 → 记账 → 记账识别」**，可在两种方案中自由选择：

{% tabs %}
{% tab title="云端 / 自建 OpenAI 兼容接口" %}
填入任意兼容 OpenAI Chat Completions 的 Endpoint 与 API Key（OpenAI、DeepSeek、通义千问、Gemini 代理、Ollama、vLLM 等）：

- 选择 **多模态视觉模式（`llm_vision`）** 时，账单截图直接交由视觉大模型解析，无需额外 OCR 容器；
- 选择 **OCR + 文本模型模式（`ocr_llm`）** 时，先提取文字再交由低成本文本模型结构化解析。
{% endtab %}
{% tab title="全链路内网离线模式（ai profile）" %}
如果希望账单截图完全不出内网：

1. 将量化 GGUF 模型放入部署目录下的 `./models/`；
2. 执行 `docker compose --profile ai up -d` 启动内置 PaddleOCR 与 llama.cpp 容器；
3. 在后台记账识别中将 OCR 地址设为 `http://ocr:8000`、LLM 地址设为 `http://llm:8080` 并保存生效。
{% endtab %}
{% endtabs %}

{% content-ref url="ops-faq.md" %}
[下一步：备份、升级与常见问题](ops-faq.md)
{% endcontent-ref %}
