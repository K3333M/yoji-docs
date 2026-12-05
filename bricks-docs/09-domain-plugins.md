---
description: "写爬虫经常反复用到几类标配功能：从文件/数据库读种子、把数据存进 SQLite/CSV/Mongo/Redis、自动随机 UA、脱敏打印响应、自动翻页、采集 Prometheus 指标。"
---

# 第九章：领域插件

写爬虫经常反复用到几类标配功能：**从文件/数据库读种子、把数据存进 SQLite/CSV/Mongo/Redis、自动随机 UA、脱敏打印响应、自动翻页、采集 Prometheus 指标**。

`bricks.plugins` 把这些高频能力做成了无全局状态的可复用插件：既可以像普通函数一样独立调用，也可以直接通过 `spider.use(...)` 注册（内部通过 `Context.get_context()` 自动读取当前上下文，无需额外包装）。

按需安装可选客户端：

```bash
uv sync --locked --extra redis --extra mongo
```

---

## 一、种子源插件（`bricks.plugins.make_seeds`）

所有 `by_*` 函数均不隐式读取 `Context`；调用时校验参数并返回同步迭代器，只产出严格 JSON 对象（非 JSON 类型如 `ObjectId`、`datetime` 需通过 `transform` 转换）。

| 插件函数 | 支持数据源 | 断点恢复与关键特性 |
| --- | --- | --- |
| `by_range(start, stop, ...)` | 整数范围（页码、ID 段） | 支持步长、有限反向、无界递增，直接计算恢复起点 |
| `by_csv(path, ...)` | CSV 文件或 glob 通配符 | 支持按路径排序逐行读，或导入临时 SQLite `data` 表执行跨文件 SQL（`<TABLE>` 自动替换为 `data`） |
| `by_sqlite(conn, sql, ...)` | 原生 `sqlite3.Connection` | 执行完整 SQL 与参数；不改写 `LIMIT/OFFSET` |
| `by_mongo(path, conn, ...)` | 原生同步 Mongo `Collection` | 支持查询、投影、排序，默认排除 `_id`，游标 `skip` 恢复 |
| `by_redis(path, conn, ...)` | 原生同步 `redis.Redis` | 无损读取 `set`/`list` 或 `SCAN` 匹配 `string` 键（值必须为 JSON 对象） |

### 案例 1：页码范围 + 自动断点续传

```python
from bricks.plugins import make_seeds
from bricks.spider import air


class CatalogSpider(air.Spider):
    def make_seeds(self, context: air.InitContext, **kwargs):
        # 务必把框架传入的原始 kwargs["record"] 原样交给插件，用于记录已产出的位置
        return make_seeds.by_range(
            1, 101, key="page", batch_size=10, record=kwargs["record"]
        )
```

### 案例 2：从 CSV / MongoDB / SQLite 读取种子并做类型转换

```python
import sqlite3
from bricks.plugins import make_seeds

# 1. 从 CSV 读取（支持 glob，支持对多文件做 SQL 筛选；所有字段在临时表里均为 TEXT）
csv_batches = make_seeds.by_csv(
    "seeds/*.csv",
    query="SELECT id, url FROM <TABLE> WHERE CAST(priority AS INTEGER) > 5 ORDER BY id",
    batch_size=50,
    record=record,
)

# 2. 从 MongoDB 读取（ObjectId 等非 JSON 值通过同步 transform 转换）
mongo_batches = make_seeds.by_mongo(
    "articles",
    collection,
    projection={},
    sort=[("_id", 1)],          # 恢复依赖稳定排序，建议包含唯一键
    checkpoint="articles-v1",   # 不同查询或流程版本使用独立 checkpoint
    record=record,
    transform=lambda row: {**row, "_id": str(row["_id"])},
)

# 3. 从 SQLite 读取（Air 初始化迭代可能跨线程推进，需 check_same_thread=False）
conn = sqlite3.connect("sources.sqlite3", check_same_thread=False)
sql_batches = make_seeds.by_sqlite(conn, "SELECT id, url FROM targets ORDER BY id", record=record)
```

