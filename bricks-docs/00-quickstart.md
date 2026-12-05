---
description: "如果你想尽快用 Bricks 写出一个能跑、能抓数据、能重试、能调试的爬虫，读完这一章就够了。"
icon: book
---

# 5 分钟上手

如果你想尽快用 Bricks 写出一个能跑、能抓数据、能重试、能调试的爬虫，读完这一章就够了。

本章只聚焦最常用的 **`bricks.spider.air.Spider`**，带你走通从零编写爬虫的完整路径：

- 用 4 个业务方法写一个最小爬虫
- 列表页派生详情页与翻页（`context.submit`）
- 跑起来并看懂运行报告（`run` / `RunReport`）
- 不落库快速调试（`survey`）
- 遇到验证码、封禁或空数据时用信号控制流程（`bricks.signals`）
- 掌握高频配置项与默认行为

{% hint style="info" %}
本章所有场景都有**离线可直接运行**的本地示例（自带演示站点 [site.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/site.py)，由测试套件端到端验证），位于 [examples/recipes/](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/)。
{% endhint %}

## 安装与准备

Bricks 默认自带 `curl_cffi` 下载器和全套解析器（CSS、XPath、JMESPath、JSONPath、正则），无需安装浏览器即可开始：

{% tabs %}
{% tab title="uv" %}
```bash
# 仓库内开发安装（不装浏览器，速度最快）
uv sync --locked --no-group browser
```
{% endtab %}
{% tab title="pip" %}
```bash
# 作为第三方库安装
pip install bricks-py
```
{% endtab %}
{% endtabs %}

验证环境是否就绪，可以直接跑一个本地配方示例：

```bash
uv run --locked python -m examples.recipes.list_detail
```

## 第一个爬虫：4 个业务方法

在 Bricks 里，一个标准的 `air.Spider` 爬虫就是把爬取过程拆成 **4 个清晰的方法**：

```mermaid
flowchart LR
    A["make_seeds：产出初始种子"] --> B["make_request：把种子转成 Request"]
    B --> C["下载器自动请求（curl_cffi / 内置重试）"]
    C --> D["parse：从 Response 提取数据"]
    D --> E["item_pipeline：清洗或写入存储"]
```

来看一个抓取 JSON 列表接口的完整例子：

```python
from bricks import Items, Request
from bricks.spider import air


class PagesSpider(air.Spider):
    """抓取 JSON 列表接口的前两页，并打印每条记录。"""

    def make_seeds(self, context: air.InitContext, **kwargs):
        """1. 产出初始种子：可返回 dict、list[dict] 或生成器（yield）。"""
        return [{"page": 1}, {"page": 2}]

    def make_request(self, context: air.Context) -> Request:
        """2. 根据当前种子构造 HTTP 请求。"""
        return Request("https://example.com/api/list", params=context.seeds)

    def parse(self, context: air.Context) -> Items:
        """3. 从响应中提取记录（可返回 Items、list[dict] 或 None）。"""
        rows = context.response.get("data.rows", [])
        return Items(rows)

    def item_pipeline(self, context: air.Context) -> None:
        """4. 处理或持久化记录；正常返回即视为该任务完成。"""
        for row in context.items:
            print(row)


if __name__ == "__main__":
    report = PagesSpider(concurrency=2).run()
    print("队列计数:", report.counts)
```

### 4 个方法分别负责什么？

| 方法 | 作用 | 返回值要求 | 不重写时的默认行为 |
| --- | --- | --- | --- |
| `make_seeds(context, **kwargs)` | 产出初始任务种子（`kwargs["record"]` 是断点恢复记录） | `None`、`dict`、`list[dict]` 或同步迭代器（支持 `yield`） | 不产出种子（配合外部已入队任务或 `submit` 使用） |
| `make_request(context)` | 把 `context.seeds` 转成 `Request` | `Request`（或其 `Awaitable`） | 直接执行 `Request(**context.seeds)` |
| `parse(context)` | 从 `context.response` 解析数据 | `Items`、`list[dict]` 或 `None`（表示本页无数据，等同空 `Items`）；不可 `yield` | 返回包含请求与响应快照的默认记录 |
| `item_pipeline(context)` | 落库、写文件或下游处理 | 必须返回 `None` | 什么都不做，直接确认任务完成 |

