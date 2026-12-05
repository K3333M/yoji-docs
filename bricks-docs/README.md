---
title: Bricks 爬虫手册
description: "采用「场景教程 + 参考边界」结构的 Bricks 官方爬虫文档"
tags:
  - Python
  - Bricks
  - 爬虫框架
icon: layers
---

# Bricks 爬虫手册

欢迎阅读 Bricks 官方文档。每章都采&#x7528;**“场景教程 + 参考边界”**&#x7ED3;构：前半部分带你用真实代码案例快速解决业务问题，后半部分保留完整的参数速查与实现边界。

## 新手推荐阅读路线

1. **先跑起来**：读 [第零章：5 分钟上手](00-quickstart.md)，并运行 [examples/recipes/](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/) 里的本地配方。
2. **掌握日常工具**：按需阅读 [第二章：领域模型](02-crawler-models.md)、[第六章：独立解析与批量规则](06-parsers.md) 和 [第九章：领域插件](09-domain-plugins.md)。
3. **上生产与扩展**：深入 [第七章：任务队列](07-task-queues.md)、[第八章：Air 爬虫基类](08-air-spider.md)、[第十章：代理管理](10-proxies.md)、[第十二章：Hook 节点与 signals](12-hooks-and-signals.md) 或 [第十三章：配置式爬虫](13-form-spider.md)。

## 按业务场景速查