> **种子源边界提醒**：
> - `record` 必须传原字典对象（含初始空字典），`skip=None` 默认使用 `record`，传整数则覆盖起点；插件在 `yield` 前更新位置，Air 在整批入队后再持久化 `record`（中途失败靠稳定 `Work.id` 重放去重）。
> - `by_csv` 路径已存在时按字面文件读取，否则展开 glob；使用 SQL 时各匹配 CSV 表头须完全一致。
> - `by_mongo` 默认断点键用 `bson.json_util` 编码源配置生成，遇不可编码对象报 `TypeError` 并要求显式传 `checkpoint`。
> - `by_redis` 的 `SCAN` 不承诺顺序、无重复或断点恢复；列表读取期间源需稳定。

---

## 二、存储插件（`bricks.plugins.storage`）

所有存储插件都支持两种调用方式：
- **直接注册到 Hook 或在 `item_pipeline` 中调用**：省略 `items` 参数时自动读取 `Context.get_context().items`；
- **独立调用**：显式传入 `items` 参数即可在普通脚本里使用。

| 插件函数 | 核心参数 | 写入方式与幂等提醒 |
| --- | --- | --- |
| `to_sqlite` | `path`（表名）、`conn`（路径或原生 Connection）、`items`、`row_keys`、`with_lock`、`lock` | 事务或保存点自动建表并 `INSERT` / `UPSERT`；既有表须有与 `row_keys` 匹配的主键或唯一约束 |
| `to_mongo` | `path`（集合名）、`conn`（原生 Client/Database/Collection）、`items`、`row_keys`、`database` | `insert_many` 或有序批量 upsert（`ordered` 透传），必须有写入确认 |
| `to_csv` | `path`、`items`、`conn`（可选 `csv.DictWriter`）、`encoding`、`header`、`lock` | 检查表头后追加；不支持回滚和按主键去重 |
| `to_redis` | `path`、`conn`（原生 `redis.Redis`）、`items`、`key_type`、`row_keys`、`ttl` | 规范 JSON，支持 `set`/`list`/`string`；`string` 需指定 `row_keys` |

### 案例：幂等写入 SQLite 与 CSV

```python
import threading
from bricks import hooks
from bricks.plugins import storage
from bricks.spider import air

# 方式 A：直接挂到 AFTER_PIPELINE（异常时不会 ACK）
spider = MySpider(concurrency=4)
spider.use(
    hooks.AFTER_PIPELINE,
    {
        "func": storage.to_sqlite,
        "kwargs": {
            "path": "articles",
            "conn": "articles.sqlite3",
            "row_keys": ["id"],  # 按 id 幂等更新，适配至少一次交付
        },
    },
)

# 方式 B：在 item_pipeline 中直接写 CSV（多线程并发写入同一文件需共享锁）
csv_lock = threading.Lock()


class CsvSpider(air.Spider):
    def item_pipeline(self, context: air.Context) -> None:
        storage.to_csv("articles.csv", lock=csv_lock)
```

### 存储插件实现边界

- 所有存储插件均返回 `None`，**不修改 `Items`，也不提前调用 ACK**；写入失败会直接导致该交付失败并由租约/重试处理。
- **`to_sqlite`**：主键必须完整非空且每批字段一致；不自动迁移既有表结构；若借用连接已在外层事务中则使用保存点（`with_lock` 此时不生效）；多 Slot 共享同一 `Connection` 时须传入共享 `lock` 或按 Slot 各自建连接；显式 `COMMIT`/`ROLLBACK` 同样适配 `autocommit=True` 连接。
- **`to_mongo`**：`row_keys` 及更新字段仅接受顶层字面字段名（**拒绝包含 `.` 或以 `$` 开头**），身份值通过显式 `$eq` 匹配；业务唯一索引由调用方建立，多文档写入不声称整批原子。
- **`to_csv`**：注入 `csv.DictWriter` 时其 `fieldnames` 必须与 `header` 一致且不能再传额外格式参数。
- **`to_redis`**：`set`/`list` 按块发送，`ttl` 刷新整个集合键；`string` 模式按 `path + ":" + sha256(规范 JSON 业务键数组)` 生成键名并逐键设 `ttl`（不往业务记录插入 `$key`）；Redis 事务不承诺命令错误回滚。
- 外部注入的 Redis、Mongo 客户端由调用方在停止 Spider 后关闭。

