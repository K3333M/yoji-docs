---
description: "bricks.spider.air.Spider 是 Bricks 的主力代码式爬虫框架。它把下载器、任务队列、Slot 会话隔离、有界重试、插件插槽和 Interlace 编排图组装成一个开箱即用的基类——你只需专注于业务方法，其余工程细"
---

# 第八章：Air 爬虫基类

`bricks.spider.air.Spider` 是 Bricks 的主力代码式爬虫框架。它把下载器、任务队列、Slot 会话隔离、有界重试、插件插槽和 Interlace 编排图组装成一个开箱即用的基类——你只需专注于业务方法，其余工程细节交给框架。

先运行仓库自带的端到端示例体验完整流程（本地演示站点 + 列表分页 + 详情去重 + SQLite 幂等写入，源码见 [examples/air_spider.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/air_spider.py)）：

```bash
uv run --locked python -m examples.air_spider --output products.sqlite3
```

---

## 构造参数与核心业务方法

### 1. 构造 `Spider`

构造参数刻意保持极简，只保留并发与资源参数，其余行为开关统一写在 `options` 点分配置里：

```python
from bricks.downloaders.curl_cffi import AsyncCurlCffiDownloader
from bricks.queues.sqlite import SqliteTaskQueue
from bricks.spider import air

queue = SqliteTaskQueue("tasks.sqlite3", "news-run-1")
spider = NewsSpider(
    concurrency=4,
    downloader=AsyncCurlCffiDownloader(impersonate="chrome"),
    task_queue=queue,
    queue_name="news-run-1",
    proxy=None,
    forever=False,
    options={
        "crawler.retry.max": 3,
        "crawler.retry.delay": 1,
        "spider.response.ok": "response.get('code') == 0",
        "spider.run.strict": False,
    },
)
```

| 构造参数 | 默认值 | 说明 |
| --- | --- | --- |
| `concurrency` | `1` | 当前进程的并发消费数 |
| `downloader` | 默认同步 `curl_cffi` | 同步或原生异步下载器实例（实现 `fetch`） |
| `task_queue` | 独立 `MemoryTaskQueue` | 遵循 `TaskQueue` 协议的任务存储（如 SQLite/Redis） |
| `queue_name` | 队列名或类全名 | 队列与图名称前缀；注入 `task_queue` 时必须等于 `task_queue.name` |
| `proxy` | `None` | 固定代理字符串、`ProxyProvider` 或 `Manager`（请求显式代理优先） |
| `forever` | `False` | `True` 时队列为空仍持续等待消费，直到外部 `close()` |
| `options` | `None` | 点分配置：`spider.*` 为实例配置，其余（含 `crawler.*`）为任务默认执行配置 |
| `limits` | `None` | 单种子消费执行的 `interlace.spi.ExecutionLimits` |
| `plugins` | `()` | 安装到自建 `Runtime` 的 Interlace 插件（如指标聚合，不能提供任务后端） |
| `slots` | `None` | 外部借用的 `SlotProvider`（资源归调用方管理；注入后 Air 不再自动建会话） |

### 2. 业务方法契约

| 方法 | 职责与返回值 | 同步 / 异步与边界 |
| --- | --- | --- |
| `make_seeds(context, **kwargs)` | 产出初始种子；`kwargs["record"]` 是断点恢复字典。可返回 `None`、单个 `dict`、`list[dict]` 或同步迭代器（`yield`） | 可写 `async def`，但**不支持异步生成器** |
| `make_request(context)` | 返回 `Request`；默认执行 `Request(**context.seeds)`（含非 Request 字段如 `kind` 时会报 `TypeError` 并提示重写） | 支持 `def` / `async def` |
| `parse(context)` | 返回 `Items`、`list[dict]` 或 `None`（规范为空 `Items`）；默认返回请求与响应快照 | 支持 `def` / `async def`；**不可 `yield`**（用 `return Items(...)` 或 `context.submit()`） |
| `item_pipeline(context)` | 持久化 `context.items`，正常返回 `None` 即继续后置插槽并确认交付；默认为空操作 | 支持 `def` / `async def` |
| `is_proxy_error(context)` | 同步返回 `bool`，判断上次下载失败是否由代理导致；命中时先消耗独立预算 `crawler.proxy.retry` | 仅同步 |

