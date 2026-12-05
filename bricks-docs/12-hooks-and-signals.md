---
description: "写爬虫时，除了主干的“构造请求 → 下载 → 解析 → 存储”，你一定还要处理大量横切逻辑：加签名头、挂代理、打日志、命中本地缓存直接跳过下载、遇到限流延迟重试、统计错误告警、启停资源初始化……"
---

# 第十二章：Hook 节点与 signals

写爬虫时，除了主干的“构造请求 → 下载 → 解析 → 存储”，你一定还要处理大量横切逻辑：加签名头、挂代理、打日志、命中本地缓存直接跳过下载、遇到限流延迟重试、统计错误告警、启停资源初始化……

在 Bricks 中，这些横切扩展由两套极简机制协作完成：
1. **Hook 节点（`bricks.hooks`）**：把有回调的阶段装配成图内真正的独立 `HookNode`（空插槽自动省略，零开销）。
2. **显式流程信号（`bricks.signals`）**：用 `raise signals.Retry()` 等异常清晰地打断回调并切换到声明好的图分支，不靠隐晦的返回值或全局标志位。

```mermaid
flowchart LR
    Before["before_request HookNode"] --> Download["download"]
    Download --> After["after_request HookNode"]
    After -->|正常继续| Parse["before_parse HookNode"]
    After -->|Retry| Budget["retry 预算检查"]
    Budget --> BR["before_retry HookNode"]
    BR --> AR["after_retry HookNode"]
    AR --> Wait["retry_wait"]
    Wait --> Before
    After -->|Success| Complete["complete"]
    Before -.->|Skip + 提供 response| After
```

---

## 场景 1：两种注册方式（`@hooks.on` 装饰器 vs `spider.use`）

### 方式 A：在子类方法上用 `@hooks.on`

最适合当前爬虫专用的逻辑，支持实例方法、`@staticmethod`、`@classmethod` 和子类重写覆盖：

```python
from bricks import hooks, signals
from bricks.spider import air


class AntiBotSpider(air.Spider):
    @hooks.on(hooks.BEFORE_REQUEST, index=10)
    def sign_request(self, context: air.Context) -> None:
        """下载前为请求加上自定义签名头。"""
        context.request.headers["X-Sign"] = "computed-sign"

    @hooks.on(
        hooks.AFTER_REQUEST,
        index=-5,  # 数值越小越先执行；排在默认 bypass (index=0) 之前
        match=lambda ctx: ctx.response.status_code == 200,
    )
    def check_captcha(self, context: air.Context) -> None:
        """即使 HTTP 200，如果内容是验证码也触发延迟重试。"""
        if "请输入验证码" in context.response.text:
            raise signals.Retry("命中验证码", delay=2)
```

### 方式 B：用 `spider.use` 注册可复用外部函数

适合把同一套通用插件复用在多个爬虫上（接受 `hooks.Task` 或字典）：

```python
from bricks import hooks
from bricks.hooks import Task


def log_slow_page(context: air.Context, *, threshold: float = 2.0) -> None:
    if context.response.cost > threshold:
        print(f"慢请求 {context.response.url}: {context.response.cost:.2f}s")


spider = AntiBotSpider()
spider.use(
    hooks.AFTER_REQUEST,
    Task(log_slow_page, kwargs={"threshold": 1.5}, index=-20),
    # 也可以直接传字典写法：
    # {"func": log_slow_page, "kwargs": {"threshold": 1.5}, "index": -20}
)
```

## 场景 2：无参插件写法（`Context.get_context()` 与 `@hooks.current`）

如果你写的通用插件不想在签名里暴露 `context` 参数（例如直接 `use` 的存储/脚本插件），可以在函数内部调用对应类型的 `get_context()`，并用 `@hooks.current` 明确标注：

```python
from bricks import hooks
from bricks.spider import air


@hooks.current
def add_trace_header(prefix: str = "bricks") -> None:
    """不接收 context 参数，通过 ContextVar 读取当前消费上下文。"""
    ctx = air.Context.get_context()
    ctx.request.headers["X-Trace"] = f"{prefix}-{ctx.attempt}"
```

绑定规则：
- 若函数既能接收首参 `context` 又能不接收（如 `*args`），**优先显式传入 `context`**；
- 若签名无法被 `inspect.signature` 检查（如部分 C 扩展 callable），默认按注入 `context` 处理，需显式禁止时加上 `@hooks.current`；
- `match` 条件函数遵循同样的绑定规则，但必须**同步返回 `bool`**；普通 Hook 必须返回 `None`。

## 场景 3：巧用 `Skip`、`Pass`、`Wait` 处理真实高频需求

### 3.1 命中本地缓存时用 `Skip` 跳过下载