---

## 三、请求、响应展示、翻页与条件脚本插件

### 3.1 `bricks.plugins.on_request` 内置请求前后插件

`air.Spider.install()` 默认会注册下列插件，你也可以覆盖或追加配置：

| 插件 | 默认阶段 | 作用与关键参数 |
| --- | --- | --- |
| `Before.set_proxy(timeout=30)` | `BEFORE_REQUEST` | 为请求装配固定代理或 Slot 托管代理；重试时默认丢弃已用代理并换新（`crawler.proxy.rotate=False` 沿用原代理） |
| `Before.fake_ua(factory=None)` | `BEFORE_REQUEST` | 展开请求头中的 `@chrome`、`@edge`、`@mobile`、`@pc`、`@random` / `@get` 预设，也支持注入自定义同步工厂函数 |
| `After.show_response(handle=None, fmt=0)` | `AFTER_REQUEST` | 脱敏打印响应摘要：`fmt=0` 单行摘要，`fmt=1` 多行元数据；默认使用 `logger.debug`（未启用 DEBUG 且未传 `handle` 时直接返回不格式化） |
| `After.conditional_scripts(rules=None)` | `AFTER_REQUEST` | 按顺序执行全部命中的条件动作；`rules` 省略时读取实例配置 `spider.response.scripts` |
| `After.bypass(ok=None)` | `AFTER_REQUEST` | 响应状态与业务成功校验；未传 `ok` 时读取 `context.ok_rule`（实例 `spider.response.ok` / `form` 段级 `Download.ok`） |

> **日志脱敏保障**：`show_response` 的两种格式均自动隐藏 URL 与代理中的账号密码、查询参数值及 `#fragment`；`fmt=1` 仅列出请求头名称及请求体是否存在，绝不输出请求头值（如 `Cookie`/`Authorization`）或请求体内容。

#### 案例：自定义随机 UA + 打印响应 + 自定义成功判断

```python
from bricks import Request, hooks
from bricks.plugins import on_request
from bricks.spider import air


class ApiSpider(air.Spider):
    def make_request(self, context: air.Context) -> Request:
        return Request(
            context.seeds["url"],
            headers={"User-Agent": "@chrome"},  # Before.fake_ua 自动展开为真实 Chrome UA
        )

    def install(self) -> None:
        super().install()
        # 展示插件 index=-10 放在 bypass (0) 之前，确保被 Retry/Failure 打断前也能看到日志
        self.use(
            hooks.AFTER_REQUEST,
            {"func": on_request.After.show_response, "kwargs": {"handle": print, "fmt": 1}, "index": -10},
        )
```

### 3.2 `bricks.plugins.scripts`：翻页、成功判定与流控脚本

```python
from bricks import hooks
from bricks.plugins import scripts

# 1. 自动翻页（常用于 AFTER_PARSE / AFTER_PIPELINE 或 form 的解析后 Task）
spider.use(
    hooks.AFTER_PIPELINE,
    {
        "func": scripts.turn_page,
        "kwargs": {
            "match": ["context.seeds['page'] < 10"],  # 支持字符串或同步 callable 混合
            "action": "+1",                            # 仅接受整数加减如 "+1"/"-2"，复杂逻辑传 callable
            "call_later": False,                       # False -> affinity="current"；True -> affinity="any"
            "success": False,                          # True 时在提交下一页后提前结束当前任务
        },
        "index": 10,
    },
)

# 2. 条件成功判断（失败默认抛出 signals.Retry）
# scripts.is_success(match="context.response.get('code') == 0", pre=..., post=..., flow=...)

# 3. 组合流程（Type.define / Type.choice / Type.condition / Type.code）
# scripts.inject(flows)
```

#### 脚本与 `bypass` 的精确规则与安全边界