{% hint style="warning" %}
**异步阻塞提醒**：所有 Slot 的 `async def` 回调与异步下载共享同一个事件循环。在 `async def` 方法里做阻塞操作（如同步写 SQLite、`time.sleep`、阻塞磁盘/网络 I/O）会卡住其他 Slot，请使用 `await asyncio.to_thread(blocking_fn, ...)`（参考 [examples/async_spider.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/async_spider.py)）。
{% endhint %}
>
> **异常诊断增强**：业务方法或 Hook 抛出的普通异常保持原类型传播（图执行包装为 `ExecutionError`，原异常为 `__cause__`），并自动追加注记 `bricks.spider: raised in <Spider>.<方法>`（3.11+ 在回溯中直接显示，3.10 存于 `__notes__`）；`Failure`、取消与超时等执行控制异常不追加注记。

---

## 场景 1：上下文 `Context`、Slot 共享资源与附加下载

消费过程中，每个任务拥有独立的 `air.Context`（内置上下文均使用 `__slots__`），包含常用属性：`seeds`、`request`、`response`、`items`、`local`（单种子执行期可变字典）、`is_call`（是否处于同步调用图）、`target`、`task_queue`、`queue_name`、`phase`、`attempt`（实际下载次数）、`retries`（已消耗重试次数）、`proxy_retries`、`max_retry`、`ok_rule`、`crawler_options`。

> **`context.local` vs `slot_set`/`slot_get` vs `context.seeds`**：
> - `context.local`（`dict[str, Any]`）：同一种子本次图执行的各阶段、Hook 与重试回路之间共享任意 Python 对象（如计时器、已解码中间对象），**不参与 JSON 序列化、不随 `submit()` 传给子任务、不跨 Slot 残留**，`ERROR_OCCURRED` 中可通过 `hook_ctx.source.local` 读取。
> - `slot_set` / `slot_get`：跨任务保存在当前长期 `Slot` 内的共享资源（如登录态、连接句柄）。
> - `context.seeds`：严格 JSON 业务种子，跨进程持久化并参与稳定 `Work.id` 计算。

### 1.1 在同一个 Slot 内共享登录态或令牌（`slot_set` / `slot_get`）

当 `concurrency=4` 时，框架维护 4 个长期逻辑 `Slot`。你可以把登录拿到的 token 或自定义客户端放进当前 Slot，同 Slot 后续任务都能复用，不同 Slot 互不干扰（不绑定 OS 线程）：

```python
from bricks import Request
from bricks.spider import air


class TokenSpider(air.Spider):
    def make_request(self, context: air.Context) -> Request:
        token = context.slot_get("api_token")
        if token is None:
            # 1. 使用 context.fetch 立即发起一个附加请求换取 token（复用当前 Slot 会话与代理路由）
            resp = context.fetch(Request("https://example.com/auth/token", method="POST"))
            token = resp.get("token")
            context.slot_set("api_token", token)  # nx=True 可实现仅不存在时写入

        return Request(
            context.seeds["url"],
            headers={"Authorization": f"Bearer {token}"},
        )
```

> **`context.fetch(request)` / `await context.afetch(request)` 说明**：
> - 复用当前 Spider 的下载节点与 Slot 会话（含会话 Cookie），适合在解析或落库前补充请求。
> - **不经过**请求 Hook 插槽、代理插件、UA 插件或自动重试，也不触发 `NODE_INSPECT` / `crawler_metrics`；想沿用主请求代理时需显式设置 `request.proxy = context.request.proxy`。
> - 同步下载器用 `context.fetch`，异步下载器用 `await context.afetch`，混用报 `TypeError`。

### 1.2 在深层辅助函数中获取当前上下文（`get_context()`）

在业务方法或 Hook 实际执行期间，无需层层传参，随时可通过 `ContextVar` 获取当前上下文（回调结束立即还原，跨 `await` 安全隔离）：

