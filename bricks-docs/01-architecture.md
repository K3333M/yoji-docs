---
description: "读完这一章，你会明白 Bricks 为什么这样分层、哪些东西该从 bricks 导入、哪些东西来自 interlace，以及 Bricks 对可靠性的真实承诺与边界。"
---

# 第一章：架构与依赖

读完这一章，你会明白 Bricks 为什么这样分层、哪些东西该从 `bricks` 导入、哪些东西来自 `interlace`，以及 Bricks 对可靠性的真实承诺与边界。

## 一句话理解架构：领域框架 + 编排微内核

Bricks 并不是一个“大而全”的封闭框架，而是刻意拆成了清晰的三层：

```mermaid
flowchart TD
    App["用户应用层：站点解析规则 / 业务幂等 / 存储选型"]
    Bricks["Bricks 爬虫领域层：Request/Response/Items · 下载器 · 解析器 · 任务队列 · 代理 · Air/Form Spider"]
    Interlace["Interlace 通用编排微内核：Graph · Node · Output · Event · Execution · Slot · Runtime · Plugin SPI"]

    App --> Bricks
    App --> Interlace
    Bricks --> Interlace
```

| 层次 | 负责什么 | 不负责什么 |
| --- | --- | --- |
| **Interlace（微内核）** | 静态类型化的有向图 `Graph`、节点执行、显式 `Event` 路由、逻辑隔离槽 `Slot`、`Runtime` 生命周期、指标与插件宿主 SPI | 不认识 URL、Cookie、HTTP、代理或爬虫重试 |
| **Bricks（领域框架）** | 请求/响应/记录模型、多后端 HTTP 与浏览器下载器、独立解析与规则引擎、带租约的任务队列、代理管理、`air.Spider` / `form.Spider` 与可复用插件 | 不复制或改写 Interlace 的图执行器与调度内核 |
| **用户应用** | 具体目标网站的请求构造、解析提取、URL 规范化、数据幂等落库与业务流程编排 | — |

### 为什么要这样分离？

1. **按需组合，零强绑定**：你可以直接用 `air.Spider` / `form.Spider` 写完整爬虫；也可以只拿 `bricks.parsers` 当独立解析库；或者自己用 `interlace.Graph` + `bricks.DownloadNode` 拼一条轻量数据流水线（见[第五章](05-crawler-pipeline.md)）。
2. **资源所有权一眼看清**：模型不偷偷持有网络连接，下载器不保存全局登录态，跨请求复用的会话和代理明确挂在 Interlace 的 `Slot` 上，出了问题容易排查。
3. **测试容易**：解析、请求构造、任务队列都可以脱离 Runtime 单独跑单元测试。

## 模块全景与导入边界

Bricks 的顶层导入非常克制，**不转导出任何 Interlace 类型**，也不在默认导入路径加载可选第三方库（如 Redis、Mongo、Playwright、HTTPX）。

### 推荐导入清单

```python
# 1. 通用编排能力：直接从 interlace 导入
from interlace import Context, Event, Graph, Node, Output, Runtime
from interlace.engine import Execution, ExecutionError, Slot, SlotPool
from interlace.spi import ExecutionLimits, Work, bind_context

# 2. 顶层常用爬虫模型与下载节点：从 bricks 导入
from bricks import (
    AsyncDownloader,
    AsyncDownloadNode,
    Cookies,
    Downloader,
    DownloadNode,
    Items,
    Request,
    Response,
    UploadFile,
)

# 3. 进阶能力：按领域子包显式导入
from bricks.models import CrawlerOptions, Headers, MutableHeaders, QueryParams, RequestCookies, SpiderSettings
from bricks.downloaders.curl_cffi import CurlCffiDownloader, AsyncCurlCffiDownloader
from bricks.parsers import CssParser, XPathParser, JmesPathParser, JsonPathParser, RegexParser, Rows, Rule, match
from bricks.queues import MemoryTaskQueue, QueueBackend, make_work
from bricks.queues.sqlite import SqliteTaskQueue
from bricks.spider import air, form
from bricks import hooks, signals
from bricks.plugins import make_seeds, metrics, on_request, scripts, storage
from bricks.proxies import ApiProxy, ClashProxy, CustomProxy, Manager, Proxy, RedisProxy
```

### 子包职责一览

| 导入路径 | 职责与说明 | 对应章节 |
| --- | --- | --- |
| `bricks` | 最常用的模型、下载协议与下载节点 | 第 2、3 章 |
| `bricks.models` | 请求/响应/Cookie/Headers/Items 及 `CrawlerOptions` / `SpiderSettings` | [第二章](02-crawler-models.md) |
| `bricks.downloaders` | 同步/异步下载、会话与指纹协议；`curl_cffi` 默认内置，其余后端按需导入 | [第三章](03-crawler-download.md) · [第四章](04-browser-download.md) |
| `bricks.nodes` | 面向 Interlace Graph 的 `DownloadNode` / `AsyncDownloadNode` | [第三章](03-crawler-download.md) |
| `bricks.parsers` | 独立解析器（CSS/XPath/JSON/正则）与批量规则引擎 `match` | [第六章](06-parsers.md) |
| `bricks.queues` | 内存/SQLite/Redis 任务存储、租约管理、初始化断点与 `QueueBackend` | [第七章](07-task-queues.md) |
| `bricks.spider` | 代码式 `air.Spider` 与配置式 `form.Spider`、领域上下文与运行报告 | [第八章](08-air-spider.md) · [第十三章](13-form-spider.md) |
| `bricks.hooks` / `bricks.signals` | 阶段常量、`@hooks.on`、`Task`、`@hooks.current` 与显式流程信号 | [第十二章](12-hooks-and-signals.md) |
| `bricks.plugins` | 种子源、存储、请求前后处理、翻页脚本、指标插件 `crawler_metrics` | [第九章](09-domain-plugins.md) |
| `bricks.proxies` | 独立代理值、固定/API/Redis/Clash 供应源与按 Slot 管理的 `Manager` | [第十章](10-proxies.md) |

