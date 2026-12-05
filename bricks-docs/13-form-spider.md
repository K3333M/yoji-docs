---
description: "如果你的抓取流程是多步接力（例如：翻列表页 → 提取商品链接 → 逐个抓详情页 → 清洗字段 → 落库，或者 先拿临时令牌 → 再请求数据接口），用 bricks.spider.form.Spider 可以把整个多段流程写成一份一目了然的声"
---

# 第十三章：配置式爬虫

如果你的抓取流程是多步接力（例如：**翻列表页 → 提取商品链接 → 逐个抓详情页 → 清洗字段 → 落库**，或者 **先拿临时令牌 → 再请求数据接口**），用 `bricks.spider.form.Spider` 可以把整个多段流程写成一份一目了然的声明式清单，省去大量的 `if seeds["kind"] == ...` 样板代码。

`form.Spider` 直接继承 `air.Spider`，完整复用 Air 的任务队列、断点续跑、有界重试、代理轮换、插件与 Slot 会话。

先跑一个仓库自带的离线完整示例（源码见 [examples/recipes/form_spider.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/recipes/form_spider.py)）：

```bash
uv run --locked python -m examples.recipes.form_spider
```

## 什么时候选 `form.Spider` vs `air.Spider`？

| 维度 | `air.Spider`（代码式） | `form.Spider`（配置式） |
| --- | --- | --- |
| 适用场景 | 复杂动态分支、高度自定义状态机、任意编排逻辑 | 清晰的多段接力流程（登录/取令牌 → 列表分页 → 详情扇出 → 清洗落库） |
| 段间持久化 | 手动调用 `context.submit(...)` 区分页面类型 | **框架按 `Download` 自动切段并原子持久化下一段** |
| 规则解析与清洗 | 自行在 `parse` 调用解析器 | 直接内联 `form.Parse("css"/"json", rules, layout=form.Layout(...))` |
| 底层能力 | 队列、重试、代理、会话、`survey`/`call`/`serve` | **与 Air 完全一致**（构造参数完全相同） |

---

## 场景 1：列表翻页 + 逐条派发详情页 + SQLite 落库

下面是一份完整的两段式爬虫：第一段抓取列表并自动翻页，第二段用 `each=True` 把列表提取出的每条记录扇出成独立详情任务，清洗字段后幂等写入 SQLite：

```python
from bricks import hooks
from bricks.parsers import Rows
from bricks.plugins import scripts, storage
from bricks.spider import form


def save_product(context):
    """按 id 幂等写入 SQLite。"""
    storage.to_sqlite("products", "products.sqlite3", row_keys=["id"])


def add_client_header(context):
    context.request.headers["X-Client"] = "bricks"


class ProductSpider(form.Spider):
    config = form.Config(
        # 初始种子（支持静态 dict、dict 列表，或带 record= 的种子源函数）
        init=[form.Init({"page": 1})],
        spider=[
            # ===== 第 0 段：列表页 =====
            form.Download(
                url="https://example.com/api/list",
                params={"page": "{page}"},  # 整串占位符保留原类型（如 int）
                max_retry=3,                # 本段重试上限
            ),
            # 下载后 Task：排在 AFTER_REQUEST 末尾，可抛 signals.Retry 重试本段
            form.Task(
                scripts.is_success,
                kwargs={"match": "context.response.get('code') == 0"},
            ),
            # 解析列表数据
            form.Parse("json", Rows("data.list", {"id": "id"})),
            # 解析后 Task：在当前第 0 段内翻页
            form.Task(
                scripts.turn_page,
                kwargs={"match": "context.response.get('data.hasNext')"},
            ),

            # ===== 第 1 段：详情页（由第二个 Download 开启） =====
            form.Download(
                url="https://example.com/api/item/{id}",
                each=True,  # 对第 0 段产出的每条记录合并当前种子后逐条派发
            ),
            form.Parse(
                "json",
                {"id": "data.id", "title": "data.title", "price": "data.price"},
                # 用 Layout 做字段补全、类型转换、隐藏与重命名
                layout=form.Layout(
                    default={"page": "{page}", "source": "api"},
                    factory={"price": float},
                    rename={"title": "name"},
                ),
            ),
            form.Pipeline(save_product),
        ],
        # 全局阶段 Hook，等价于 Spider.use(...)
        events={hooks.BEFORE_REQUEST: [form.Task(add_client_header)]},
    )


if __name__ == "__main__":
    report = ProductSpider(concurrency=4).run()
    print(report.counts)
```

### 多段是如何自动接力执行的？