- 消费阶段：`air.Context.get_context()`
- 初始化阶段：`air.InitContext.get_context()`
- 生命周期/领取/错误边界：`air.HookContext.get_context()`

### 1.3 自定义代理错误判定（`is_proxy_error`）

默认 `is_proxy_error` 在 `status_code == -1`、请求带代理、且异常 MRO 含 `ProxyError` 或去 URL 后的错误文本含 `proxy`（如 curl 代理隧道 407）时返回 `True`，命中后优先消耗 `crawler.proxy.retry`（默认 5），不消耗宝贵的 `crawler.retry.max` 业务重试次数。可按需重写：

```python
class CustomProxySpider(air.Spider):
    def is_proxy_error(self, context: air.Context) -> bool:
        err = context.response.error
        return err is not None and "tunnel" in str(err).lower()
```

---

## 场景 2：提交子任务与跨图事件

### 2.1 `context.submit`：`affinity="current"` vs `"any"`

```python
# 1. 默认 affinity="current"：原子持久化 + 本地优先延续当前 Slot（保持 Cookie / Slot 状态）
context.submit({"kind": "detail", "url": detail_url})

# 2. affinity="any"：只批量原子入队（put_many），允许任意 Slot 或其他机器 Worker 并行领取
context.submit(
    {"kind": "detail", "url": url1},
    {"kind": "detail", "url": url2},
    affinity="any",
)

# 3. 显式业务 ID（仅限单种子）与单任务覆盖配置
context.submit(
    {"kind": "detail", "url": detail_url},
    id="article:123",
    options={"crawler.retry.max": 2, "crawler.session.reuse": False},
)
```

- 两种亲和性都会**先持久化并按 `Work.id` 去重**，返回 `list[Work]`。
- `context.submit` 是同步存储 I/O：在 `async def` 回调里批量提交到网络 Redis 时，建议用 `await asyncio.to_thread(context.submit, ...)` 避免短暂阻塞共享事件循环。
- 也可以在爬虫外部通过 `spider.submit(*seeds, id=None, options=None)` 随时往队列投放种子（无 `affinity`，经 `put_many` 按块原子入队）。

### 2.2 跨图事件 `context.emit`

如果你在自有 `Runtime` 里额外注册了下游 Graph，可以通过 `context.emit("detail.parse", payload, affinity="current" | "any")` 发送跨图事件。目标路由需显式注册，且按 Interlace 契约跨图事件不继承源 `options`。

---

## 场景 3：扩展内置插件与注册 Hook

`Spider.install()` 在实例首次打开时自动执行一次，默认注册 `Before.set_proxy`、`Before.fake_ua`、`After.show_response`、`After.conditional_scripts` 和 `After.bypass`。

你可以重写 `install()`（调用 `super().install()` 保留默认能力）或在打开前调用 `spider.use(...)`，也可以用 `@hooks.on(...)` 装饰类方法：

```python
from bricks import hooks
from bricks.plugins import on_request
from bricks.spider import air


def is_api_ok(context: air.Context) -> bool:
    """自定义成功判断：返回 False 自动触发 Retry。"""
    return context.response.status_code == 200 and context.response.get("code") == 0


class MySpider(air.Spider):
    def install(self) -> None:
        super().install()
        # index 越小越先执行：日志打印 (-10) 应排在可能中断插槽的校验 (0) 之前
        self.use(
            hooks.AFTER_REQUEST,
            {"func": on_request.After.show_response, "kwargs": {"handle": print, "fmt": 0}, "index": -10},
            {"func": on_request.After.bypass, "kwargs": {"ok": is_api_ok}, "index": 0},
        )
```

> 所有 Hook 阶段与信号路由规则见[第十二章：Hook 节点与 signals](12-hooks-and-signals.md)。注意：`use()` 必须在打开实例之前调用（在 `BEFORE_START` 回调或打开之后调用会抛 `RuntimeError`）。

---

## 场景 4：多种运行模式、常驻消费与手动调试 `survey`

### 4.1 生产与消费分离（单机 & 分布式）