```python
from bricks import Response, hooks, signals
from bricks.spider import air


class CachedSpider(air.Spider):
    cache: dict[str, bytes] = {}

    @hooks.on(hooks.BEFORE_REQUEST, index=-10)
    def hit_cache(self, context: air.Context) -> None:
        cached = self.cache.get(context.request.url)
        if cached is not None:
            # Skip 跳过下载前，必须先提供替代数据 context.response
            context.response = Response(cached, status_code=200, url=context.request.url)
            raise signals.Skip()  # 跳过下载，直接进入 AFTER_REQUEST -> parse
```

### 3.2 白名单页面用 `Pass` 跳过当前插槽的剩余检查

```python
@hooks.on(hooks.AFTER_REQUEST, index=-20)
def allow_404_for_probe(context: air.Context) -> None:
    if context.seeds.get("allow_missing") and context.response.status_code == 404:
        # 立刻结束 AFTER_REQUEST 插槽，跳过后面的默认 bypass，继续进入 parse
        raise signals.Pass()
```

### 3.3 队列领取前用 `Wait` 做动态限速（不阻塞续租心跳）

不要在 `BEFORE_GET_SEEDS` 里写 `time.sleep(5)`（那会阻塞领取循环）；抛出 `signals.Wait(seconds)` 会温和地延后下一次轮询，同时后台照常给在途任务续租：

```python
@hooks.on(hooks.BEFORE_GET_SEEDS)
def throttle_when_busy(context: air.HookContext) -> None:
    if is_target_site_maintaining():
        raise signals.Wait(5.0)  # 必须为正数秒
```

## 场景 4：生命周期与错误监控（非图边界 Hook）

启停、队列领取和异常上报并不属于某张消费图的内部步骤，而是发生在**真实的非图边界**，使用 `air.HookContext` 且**仅接受同步回调**：

```python
from bricks import hooks
from bricks.spider import air


class MonitoredSpider(air.Spider):
    @hooks.on(hooks.BEFORE_START)
    def on_start(self, context: air.HookContext) -> None:
        print(f"启动爬虫队列: {context.queue_name}")

    @hooks.on(hooks.ERROR_OCCURRED)
    def on_error(self, context: air.HookContext) -> None:
        # 只能观察和告警，不能恢复原异常
        print(f"[告警] 阶段 {context.phase} 异常: {context.error!r}")

    @hooks.on(hooks.BEFORE_CLOSE)
    def on_close(self, context: air.HookContext) -> None:
        print("所有在途任务已排空，准备关闭资源")
```

---

## 参考手册：全部信号与 19 个插槽位置表

### 1. 图内 5 种信号与合法位置

`bricks.signals.Signal` 继承自 `BaseException`（而非 `Exception`），因此业务代码里的 `except Exception:` 不会意外吞掉流程信号。普通异常、取消、超时和非法阶段抛出的信号不会当作普通重试，而是直接报错传播。

| 信号 | 效果 | 合法位置 |
| --- | --- | --- |
| `signals.Success()` | 立即跳到 `complete` 提前结束任务，完成后确认交付（跳过未执行的存储与后置插槽） | 图内业务方法与 Hook |
| `signals.Failure(reason)` | 业务拒绝当前任务，不重试、不确认成功，写入死信 | 图内业务方法与 Hook |
| `signals.Retry(reason="", *, delay=None)` | 消耗一次重试预算，进入有界重试回路，保留当前 `Slot`（`reason` 用于重试耗尽死信诊断；`delay=None` 沿用 `crawler.retry.delay`） | `AFTER_MAKE_REQUEST`、`BEFORE_REQUEST`、下载操作、`AFTER_REQUEST`（及 `form` 下载后 `Task`） |
| `signals.Pass()` | 停止当前插槽剩余回调，沿正常后继继续 | `HookNode` 与非图边界插槽、`form` 段内 `Task` |
| `signals.Skip()` | 跳过当前 `before` 对应业务操作，仍继续执行配对的 `after` 插槽 | 下表 6 个 `BEFORE_*` 插槽 |

> **重试细节**：每经过一次 `retry` 节点即消耗一次预算（即使发生在真正下载之前，防止无限循环）；`delay == 0` 时同步完成不睡眠；重试只重跑下载及相关插槽，不重新执行 `make_request`、`parse` 或 `item_pipeline`。

### 2. `Skip` 替代数据要求

| 所在插槽 | 抛出 `Skip()` 前必须先设置的替代数据 | 跳转后继 |
| --- | --- | --- |
| `BEFORE_MAKE_SEEDS` | 无（视为空种子源） | `AFTER_MAKE_SEEDS` |
| `BEFORE_PUT_SEEDS` | 无（有意忽略当前批次） | `AFTER_PUT_SEEDS` → 提交进度 |
| `BEFORE_MAKE_REQUEST` | `context.request` | `AFTER_MAKE_REQUEST` |
| `BEFORE_REQUEST` | `context.response`（如缓存响应） | `AFTER_REQUEST` |
| `BEFORE_PARSE` | `context.items` | `AFTER_PARSE` |
| `BEFORE_PIPELINE` | 无（跳过默认业务存储） | `AFTER_PIPELINE` |