```mermaid
flowchart LR
    S0["Work (stage=0): 种子 {page: 1}"] --> D0["Download 列表页"]
    D0 --> P0["Parse 提取 id 列表"]
    P0 --> T0["Task 翻页: submit(page=2, stage=0)"]
    P0 --> Next["AFTER_PIPELINE 自动持久化下一段（确认前原子入队）"]
    Next --> S1A["Work (stage=1): {page: 1, id: 101}"]
    Next --> S1B["Work (stage=1): {page: 1, id: 102}"]
    S1A --> D1["Download 详情 -> Parse -> Pipeline"]
```

- 每个 `Work` 只跑一段，非首段的段号存放在 `Work.options["crawler.form.stage"]`，首段（`stage=0`）未显式指定时省略该键以保持与 `Init` / `Spider.submit` 完全一致的 `Work.id`，**不会往业务种子里塞任何 `$` 魔法键**。单段配置与不含下载后 `Task` 的配置会自动省略未用到的内部阶段回调，参与空 `HookNode` 省略优化。
- `config` 可以是类属性，也可以是 `@property`（比如需要读取 `self.base`、`self.database` 时）；它在实例打开（`install`）时只读取一次并保存编译快照，运行期间不再重复访问。

## 场景 2：先拿令牌，再请求接口（`each=False` 串行延续会话）

不需要把列表扇出成多条任务时，第二段保持默认 `each=False`：它会把本段对 `context.seeds` 的修改原样带给下一段，并且默认 `affinity="current"` 延续当前 Slot 与 Cookie 会话：

```python
from bricks.spider import form


def extract_token(context):
    """把第 0 段拿到的临时令牌写入种子，带给第 1 段。"""
    context.seeds["token"] = context.response.get("data.token")


class TokenFlowSpider(form.Spider):
    config = form.Config(
        init=[form.Init({"user_id": 42})],
        spider=[
            # 第 0 段：申请令牌
            form.Download(url="https://example.com/auth/token", method="POST"),
            form.Task(extract_token),
            # 第 1 段：默认 each=False, affinity="current"，沿用同一 Slot 会话和修改后的种子
            form.Download(
                url="https://example.com/api/profile/{user_id}",
                headers={"Authorization": "Bearer {token}"},
            ),
            form.Parse("json", {"uid": "id", "nick": "nickname"}),
            form.Pipeline(lambda ctx: print(ctx.items.to_list())),
        ],
    )
```

## 场景 3：用 `Layout` 无痛清洗字段

`Layout` 可以附在 `form.Parse(..., layout=...)` 或 `form.Pipeline(..., layout=...)` 上（`Pipeline` 上的 `layout` 只作用于该步骤的 `Items` 副本，不影响后续其他 `Pipeline`）。

它按固定 4 步顺序执行：**`default` → `show` → `factory` → `rename`**：

```python
layout = form.Layout(
    # 1. 缺失字段补默认值（字符串中的 {name} 按种子渲染；每条记录独立深复制）
    default={"from_page": "{page}", "tags": []},
    # 2. show=False 删除不需要的中间字段
    show={"raw_html": False},
    # 3. factory 单参数函数接收当前值（字段缺失时传 None），返回值写回该字段
    factory={"price": lambda v: round(float(v), 2)},
    # 4. rename 整体取出再写入，天然支持字段名互换（忽略不存在的源字段）
    rename={"title": "name", "a": "b", "b": "a"},
)
```

> 构造期即做严格校验：同一字段既 `show=False` 又在 `factory` 中、多个字段重命名为同一目标、或重命名目标与保留字段同名时，均立刻报错。

## 场景 4：多 `Init` 来源与断点续传

`form.Init` 既支持静态种子/列表，也支持直接接入 `bricks.plugins.make_seeds` 的全部种子源函数（`by_csv`、`by_sqlite`、`by_mongo`、`by_redis`、`by_range`）：

```python
from bricks.plugins import make_seeds
from bricks.spider import form

config = form.Config(
    init=[
        form.Init(make_seeds.by_range, args=(1, 100), kwargs={"key": "page", "batch_size": 20}),
        form.Init({"page": 999}),  # 多个 Init 各自拥有独立的断点命名空间（"0"、"1"...），互不覆盖
    ],
    spider=[
        form.Download(url="https://example.com/list", params={"page": "{page}"}),
        form.Parse("json", {"page": "page", "count": "count"}),
    ],
)
```

---

## 参考手册：步骤契约、派发规则与迁移对照

### 1. 6 种步骤类型与顺序规则

打开实例时会校验段结构：**首步必须是 `Download`，首段不能设 `each=True`，每段至多一个 `Parse` 且必须位于该段 `Pipeline` 之前**。