### 新手最容易踩的 3 个坑

1. **种子里有自定义字段时必须重写 `make_request`**：默认的 `make_request` 会执行 `Request(**context.seeds)`。如果种子是 `{"kind": "list", "url": "..."}`，不重写就会因为 `Request` 不认识 `kind` 参数而报错。
2. **种子必须是纯 JSON 数据**：因为种子会被序列化进入任务队列（内存/SQLite/Redis），只能放 `dict`、`list`、`str`、`int`、`float`、`bool`、`None`，不能塞 `Response`、数据库连接等对象。
3. **支持异步，但不支持异步生成器**：4 个方法都可以写成 `async def`，但除 `make_seeds` 可写同步生成器 `yield` 外，其他方法均不能写成生成器；如需高并发异步下载，只需传入 `AsyncCurlCffiDownloader()` 即可。

### 响应解析速查

拿到 `context.response` 后，日常 90% 的提取需求都可以直接用便捷方法完成（完整规则引擎见[第六章：独立解析与批量规则](06-parsers.md)）：

```python
response = context.response

# 1. CSS 提取（必须通过 output 或 attribute 明确输出类型，文本不自动 strip）
links = response.css("a.item", attribute="href")            # 返回 list，缺属性的位置为 MISSING
title = response.css_first("h1.title", output="text")       # 首项文本，未命中返回 None

# 2. XPath 提取
price = response.xpath_first("//span[@class='price']/text()", default="0")
count = response.xpath("count(//li)")

# 3. JSON 提取（get 使用 JMESPath；jsonpath 使用严格 JSONPath）
code = response.get("code")
rows = response.get("data.rows", [])                        # 缺失或为 null 时返回默认值 []
ids = response.jsonpath("$.data[*].id")

# 4. 正则提取
token = response.re_first(r'token="(\w+)"', group=1)

# 5. 批量结构化提取（支持嵌套、笛卡尔积、默认值、前后处理）
from bricks.parsers import Rows

records = response.extract(
    "json",
    Rows("data.rows", {"id": "id", "title": "name"}),
)
```

## 派生子任务：列表页 + 详情页 + 翻页

真实爬虫几乎都需要“抓完一页再抓下一页”或“列表页抓到链接后抓详情页”。在 Bricks 里，只需要在 `parse`（或任意回调）里调用 **`context.submit(...)`** 提交新种子，用种子里的字段（例如 `kind`）区分页面类型即可：

```python
from urllib.parse import urljoin

from bricks import Items, Request
from bricks.spider import air


class ShopSpider(air.Spider):
    """列表页派生详情页与下一页，详情页输出商品记录。"""

    def make_seeds(self, context: air.InitContext, **kwargs):
        return {"kind": "list", "url": "https://example.com/shop/list?page=1"}

    def make_request(self, context: air.Context) -> Request:
        return Request(context.seeds["url"])

    def parse(self, context: air.Context) -> Items | None:
        response = context.response
        if context.seeds["kind"] == "list":
            # 1. 提交所有详情页
            for href in response.css("a.item", attribute="href"):
                context.submit({"kind": "detail", "url": urljoin(response.url, href)})
            # 2. 提交下一页
            next_href = response.css_first("a.next", attribute="href")
            if next_href:
                context.submit({"kind": "list", "url": urljoin(response.url, next_href)})
            return None  # 列表页不产出数据记录

        # 详情页：提取结构化字段
        return Items(
            [
                {
                    "url": response.url,
                    "name": (response.css_first("h1.name", output="text") or "").strip(),
                    "price": response.css_first("span.price", output="text"),
                }
            ]
        )

    def item_pipeline(self, context: air.Context) -> None:
        print("保存商品:", context.items.to_list())
```

