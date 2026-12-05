---
description: 红果短剧源播放全面失效的现象、三条取流通道逐一排查结果，以及面对风控升级的解决思路
icon: compass
---

# 01 问题诊断与破局思路

在维护自有短剧客户端的红果站源（目标 App：`com.phoenix.read`，`aid=8662`）时，遇到线上反馈：**红果源所有剧集均无法播放**。

本篇记录遇到这类“站源突然播不了”问题时，如何先拆解业务链路、快速缩小故障范围，并制定从易到难的破局路线。

---

## 一、先拆链路：到底坏在哪一环？

红果的在线播放并非单一接口，而是分为**列表/搜索 → 剧集详情 → 三级取流通道**。遇到“播不了”时，第一步不是盲目改签名，而是跑一遍全链路探针，确认哪一环还活着、哪一环死了：

```mermaid
flowchart LR
    A["1. 目录 / 搜索<br/>/reading/distribution/category/landpage/v/<br/>✅ 正常"] --> B["2. 剧集详情（取全集数字 vid）<br/>/novel/player/video_detail/v1/<br/>✅ 正常"]
    B --> C{"3. 主通道：App 高清取流<br/>/novel/player/multi_video_model/v1/<br/>❌ HTTP 200 空响应"}
    C -- "失败回退" --> D{"4. 第二通道：网页取流<br/>hongguoduanju.com<br/>❌ HTTP 400 / 404"}
    D -- "失败回退" --> E{"5. 第三通道：第三方备用接口<br/>djapi.999888456.xyz<br/>❌ TLS 握手失败"}
```

通过实测可以立刻把问题收敛到**取流阶段**（目录与详情接口均正常返回 `code:0`），且三条取流通道失效的原因互不相同：

| 通道 | 请求目标 | 实测现象 | 直接原因 |
| --- | --- | --- | --- |
| **主通道（App 高清）** | `POST /novel/player/multi_video_model/v1/` | `HTTP 200`，`Content-Length: 0`（重试 8 次仍为空） | 字节网关 `tt_agw` 拦截了请求，未进入业务层 |
| **第二通道（网页公开）** | `fallback-play-info` 与 `/player/{series_id}/{vid}` | `HTTP 400 {"error":"public_fallback_unavailable"}` / `HTTP 404` | 网页端把分集 `vid` 改成了加密 token（如 `v1_NDiQHmtI2N7j-ujg6rLIz1JGHzI`），且仅开放前 5 集试看（`accessible_episode_cnt: 5`） |
| **第三通道（第三方备用）** | `https://djapi.999888456.xyz/api/hongguo/play` | `remote error: tls: no application protocol` | 外部免费接口已停服或不可达 |

---

## 二、为什么主通道会返回 `HTTP 200` 空响应？

回顾该接口的历史风控演进，就能看出问题的脉络：

{% updates %}
{% update date="2026-10-24" %}
### 短签名直通期
实测 `multi_video_model/v1/` 只需 4 字节短格式 `X-Argus` / `X-Ladon`（甚至无签名）即可返回 `code:0` 与 24 KB 完整 1080p `video_model`；`X-Helios` 与 `X-Medusa` 服务端完全不校验。
{% endupdate %}

{% update date="2026-11-01" %}
### 匿名 `device_id` 绕过期
源站开始对复用 `device_id` 或带随机 `iid` / `X-Gorgon` 的请求返回 `HTTP 200` 空 body。当时靠每次生成新匿名 `device_id` + 去掉 `iid` 与 `X-Gorgon` + 最多 8 次空包重试绕过。
{% endupdate %}

{% update date="2026-12-05" %}
### 网关全面拦截期（当前问题）
无论是否换 `device_id`、是否重试，网关层 `tt_agw` 100% 返回 `HTTP 200` + `Content-Length: 0`。
{% endupdate %}
{% endupdates %}

{% hint style="warning" %}
**关键经验**：字节系网关拦截未通过风控的请求时，通常不返回 `401`/`403`，而是返回 **`HTTP 200` + `Content-Length: 0`**（响应头带 `server-timing: inner; dur=..., tt_agw; dur=...`）。看到 `200` 千万不要误以为“链路通了”。
{% endhint %}

---

## 三、面对这个问题的解决思路与路线选择

面对三条通道全挂，我们有两条路线可选：

1. **临时兜底思路（网页端 `v1_...` token 适配）**：
   - 解析网页详情页 `detail?series_id=...` 返回的 `vid_list` 中的 `v1_...` token，再调用 `fallback-play-info`。
   - **局限**：实测网页端能返回 360p MP4 直链，但只开放前 5 集试看，第 6 集之后没有 token，**不能解决全集播放问题**。
2. **根治思路（回到真机，攻克主通道 `multi_video_model/v1/`）**：
   - 既然客户端目标是独立、无外部服务依赖地播放全集 1080p，就必须搞清楚：**今天真机上最新版红果 App（`7.3.9.70`）到底发了什么，为什么真机能过、我们的代码过不了？**
   - 拆解为四个递进步骤：
     1. **离线快速排雷**：先排除域名、IPv4/IPv6、旧版长签名、参数格式等低成本假设。
     2. **真机明文抓包**：打通 Android 16 证书注入、绕过反调试与 `libttboringssl.so` Pinning，拿到真机真实请求参数与头。
     3. **构建 100% 成功的基准请求（Baseline）**：在电脑上用 Python 稳定复现 `200 OK + 24 KB video_model`。
     4. **控制变量消融定位**：对 Baseline 逐项删减和篡改，把几十个参数收敛到**真正被服务端强校验的那几个字段**，再针对性展开底层算法逆向。

下一篇将按真实排障顺序，一步步还原这四个步骤的完整实战过程。

{% content-ref url="02-capture-and-diagnosis.md" %}
[02 实战：从零打通真机抓包到锁定核心校验](02-capture-and-diagnosis.md)
{% endcontent-ref %}