- **非安全沙箱**：`spider.response.ok`、`spider.response.scripts` 与 `scripts.*` 执行任意可信 Python（带编译结果有界缓存），严禁接入不可信外部输入。
- **脚本可用命名空间**：仅暴露 `context`、`ctx`、`request`、`response`、`items`、`seeds`、`signals`、`logger`、`time` 及调用方显式传入的 `namespace` 对象。
- **`bypass` 与脚本映射键类型**：条件与映射键只接受 `str`、同步 `callable` 或 `bool`（传状态码整数等其他类型报 `TypeError`）。`bypass` 映射命中某条件并执行完动作（未自行抛信号）即视为通过；全部未命中才回退默认规则（`2xx` 通过、`-1/429/5xx` 重试、其余 `Failure`）。
- **`turn_page` 校验**：`action` 字符串只接受整数加减（不对字符串执行 `eval`）；`success=True` 与自定义 `flow` 互斥，入口即报 `ValueError`；debug 日志只输出页码字段，避免泄露种子里的令牌。
- 所有脚本中的 `callable` 动作必须返回 `None`；异常、信号与取消原样传播。

---

## 指标插件

Bricks 不在框架核心内置隐式统计开关，而是通过标准 Interlace 插件实现可观测性（不装即零开销）。

安装 `interlace.metrics.Metrics().plugin`（聚合导出）和 `bricks.plugins.metrics.crawler_metrics`（采集爬虫领域指标）即可同时获得引擎级与爬虫级指标：

```python
from interlace.metrics import Metrics
from bricks.plugins.metrics import crawler_metrics

metrics = Metrics()
spider = MySpider(
    concurrency=4,
    plugins=[metrics.plugin, crawler_metrics],  # 注意：crawler_metrics 本身已是插件对象，不加括号
)
spider.run()

# 读取内存快照或导出 Prometheus 文本格式
print(metrics.snapshot())
print(metrics.prometheus())
```

### 采集指标清单（全为有界标签，无高基数 URL/种子泄漏）

| 指标名称 | 类型与说明 |
| --- | --- |
| `crawler.requests{status}` | 下载请求次数，`status` 取值 `2xx` / `3xx` / `4xx` / `5xx` / `error` / `other` |
| `crawler.download.seconds` | 下载耗时直方图（来自 `response.cost`） |
| `crawler.retries` | 重试触发次数 |
| `crawler.items` | 解析产出的记录总数 |
| `crawler.seeds.completed` | 成功完成的种子数 |
| `crawler.seeds.rejected{stage}` | 被业务拒绝的种子数，`stage` 为节点 ID |
| `crawler.seeds.submitted{source}` | 提交的种子数，`source` 取值 `current` / `any` / `init` |

- 同时 `interlace.metrics.Metrics` 会自动记录内核指标：`interlace.executions`、`interlace.execution.seconds`、`interlace.node.firings`、`interlace.node.seconds`、`interlace.works`、`interlace.works.submitted`、`interlace.events`。
- **HTTP `/metrics` 暴露**：配合 `spider.serve(metrics=metrics)` 自动暴露 Prometheus 抓取端点（见[第八章：同步调用与 RPC 服务](08-air-spider.md#同步调用与-rpc-服务)）。
- **OpenTelemetry 导出**：安装 `interlace-py[otel]` 后使用 `from interlace.metrics.otel import otel_exporter` 与 `Metrics(exporters=[otel_exporter(meter)])`。
- **注意**：`context.fetch` / `context.afetch` 发的附加请求直接调用缓存的下载节点，不经过 `NODE_INSPECT`，因此不计入 `crawler.requests` 与 `crawler.download.seconds`。

## 验证命令

```bash
BRICKS_TEST_REDIS_URL=redis://127.0.0.1:6379/0 \
BRICKS_TEST_MONGO_URL=mongodb://127.0.0.1:27017 \
uv run --locked pytest -q tests/crawler/plugins tests/crawler/spider
```

测试仅清理随机前缀与随机数据库，请始终指向专用测试实例。