```python
# 1. 一体化运行：先初始化种子再消费（多机同时跑 mode="all" 时由初始化租约保证仅一台生产）
report = MySpider(task_queue=queue, queue_name=queue.name, concurrency=4).run("all")

# 2. 只生产种子，不消费（init 模式不接受 timeout）
init_report = MySpider(task_queue=queue, queue_name=queue.name).run("init")

# 3. 只消费已有任务（支持 forever=True 常驻监听，直到外部调用 close()）
worker_report = MySpider(task_queue=queue, queue_name=queue.name, concurrency=8).run("spider", timeout=300)

# 4. 在同一个上下文内分阶段执行
with MySpider(task_queue=queue, queue_name=queue.name) as spider:
    spider.run_init()
    report = spider.run_spider(timeout=300)
```

- `run` / `run_all` / `run_init` / `run_spider` 均返回 `RunReport(initialization, counts, rejections, rejected)`。
- 业务拒绝（`Failure` 或重试耗尽）会写入死信并计入 `report.rejected`（有界分类 `failure` / `retries_exhausted`）及 `report.rejections`（最近 20 条详情），不中断其他任务。设 `options={"spider.run.strict": True}` 时，会在排空队列后抛出携带报告的 `RejectedTasksError`。
- 确认失败原因后可随时 `spider.task_queue.revive_dead(100)` 批量复活重跑。

### 4.2 用 `survey` 快速调试（跳过初始化与默认存储）

```python
results = MySpider(concurrency=2).survey(
    {"url": "https://example.com/list"},
    extract=["seeds", "response", "items"],  # 省略或传空序列则直接返回 Context 列表
    timeout=60,
)
for r in results:
    print(r["seeds"], r["items"].to_list())
```

本地命令行体验：`uv run --locked python -m examples.air_spider --survey`。
注意：`survey` 要求新实例且 `forever=False`，结束后自动关闭；它跳过 `make_seeds` 和默认 `item_pipeline`，但会真实执行网络请求、自定义插件与派生子任务（返回的 `Context` 仅用于读取结果，不是可继续执行或复用会话的句柄）。

---

## 同步调用与 RPC 服务

除了队列批量抓取，`air.Spider` 在打开时还会自动注册一张 **`<queue_name>.call`** 同步调用图（名称见 `spider.call_graph_name`），让你能把同一套爬虫解析逻辑直接变成**函数调用**或 **HTTP / JSON-RPC 微服务**！

### 1. 进程内同步调用：`spider.call()`

```python
with MySpider(concurrency=2) as spider:
    result = spider.call(
        {"url": "https://example.com/item/1"},
        options={"crawler.retry.max": 1},
    )
    print(result["response"]["status_code"], result["items"])
```

- `call(seed, *, options=None)` 复用当前实例的 `SlotPool` 和会话 Cookie，跳过默认 `item_pipeline`，保留下载、重试、解析与前后插件。
- 返回可 JSON 化的摘要字典：`seeds`、`request`（`method`/`url`）、`response`（`status_code`/`url`/`text`）、`items`、`attempts`、`retries`（提前 `Success` 未产生的部分为 `None`）。
- 没有根 `Work`、不 ACK、不写死信，异常原样抛出；`call()` 会隐式 `open()` 但不会自动关闭，请配合 `with Spider(...)` 或显式 `close()` 使用。
- 调用期间 `context.submit(..., affinity="current")` 与 `context.emit(..., affinity="current")` 会抛 `RuntimeError`（请改用 `affinity="any"` 持久化入队）；`form` 爬虫推进后续段时一律按 `any` 入队，`call()` 只执行当前段。

### 2. 一行启动 HTTP / JSON-RPC 服务：`spider.serve()`

先安装 `service` extra：

```bash
pip install "bricks-py[service]"
```

然后直接启动服务（支持可选 `metrics` 导出 Prometheus 指标）：

```python
from interlace.metrics import Metrics
from bricks.plugins.metrics import crawler_metrics

metrics = Metrics()
spider = MySpider(concurrency=4, plugins=[metrics.plugin, crawler_metrics])
# 监听非回环地址时必须设置 token
spider.serve(host="127.0.0.1", port=8000, token="my-secret", metrics=metrics)
```