| 常见需求 | 推荐方案 | 对应章节 |
| --- | --- | --- |
| 抓列表页再抓详情页、自动翻页 | `air.Spider` + `context.submit` 或 `form.Spider` + `each=True` | [第零章](00-quickstart.md) · [第十三章](13-form-spider.md) |
| 登录后保持 Cookie 或接口 Token | 自动 Slot 会话 + `affinity="current"` + `context.slot_set/slot_get` | [第三章](03-crawler-download.md) · [第八章](08-air-spider.md) |
| 模拟 Chrome/Safari TLS 指纹 | `curl_cffi` / `wreq` / `primp` + `crawler.fingerprint.impersonate` | [第三章](03-crawler-download.md) |
| 抓取 SPA / 需要执行 JS 或点击 | `PlaywrightDownloader` / `CamoufoxDownloader`（`page` + `api` 双模式） | [第四章](04-browser-download.md) |
| 从浏览器抓包快速还原请求 | `Request.from_curl(...)` / `request.to_curl()` | [第二章](02-crawler-models.md) |
| 提取 HTML 内嵌 JSON / SKU 笛卡尔积 | `Pipeline` + `Collect` + `Rows` + `Product` | [第六章](06-parsers.md) |
| 单机断电续跑、不装外部中间件 | `SqliteTaskQueue("tasks.sqlite3", "queue-name")` | [第七章](07-task-queues.md) |
| 多机多进程分布式竞争消费 | `RedisTaskQueue(redis_client, "queue-name")` + `run("all" \| "init" \| "spider")` | [第七章](07-task-queues.md) · [第八章](08-air-spider.md) |
| 遇验证码延迟重试、遇下架提前结束、命中缓存跳过下载 | `raise signals.Retry / Success / Failure / Skip / Pass / Wait` | [第十二章](12-hooks-and-signals.md) |
| 接入 API/Redis/Clash 代理池并失败自动换 IP | `ApiProxy` / `RedisProxy` / `ClashProxy` + `crawler.proxy.rotate` | [第十章](10-proxies.md) |
| 把爬虫直接包装成 HTTP / JSON-RPC 接口与 Prometheus 监控 | `spider.call()` / `spider.serve()` + `crawler_metrics` | [第八章](08-air-spider.md#同步调用与-rpc-服务) · [第九章](09-domain-plugins.md#指标插件) |
| 老项目从 `dev` 分支升级 | 对照全量新旧 API 映射与语义调整 | [第十一章](11-dev-migration.md) |

## 全书章节目录

| 章节 | 内容摘要 |
| --- | --- |
| [第零章：5 分钟上手](00-quickstart.md) | 4 个业务方法、`context.submit`、`run`/`RunReport`、`survey` 调试、流程信号与高频 `options` |
| [第一章：架构与依赖](01-architecture.md) | Bricks 与 Interlace 的职责分层、公开导入边界、可选 extra 安装与可靠性承诺 |
| [第二章：爬虫领域模型](02-crawler-models.md) | `Request` 请求体与编辑、cURL 互转、`Response` 与 `Cookies`、`Items` 清洗、`CrawlerOptions` 与 `SpiderSettings` |
| [第三章：爬虫下载](03-crawler-download.md) | 8 种下载器选型、动态路由节点、单次指纹覆盖、Slot 会话、`ProxySessions`/`AsyncProxySessions` 与各后端边界 |
| [第四章：浏览器下载](04-browser-download.md) | Playwright/Camoufox 安装、`page`/`api` 双模式、复用 Tab、每 Tab 独立代理、`after_load` 与作用域边界 |
| [第五章：完整爬取示例](05-crawler-pipeline.md) | 脱离 Spider，用 `Interlace Graph` + `DownloadNode` 自由组合分页、详情、会话与 JSONL 落盘 |
| [第六章：独立解析与批量规则](06-parsers.md) | CSS/XPath/JMESPath/JSONPath/正则、`match` 批量规则、`Rule`/`Group`/`Pipeline`/`Collect`/`Rows`/`Product` 与自定义协议 |
| [第七章：任务队列](07-task-queues.md) | 内存/SQLite/Redis 存储选型、内容去重、租约与续租、死信复活、`with reserve/hold`、初始化断点与 `QueueBackend` |
| [第八章：Air 爬虫基类](08-air-spider.md) | 构造与业务方法、Slot 共享资源、三张 Graph、运行模式、`survey`、同步调用 `call()` 与 `serve()` RPC 服务 |
| [第九章：领域插件](09-domain-plugins.md) | CSV/SQLite/Mongo/Redis/Range 种子源、4 种存储插件、假 UA/脱敏日志/条件脚本/自动翻页与 `crawler_metrics` 指标 |
| [第十章：代理管理](10-proxies.md) | 固定/API/Redis/Clash 供应源、Air 自动轮换、`Manager(Slot)` 显式管理、与会话配合及 Clash 订阅解析 |
| [第十一章：从 dev 迁移](11-dev-migration.md) | 旧版 `dev` 写法与新版对照、全量 API 映射及执行可靠性变化说明 |
| [第十二章：Hook 节点与 signals](12-hooks-and-signals.md) | `@hooks.on` 与 `use`、`@hooks.current`、6 种信号与 19 个插槽完整位置表、异步混排与 `max_steps` |
| [第十三章：配置式爬虫](13-form-spider.md) | `form.Spider` 多段声明、`each=True` 逐条扇出、`Layout` 清洗、断点恢复与旧 `form`/`template` 迁移 |

## 本地可运行示例地图

- **新手场景配方**（[examples/recipes/](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/)）：
  - [list_detail.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/list_detail.py) · [pagination.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/pagination.py) · [login_session.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/login_session.py) · [retry_rules.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/retry_rules.py) · [sqlite_storage.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/sqlite_storage.py) · [form_spider.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/form_spider.py)
- **进阶专题示例**（[examples/](../examples/)）：
  - [air_spider.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/air_spider.py) · [async_spider.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/async_spider.py) · [crawler_download.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_download.py) · [crawler_session.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_session.py) · [crawler_browser.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_browser.py) · [crawler_pipeline.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_pipeline.py) · [crawler_parse.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_parse.py) · [crawler_queue.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_queue.py)

Graph、Event、Execution、Slot、Runtime 与插件协议的通用编排文档见 [Interlace 手册](https://git.kemlab.top/kem/interlace/src/branch/main/docs/README.md)。