{% hint style="warning" %}
**不要从深层内部模块导入**：例如 `interlace.engine.errors` 或 `bricks.spider._nodes` 属于内部实现，随时可能调整；只使用上述公开路径与 `interlace.adapters.memory`、`interlace.plugins.points` 等文档化子模块。
{% endhint %}

## 安装方式与可选依赖（Extras）

Bricks 要求 **Python 3.10–3.13**（其中 `wreq` 仅支持 Python 3.11+）。核心默认依赖只包含 `interlace-py`、`curl-cffi`、`urllib3`、`lxml`、`cssselect`、`jmespath`、`python-jsonpath[strict]` 和 `publicsuffixlist`。

其他按需安装的功能都通过同名 `extra` 提供：

| 场景 | Extra 名称 | 安装命令（uv） | 安装命令（pip） |
| --- | --- | --- | --- |
| 默认核心（`curl_cffi` + 全部解析器 + SQLite/内存队列） | 无 | `uv sync --locked --no-group browser` | `pip install bricks-py` |
| Redis 任务队列 / Redis 存储与代理 | `redis` | `uv sync --extra redis` | `pip install "bricks-py[redis]"` |
| MongoDB 种子源与存储 | `mongo` | `uv sync --extra mongo` | `pip install "bricks-py[mongo]"` |
| Clash YAML 订阅解析 | `clash` | `uv sync --extra clash` | `pip install "bricks-py[clash]"` |
| HTTPX 下载器 | `httpx` | `uv sync --extra httpx` | `pip install "bricks-py[httpx]"` |
| Requests 下载器 | `requests` | `uv sync --extra requests` | `pip install "bricks-py[requests]"` |
| Requests-Go 下载器（仅同步） | `requests-go` | `uv sync --extra requests-go` | `pip install "bricks-py[requests-go]"` |
| wreq 下载器（Python ≥ 3.11） | `wreq` | `uv sync --extra wreq` | `pip install "bricks-py[wreq]"` |
| primp 下载器 | `primp` | `uv sync --extra primp` | `pip install "bricks-py[primp]"` |
| Playwright 浏览器下载 | `playwright` | `uv sync --extra playwright` | `pip install "bricks-py[playwright]"` |
| Camoufox 浏览器下载 | `camoufox` | `uv sync --extra camoufox` | `pip install "bricks-py[camoufox]"` |
| `Spider.serve()` HTTP / JSON-RPC 服务 | `service` | `uv sync --extra service` | `pip install "bricks-py[service]"` |

### 依赖锁定与发布规范（贡献者参考）

- Interlace 在 PyPI 的包名为 `interlace-py`（导入名为 `interlace`），`pyproject.toml` 声明兼容次版本范围（如 `interlace-py>=0.7.0,<0.8`），`uv.lock` 固定完整解析结果。
- 正式构建、测试与 CI 始终使用包索引中的锁定版本，禁止在发行包中出现直接 URL 或本地路径依赖。构建后可执行校验脚本确认：
  ```bash
  uv build
  uv run --locked python .github/scripts/check_distribution.py dist/*.whl dist/*.tar.gz
  ```
- 若本机需要同时修改 Bricks 与 Interlace 临时联调，可用可编辑安装覆盖本地环境（仅限本机开发，不可用于提交前验证）：
  ```bash
  uv sync --locked --no-group browser
  uv pip install --editable ../interlace
  uv run --no-sync python -m examples.crawler_download https://example.com
  ```
- 仓库配置了 `.github/workflows/ci.yml`：推送 `v<version>` 标签时会校验标签与 `pyproject.toml` 版本一致、运行完整 CI 与构建产物校验，再通过 `PYPI_API_TOKEN` 发布到 PyPI；手动触发工作流则通过 `TEST_PYPI_API_TOKEN` 发布到 TestPyPI。

## 可靠性边界：Bricks 承诺什么、不承诺什么

在投入生产前，建议先明确系统的真实边界，避免错误假设：

| 维度 | 真实行为与边界 |
| --- | --- |
| **默认运行时** | `Runtime()` 与默认 `MemoryTaskQueue` 都是进程内实现，不提供跨进程恢复或断电持久化 |
| **持久化与去重** | 装配 `SqliteTaskQueue`（单机重启可恢复）或 `RedisTaskQueue`（多机分布）后，按 `Work.id` 原子去重，支持租约到期恢复和有界重投 |
| **交付语义** | 分布式场景为**至少一次交付（at-least-once）**，不保证外部副作用恰好执行一次（exactly-once）；写入数据库等外部副作用需由业务按主键/唯一键做幂等 |
| **本地优先子任务** | `context.submit(..., affinity="current")` 会先经 `put_claim` 原子持久化，再在本进程延续当前 `SlotLease`；进程崩溃后可由租约到期恢复（恢复后不保证仍在原 Slot） |
| **错误语义** | 网络传输失败转为 `Response(status_code=-1, error=...)`，HTTP 4xx/5xx 保留正常响应；编程错误、配置错误、取消与引擎控制异常直接传播，不伪装为普通业务失败 |
| **取消与超时** | 同步节点的超时与取消是**协作式**的，不会也不宣称能够强杀正在阻塞的任意 Python 函数 |
| **事件与输出不可撤回** | 已接受的 `Event`、已提交的子任务与已交付的 `Output` 不会因为后续节点失败而自动回滚 |
| **上传与响应体** | 当前版本采用内存缓冲响应与内存上传（`UploadFile`），尚未提供流式上传 |