| 步骤 | 执行位置 | 关键契约 |
| --- | --- | --- |
| `Download(url, ...)` | `make_request` | 字段与 `Request` 一致，构造时即校验类型与取值；支持 `{name}` 占位符（递归渲染字符串/映射/列表/元组/`namedtuple`，整串恰为占位符时保留原类型，缺字段报 `KeyError`）；支持段级 `max_retry` 与 `ok`（优先级：`crawler.retry.max` > 段级 `max_retry` > `5`；`spider.response.ok` > 段级 `ok`；段级 `ok` 可为 callable，不随任务序列化） |
| 下载后 `Task` | `AFTER_REQUEST` 末尾 | 排在默认 `bypass` 之后；可抛 `signals.Retry` 重试本段 |
| `Parse(engine, rules, layout=...)` | `parse` | `engine` 支持 `"json"`、`"jsonpath"`、`"css"`、`"xpath"`、`"regex"`，规则同 `bricks.parsers.match` |
| `Parse(func, layout=...)` | `parse` | 函数返回 `Items`、`list[dict]` 或 `None`；本段无 `Parse` 时 `items` 为空 |
| 解析后 `Task` | `parse` 之后 | 可读取 `context.items`，常用于 `scripts.turn_page` 翻页 |
| `Pipeline(func, layout=...)` | `item_pipeline` | 返回 `None` 继续；可按序声明多个 `Pipeline` 与 `Task` |

- 段内 `Task`、`Parse` 函数、`Pipeline` 函数均遵循 `bricks.hooks.Task` 的 Context 绑定规则（显式首参接收或 `Context.get_context()`，支持 `match`，不使用 `index`）。
- 段内 `Task` 信号语义：`Pass` 只结束当前 `Task`，`Success`/`Failure` 终结当前种子，`Retry` 仅在下载后的 `Task` 中合法；段内无 `before` 插槽，`Skip` 与解析后/存储阶段的 `Retry` 一律报错。

### 2. 段间推进与 `affinity` 默认值

本段在 `AFTER_PIPELINE` 开头经 `context.submit` 持久化下一段：

| 下一段 `Download` 配置 | 派发行为与默认 `affinity` |
| --- | --- |
| `each=False, affinity=None`（默认） | 沿用当前 `context.seeds`，默认 `affinity="current"`（优先在当前 Slot 延续会话） |
| `each=True, affinity=None` | 对本段每条 `Items` 合并当前种子各派发一条任务，默认 `affinity="any"`（入队供多 Slot/多 Worker 并行消费） |
| 显式指定 `affinity="current"` 或 `"any"` | 始终按显式值生效（例如 `each=True, affinity="current"` 让扇出任务优先留在当前 Slot 复用登录会话） |
| 在 `spider.call()` / `serve()` 中 | 推进下一段一律以 `affinity="any"` 入队，`call()` 仅执行当前段 |

- 在段内手动调用 `form.Context.submit(...)` 默认留在**当前段**（因此 `scripts.turn_page` 天然在列表段翻页）；如需跳到指定段，传 `options={"crawler.form.stage": n}`；当前段号通过 `context.stage` 读取。
- `raise signals.Success()` 立即结束当前种子且**不再推进下一段**；`BEFORE_PIPELINE` 中抛 `Skip()` 仅跳过本段存储，仍正常推进下一段。

### 3. 断点恢复与幂等性

- 下一段任务在当前交付 ACK **之前**原子持久化：
  - 若进程在本段中途崩溃，当前段未 ACK，租约到期后由任意 Worker 从本段 `Download` 重跑；
  - 已持久化的下一段不会丢失，重跑本段再次提交同一内容时按稳定 `Work.id` 去重；
  - 段内 `Pipeline` 写入应按业务主键幂等（如 `row_keys`）。
- 跨进程/重启恢复请搭配 `SqliteTaskQueue` 或 `RedisTaskQueue`（见[第七章](07-task-queues.md)）。

### 4. 从旧版 `form` / `template` 迁移对照

旧版 `template` 按 `$config` 轮换多套配置的写法已统一合并到 `form.Spider` 的多段声明中：

| 旧版写法 | 当前写法 |
| --- | --- |
| `form.Init(func=lambda: {"page": 1})` | `form.Init({"page": 1})`；函数来源以关键字 `record=` 接收断点 |
| `form.Parse(func="json", kwargs={"rules": {...}})` | `form.Parse("json", rules)`（规则使用 `bricks.parsers`） |
| `form.Pipeline(..., success=True)` | 删除 `success`；正常返回即推进/确认，提前结束用 `raise signals.Success()` |
| `Download(archive=True)`、`$signpost`、`$bookmark` | 每段自动持久化，无需标记 |
| `Download(ok=..., max_retry=...)` | 同名保留，按段生效（实例 `spider.response.ok` 与任务 `crawler.retry.max` 分别优先） |
| `template` 轮换 + `context.next_step()` | 按顺序写多段 `Download`，列表到详情用 `each=True` |
| `template.Task(match="context.signpost == 0")` | 把 `Task` 放到对应段内，或在条件中读 `context.stage` |
| `Layout(factory={"time": lambda: time.time()})` | `factory` 函数接收当前值：`lambda _: time.time()` |