### 3. 全部 19 个插槽位置一览

`bricks.hooks` 定义了 `GRAPH_PHASES`（14 个图内插槽，支持同步/异步）、`BOUNDARY_PHASES`（5 个非图边界插槽，仅同步）及其并集 `PHASES`，不支持的阶段名在 `use()` 注册时立即报错。

| 类别 | 阶段常量 | 所属边界 | 上下文类型 | 执行时机与说明 |
| --- | --- | --- | --- | --- |
| 初始化 | `BEFORE_MAKE_SEEDS` / `AFTER_MAKE_SEEDS` | 图内 HookNode | `InitContext` | `make_seeds` 前后 |
| 初始化 | `BEFORE_PUT_SEEDS` / `AFTER_PUT_SEEDS` | 图内 HookNode | `InitContext` | 初始化批次入队前后；`AFTER_PUT_SEEDS` 成功后才提交恢复进度（只覆盖初始化批次，不覆盖 `context.submit`） |
| 消费 | `BEFORE_MAKE_REQUEST` / `AFTER_MAKE_REQUEST` | 图内 HookNode | `Context` | `make_request` 前后 |
| 消费 | `BEFORE_REQUEST` / `AFTER_REQUEST` | 图内 HookNode | `Context` | 下载前后（`After.bypass`、`show_response` 等默认在此注册） |
| 重试 | `BEFORE_RETRY` / `AFTER_RETRY` | 图内 HookNode | `Context` | 有界重试分支内；重试前调整请求在此注册（下载前触发的 Retry 也会经过，此时无 `response`） |
| 消费 | `BEFORE_PARSE` / `AFTER_PARSE` | 图内 HookNode | `Context` | `parse` 前后 |
| 消费 | `BEFORE_PIPELINE` / `AFTER_PIPELINE` | 图内 HookNode | `Context` | `item_pipeline` 前后 |
| 生命周期 | `BEFORE_START` | 非图边界（仅同步） | `HookContext` | 首次打开完成装配前 |
| 生命周期 | `BEFORE_CLOSE` | 非图边界（仅同步） | `HookContext` | 停止领取、排空在途执行后，关闭异步会话与 Runtime 前（从未成功打开的实例跳过；此时 `spider.runtime` 可读，但不应启动图或操作会话） |
| 领取 | `BEFORE_GET_SEEDS` | 非图边界（仅同步） | `HookContext` | `QueueBackend` 尝试 `claim` 之前（无种子与 Slot） |
| 交付 | `AFTER_GET_SEEDS` | 非图边界（仅同步） | `HookContext` | 已领取且分配本地 `Slot`、消费图尚未运行前（与同 Slot 图执行共用 `SlotLease.execution()` 串行边界；额外提供 `lease`/`seeds`/`slot`） |
| 错误 | `ERROR_OCCURRED` | 非图边界（仅同步） | `HookContext` | 业务或插槽普通异常通知（额外提供 `error` 与 `source`） |

### 4. 非图边界插槽允许的信号

| 非图插槽 | 允许信号与行为 |
| --- | --- |
| `BEFORE_START` | `Pass` 继续启动；`Success` 跳过本实例的初始化和消费；`Failure` 报告启动失败 |
| `BEFORE_CLOSE` | `Pass` / `Success` 停止剩余关闭回调并继续清理资源；`Failure` 记录错误但其余资源仍照常关闭 |
| `BEFORE_GET_SEEDS` | `Pass` 放行；`Skip` 暂缓一轮；`Wait(duration)` 延后轮询且不阻塞续租 |
| `AFTER_GET_SEEDS` | `Pass` 进入消费图；`Success` / `Failure` 直接终结当前交付（由后端校验租约后写回）；`Retry` 非法 |
| `ERROR_OCCURRED` | 仅观察并返回 `None`；`Pass` 停止剩余错误回调；回调二次异常不覆盖原异常已有的 `__cause__`；不可恢复原异常 |

### 5. 异步混排、`max_steps` 与迁移边界

- **同插槽同步/异步混排**：图内插槽按 `index` 严格串行；排在 `async` 回调之后的同步回调会经 `asyncio.to_thread`（复制 `ContextVar`）放到工作线程运行，不阻塞共享事件循环，因此**不要依赖同插槽内各回调处于同一 OS 线程**。
- **异步路径上的 `ERROR_OCCURRED`**：在共享事件循环线程同步运行，切勿在其中执行阻塞 I/O。
- **`max_steps` 计数**：每个实际装配的 `HookNode` 计入 `ExecutionLimits.max_steps`；空插槽已省略，不计步也不触发 `NODE_INSPECT`。
- **不再保留的旧概念**：不保留 `BEFORE_WORKER_START`/`BEFORE_WORKER_CLOSE`（改由 Slot 管理逻辑资源）、`Context.success/failure/retry` 延后标志、`Switch` 动态跳节点与全局 Context；旧版未生效的 `AFTER_RETRY` 在新版已是独立真实节点。