关于 `context.submit(*seeds, id=None, options=None, affinity="current")` 需要知道的三件事：

- **自动按内容去重**：每个种子默认根据内容生成稳定的 SHA-256 任务 ID，同一个详情链接在多个列表页重复出现时，不会被抓取两次。
- **默认延续当前会话（`affinity="current"`）**：子任务持久化后优先在当前执行槽（Slot）继续运行，登录拿到的 Cookie 会自然带到详情页；如果想让大量子任务分散给其他并发 Slot 或其他机器的 Worker 一起抓，传 `affinity="any"`。
- **支持一次提交多个种子**：`context.submit(seed1, seed2)`，也可以按任务覆盖选项 `context.submit(seed, options={"crawler.retry.max": 2})`。

### 6 个本地可运行的常见场景配方

仓库里的 [examples/recipes/](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/) 提供了 6 个拿来就能跑的完整脚本，覆盖最高频的业务需求：

| 场景 | 源码 | 运行命令 |
| --- | --- | --- |
| 列表页 + 详情页分派 | [list_detail.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/list_detail.py) | `uv run --locked python -m examples.recipes.list_detail` |
| 翻页抓取 | [pagination.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/pagination.py) | `uv run --locked python -m examples.recipes.pagination` |
| 先登录再抓取（保留会话 Cookie） | [login_session.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/login_session.py) | `uv run --locked python -m examples.recipes.login_session` |
| 自定义成功判断与重试规则 | [retry_rules.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/retry_rules.py) | `uv run --locked python -m examples.recipes.retry_rules` |
| 幂等写入 SQLite 数据库 | [sqlite_storage.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/sqlite_storage.py) | `uv run --locked python -m examples.recipes.sqlite_storage` |
| 配置式爬虫（`form.Spider`） | [form_spider.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/form_spider.py) | `uv run --locked python -m examples.recipes.form_spider` |

## 运行与看懂 RunReport

调用 `spider.run()` 会自动完成“初始化种子 -> 并发消费 -> 排空队列 -> 关闭资源”的完整生命周期，并返回一个 `RunReport` 摘要：

```python
spider = ShopSpider(
    concurrency=4,
    options={"crawler.retry.max": 3},
)
report = spider.run(timeout=60)

print("队列统计:", report.counts)      # 例如: {"pending": 0, "leased": 0, "acked": 12, "dead": 1}
print("拒绝分类:", report.rejected)    # 例如: {"failure": 1} 或 {"retries_exhausted": 1}
print("失败详情:", report.rejections)  # 最近 20 条 "<任务ID>: <失败信息>"
```

使用 `run()` 时记住这 4 点：

1. **一次性实例**：`run()` 结束后实例会被关闭且不可重复打开，想再跑一次直接新建一个 `Spider(...)`。
2. **单项失败不中断整体**：单个任务被业务拒绝（`Failure`）或重试耗尽会进入死信（`dead`），其余任务照常跑完，`run()` 正常返回报告。
3. **严格模式**：如果你希望存在任何被拒绝任务时在排空后抛出 `RejectedTasksError`（比如用于定时任务告警或 CI），设置 `options={"spider.run.strict": True}`。
4. **断点续跑**：默认使用内存队列，进程退出任务即消失；如需断电重启续跑或多进程共享队列，注入 `SqliteTaskQueue` 或 `RedisTaskQueue`（见[第七章：任务队列](07-task-queues.md)）。

## 用 survey 快速调试解析规则

写新站点时，经常只想拿一两条种子测试一下下载和 `parse` 写得对不对，不想执行 `make_seeds` 全量扫库，也不想触发默认的 `item_pipeline` 落库。这时用 **`survey`** 最省事：