`serve()` 完整签名与默认值：

```python
def serve(
    self,
    *,
    host: str = "127.0.0.1",
    port: int = 8000,
    token: str | None = None,
    allowed_hosts: Sequence[str] | None = None,
    allowed_options: Sequence[str] = (
        "crawler.retry.max",
        "crawler.fingerprint.impersonate",
        "crawler.proxy.rotate",
        "crawler.proxy.retry",
    ),
    max_active_executions: int = 128,
    metrics: Metrics | None = None,
) -> None: ...
```

暴露的接口（仅暴露 `<queue_name>.call`，`<queue_name>.init` 与 `<queue_name>.crawl` 对外不可调用且返回 404）：

| 接口 | 用法说明 |
| --- | --- |
| `POST /api/call` | `{"graph": "<queue>.call", "inputs": {"seeds": {...}}, "options": {...}}` |
| `POST /rpc` | JSON-RPC 方法 `graph.call` |
| `GET /metrics` | 传入 `metrics` 参数时暴露指标端点（见[第九章：指标插件](09-domain-plugins.md#指标插件)） |

- 服务运行期间同时运行队列消费者，其他线程调用 `spider.close()` 会经 `GraphService.stop` 优雅停服并排空后关闭实例。
- 远程 `options` 仅放行 `allowed_options` 白名单（其他键返回 `422 InvalidRequestError`）；由于 `spider.response.ok` / `spider.response.scripts` 是实例配置，远程调用无法注入任何 Python 代码。

---

## 参考手册：图结构、配置清单、资源生命周期与内部模块

### 三张业务 Graph 结构

```mermaid
flowchart LR
    subgraph Init["初始化图 (queue.init)"]
        I1["before_make_seeds"] --> I2["make_seeds"] --> I3["after_make_seeds"] --> I4["next_seed"]
        I4 --> I5["before_put_seeds"] --> I6["submit"] --> I7["after_put_seeds"] --> I8["checkpoint"] --> I4
    end

    subgraph Crawl["消费图 (queue.crawl) 与调用图 (queue.call)"]
        C1["before_make_request"] --> C2["make_request"] --> C3["after_make_request"]
        C3 --> C4["before_request"] --> C5["download"] --> C6["after_request"]
        C6 -->|正常| C7["before_parse"] --> C8["parse"] --> C9["after_parse"]
        C9 --> C10["before_pipeline"] --> C11["pipeline / survey_pipeline"] --> C12["after_pipeline"] --> C13["complete"]
        C6 -->|Retry| R1["retry 预算"] --> R2["before_retry"] --> R3["after_retry"] --> R4["retry_wait"] --> C4
        C6 -->|Success| C13
    end
```

- **空插槽自动省略优化**：打开时固定回调快照后，没有任何回调的插槽不会生成 `HookNode`，前后节点直接相连（减少约一半节点 firing），`NODE_INSPECT` 与 `max_steps` 仅计入实际装配的节点。
- **`build_init_graph()` / `build_crawl_plan(survey=False, call=False)` / `build_graphs()` / `build_call_graph()`**：须在 `open()` 之后调用（之前报 `RuntimeError`）；`build_crawl_plan` 从共享定义选择正式存储分支或无默认存储分支并校验完整出口。

### `options` 完整配置清单

| 配置键 | 默认值 | 归属 | 说明 |
| --- | --- | --- | --- |
| `spider.run.strict` | `False` | 实例 | `True` 时排空后若有业务拒绝抛出 `RejectedTasksError` |
| `spider.init.timeout` | `None` | 实例 | 单次初始化执行超时秒数 |
| `spider.queue.lease` | `30` | 实例 | 交付租约与初始化租约秒数 |
| `spider.queue.poll` | `0.05` | 实例 | 队列空轮询间隔秒数（本进程提交与完成立即唤醒） |
| `spider.session.reuse` | `True` | 实例 | 是否自动按 Slot 装配 `ProxySessions` / `AsyncProxySessions` |
| `spider.session.proxies` | `4` | 实例 | 自动会话模式下每 Slot 最大代理会话数（LRU 淘汰） |
| `spider.response.ok` | `None` | 实例 | 可信 Python 成功规则（表达式或条件映射），`context.ok_rule` 读取 |
| `spider.response.scripts` | `{}` | 实例 | 可信 Python 条件脚本映射（供 `After.conditional_scripts`） |
| `crawler.session.reuse` | `True` | 任务 | 是否复用当前 Slot 会话 |
| `crawler.fingerprint.impersonate` | `None` | 任务 | 请求级浏览器 TLS 指纹名称 |
| `crawler.retry.max` | `None`（回退 form 段级再回退 `5`） | 任务 | 额外重试预算（下载前 `Retry` 也计入） |
| `crawler.retry.delay` | `0` | 任务 | 默认重试等待秒数（`Retry(delay=...)` 优先） |
| `crawler.proxy.rotate` | `True` | 任务 | 重试时 `set_proxy` 是否弃用已用代理并换新 |
| `crawler.proxy.retry` | `5` | 任务 | 代理错误不消耗 `crawler.retry.max` 的独立重试上限 |
| `crawler.form.stage` | `0` | 任务 | `form.Spider` 当前步骤段号 |

### 自动会话、线程模型与关闭顺序

- **线程模型**：同步和异步自动会话的线程数均约等于 `concurrency`（同步回调占工作线程，异步下载与 `async` 回调共享事件循环）；异步自动会话的收益是连接复用且网络等待不占用工作线程。
- **关闭顺序**：① 停止 `QueueBackend` 领取并排空本地交付 → ② 等待运行入口与在途 `call()` 结束（关闭后拒绝新调用）→ ③ 执行同步 `BEFORE_CLOSE` 边界钩子（从未成功打开的实例跳过；此时 `spider.runtime` 仍可读，不应操作异步会话）→ ④ 若存在已建异步自动会话，在同一 `Runtime` 上临时注册 `<queue_name>.cleanup` 单节点清理图，于共享事件循环内逆序 `aclose`（从未建会话则为空操作）→ ⑤ 关闭自建 `Runtime` → ⑥ 归还自建 Slot 中的托管代理并关闭自建 `SlotPool`。多个清理失败时抛出首个，其余记录在 `__notes__`。
- **禁止重入**：不得在自身业务或插件回调内调用 `run`/`open`/`close` 等阻塞生命周期方法；外部注入的 `SlotPool`、显式会话与 Redis 客户端由调用方在停止爬虫后关闭。
- **多机初始化等待**：`run()`/`run_all()` 发现其他 Worker 持有初始化租约时，仅读 `initialization()` 快照并指数退避（上限 `min(1s, lease/3)`），约每 `lease/3` 才重申一次以接管过期租约。

### 内部模块分工

公开 API 集中在 `bricks.spider.air`，内部按职责拆分为遵守 800 行与圈复杂度 ≤ 10 的模块，全部依赖统一内部协议 `bricks.spider._host.SpiderHost`：

| 模块 | 职责 |
| --- | --- |
| `_lifecycle` / `_cleanup` / `_async_cleanup` | `open`/`close` 生命周期、主异常保留与异步会话清理图 |
| `_runner` / `_initialization` / `_entrypoints` | `run*` 排空调度、初始化租约与断点、`call`/`serve`/`survey` |
| `_graphs` / `_nodes` / `_init_nodes` / `_firing` | 图装配、各阶段独立节点、信号转换与统一 firing 逻辑 |
| `_registry` / `_boundary` / `_config` / `_submission` | Hook 注册固定、非图边界插槽、参数校验与稳定 Work 构造 |
| `_factories` / `_resources` / `_report` / `_state` / `_rejections` | Context 工厂、Slot/会话/代理资源、`RunReport`、载体与拒绝统计 |
| `_form_models` / `_form_plan` | `form.Spider` 声明模型与步骤段编译 |

### 分布式验证

```bash
BRICKS_TEST_REDIS_URL=redis://127.0.0.1:6379/0 uv run --locked pytest tests/crawler/spider/test_air_lifecycle.py -q
```
