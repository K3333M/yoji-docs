---
title: Admin Console & Integrations
description: Hot-configure site settings, unified GitHub App, OAuth2 / custom OIDC providers, WeChat integration, and AI / offline receipt recognition in /admin/.
icon: sliders
---

# Admin Console & Integrations

Beyond the 3 bootstrap environment variables, all site parameters and third-party credentials are managed live in `/admin/` and take effect immediately without container restarts. Sensitive secrets are encrypted at rest in PostgreSQL using **AES-256-GCM** derived from `JWT_SECRET`.

## 1. Site & Self-Hosting Settings

Under **Site & Self-Hosting** in `/admin/`:

- **Landing Navigation & Docs**: Configure the Source Repo URL and System Documentation Git source (`DOCS_REPO_URL`, branch, root) with one-click manual sync.
- **Browser Web Push**: Enable push notifications with automatic persistent VAPID key generation.
- **Sync Relay & LAN Upstreams**:
  - Toggle the unauthenticated browser BYOS ciphertext relay `/v1/sync/relay`;
  - Allow private LAN upstreams for home NAS WebDAV / MinIO / self-hosted Gitea / Immich;
  - Manage browser CORS origins when needed.

## 2. Authentication & Third-Party Integrations (`/admin/#/integrations`)

| Integration | Configuration Notes |
|---|---|
| **Unified GitHub App** | Use the one-click **Create GitHub App** manifest flow to register both Notes repo and sign-in callbacks; toggle "Reuse GitHub App credentials for sign-in" to avoid maintaining a separate OAuth App |
| **Built-In OAuth2** | Enable Linux.do (with trust-level and silenced-user gates), Gitee, QQ, and Google |
| **Custom OIDC Providers** | Add any number of OIDC providers (Authentik, Keycloak, Authing, Casdoor, enterprise SSO) as `oidc-<slug>` with `.well-known/openid-configuration` discovery |
| **WeChat Mini Program & OA** | Enter AppID, AppSecret, push token, and reminder templates with one-click connectivity checks |

{% hint style="info" %}
GitLab, self-hosted Gitea / Forgejo, Gitee, and generic HTTPS Git require zero server configuration — users connect directly under **Notes → Accounts & Repos**.
{% endhint %}

## 3. AI Receipt & Text Recognition

Under **Apps → Ledger → Recognition**, choose between cloud/self-hosted APIs or fully offline local models:

{% tabs %}
{% tab title="OpenAI-Compatible Endpoint" %}
Configure any OpenAI-compatible Chat Completions endpoint and API key (OpenAI, DeepSeek, Qwen, Gemini proxy, Ollama, vLLM):

- **`llm_vision` mode**: Send receipt images directly to a multimodal vision model with zero extra OCR container;
- **`ocr_llm` mode**: Run OCR first, then parse extracted text with a lightweight text model.
{% endtab %}
{% tab title="Fully Offline Local Stack (ai profile)" %}
Keep receipt images strictly inside your private network:

1. Place a quantized GGUF model in `./models/`;
2. Run `docker compose --profile ai up -d` to launch the bundled PaddleOCR and llama.cpp containers;
3. Set OCR to `http://ocr:8000` and LLM to `http://llm:8080` in `/admin/`.
{% endtab %}
{% endtabs %}

{% content-ref url="ops-faq.md" %}
[Next: Backup, Upgrades & FAQ](ops-faq.md)
{% endcontent-ref %}