```python
# 1. 只提取关心的字段（返回字典列表）
results = ShopSpider().survey(
    {"kind": "detail", "url": "https://example.com/shop/item/1"},
    extract=["seeds", "items"],
    timeout=30,
)
for row in results:
    print("种子:", row["seeds"])
    print("解析结果:", row["items"].to_list())

# 2. 不传 extract 时，直接返回每个已完成任务的 Context 列表
contexts = ShopSpider().survey({"kind": "list", "url": "https://example.com/shop/list"})
for ctx in contexts:
    print(ctx.response.status_code, len(ctx.items))
```

> **注意**：`survey` 会真实发起网络请求，并执行你手动注册的 Hook 插件以及 `context.submit` 派生的子任务；它跳过的是 `make_seeds` 和默认的 `item_pipeline`。另外，若传入外部共享队列，`survey` 也会消费队列中已有任务，调试时建议使用默认内存队列。

## 用流程信号控制重试与终止

日常爬虫常会遇到各种业务异常：接口返回 `200` 但内容是“操作频繁请稍后”、页面提示已下架需要直接放弃、或者发现数据为空无需继续。

在 Bricks 里，不需要记一堆返回值约定，直接**抛出 `bricks.signals` 里的信号**即可：

```python
from bricks import hooks, signals
from bricks.spider import air


class GuardedSpider(air.Spider):
    """演示在 Hook 和业务方法中抛出信号控制流程。"""

    @hooks.on(hooks.AFTER_REQUEST)
    def check_anti_bot(self, context: air.Context) -> None:
        """下载完成后检查响应内容。"""
        text = context.response.text
        if "请稍后再试" in text or "验证码" in text:
            # 触发重试：延迟 1 秒，消耗一次重试预算
            raise signals.Retry("命中限流或验证码", delay=1)
        if "该商品已下架" in text:
            # 提前正常结束该任务，不再进入 parse 和 item_pipeline
            raise signals.Success()

    def parse(self, context: air.Context) -> Items | None:
        data = context.response.get("data")
        if data is None:
            # 明确标记业务失败：直接进入死信（dead），不再重试
            raise signals.Failure("接口返回空 data")
        return Items([data])
```

最常用的三个信号：

| 信号 | 含义 | 可使用位置 |
| --- | --- | --- |
| `signals.Retry(reason="", delay=None)` | 触发图内重新下载，消耗一次重试计数 | `AFTER_MAKE_REQUEST`、`BEFORE_REQUEST`、下载阶段、`AFTER_REQUEST` |
| `signals.Success()` | 提前正常结束当前任务并确认（ACK） | 任意图内业务方法或 Hook |
| `signals.Failure(reason)` | 业务拒绝当前任务，写入死信（`dead`） | 任意图内业务方法或 Hook |

更多信号（`Skip`、`Pass`、`Wait`）与全部 19 个插槽位置，见[第十二章：Hook 节点与 signals](12-hooks-and-signals.md)。

## 高频配置项与默认行为

`Spider` 的构造参数保持极简，只保留最核心的资源参数（`concurrency`、`downloader`、`task_queue`、`queue_name`、`proxy`、`forever`、`slots`、`options`、`limits`、`plugins`），其余行为开关统一写在 `options` 字典里：

```python
spider = ShopSpider(
    concurrency=4,
    options={
        # crawler.* 会随任务持久化，也可在 context.submit(..., options=...) 里按单个任务覆盖
        "crawler.retry.max": 3,
        "crawler.retry.delay": 1.0,
        "crawler.fingerprint.impersonate": "chrome",
        # spider.* 只属于当前爬虫实例，不写入任务队列
        "spider.response.ok": "response.get('code') == 0",
        "spider.run.strict": False,
    },
)
```

### 最常用的配置键速查

| 配置键 | 默认值 | 说明 |
| --- | --- | --- |
| `crawler.retry.max` | `5` | 首次下载失败后的额外重试次数；耗尽后任务进入死信 |
| `crawler.retry.delay` | `0` | 每次重试前的默认等待秒数（信号里指定 `delay` 时以信号为准） |
| `crawler.fingerprint.impersonate` | `None` | 为支持的下载器（如 `curl_cffi`）指定 TLS 浏览器指纹，如 `"chrome"` |
| `crawler.proxy.rotate` | `True` | 下载失败重试时是否自动丢弃已用代理并换新代理 |
| `spider.response.ok` | `None` | 自定义成功判断表达式（可信 Python 字符串），返回假值时触发重试 |
| `spider.session.reuse` | `True` | 是否为每个并发 Slot 自动创建并复用下载会话（保持 Cookie 与连接池） |
| `spider.run.strict` | `False` | 设为 `True` 时，队列排空后若存在被拒绝任务会抛出 `RejectedTasksError` |

> **安全提醒**：`spider.response.ok` 与 `spider.response.scripts` 会执行 Python 代码，只能写在你的受信任源码里，严禁拼接来自外部用户输入或不可信队列的数据。任务级 `options` 禁止携带 `spider.*` 键。

### 开箱即用的默认行为

在你不做任何额外配置时，`air.Spider` 已经为你装配了以下默认策略：

- **自动 HTTP 状态校验（`After.bypass`）**：
  - `2xx`：视为通过，继续进入 `parse`；
  - `-1`（网络超时/断连）、`429`、`5xx`：自动抛出 `signals.Retry` 重试；
  - 其余状态码（如 `403`、`404`）：抛出 `signals.Failure` 拒绝任务并写入死信；
  - 配置了 `spider.response.ok` 后，表达式结果为假时自动重试。
- **自动会话复用与 Cookie 保持**：
  - 裸用 `DownloadNode()` 时每次请求是独立临时会话（不保 Cookie）；
  - 使用 `air.Spider` 且使用默认 `curl_cffi`（或其他支持会话的同步/异步下载器）时，框架会自动按 `concurrency` 为每个 Slot 创建按代理隔离的会话，服务端下发的 `Set-Cookie` 会在同 Slot 后续请求中自动携带。
  - 若使用异步下载器（如 `AsyncCurlCffiDownloader()`），同样自动装配异步会话；注意在 `async def` 回调里执行阻塞 I/O（如写本地数据库）时应使用 `await asyncio.to_thread(...)`，示例见 [async_spider.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/async_spider.py)。
- **网络错误不崩溃**：连接失败、超时等网络异常会转为 `Response(status_code=-1, error=...)`，由重试机制接管；HTTP 4xx/5xx 保留为正常 `Response`；编程错误、配置错误与取消信号则直接向上传播，不会静默吞掉。

## 下一步读什么？

按你的实际需求直接跳转到对应章节：

- **想用更少的模板代码声明多步骤流程**：[第十三章：配置式爬虫](13-form-spider.md)
- **想搞懂请求体、cURL 导入导出、Cookie 与 Items 清洗**：[第二章：爬虫领域模型](02-crawler-models.md)
- **需要换下载器、调 TLS 指纹或用 Playwright/Camoufox 渲染页面**：[第三章：爬虫下载](03-crawler-download.md) · [第四章：浏览器下载](04-browser-download.md)
- **需要提取复杂嵌套 HTML / JSON、规格笛卡尔积组合**：[第六章：独立解析与批量规则](06-parsers.md)
- **需要断点续跑、SQLite/Redis 持久化与多机分布式**：[第七章：任务队列](07-task-queues.md) · [第八章：Air 爬虫基类](08-air-spider.md)
- **需要现成的 CSV/SQLite/Mongo/Redis 读写插件、翻页或代理池**：[第九章：领域插件](09-domain-plugins.md) · [第十章：代理管理](10-proxies.md)
