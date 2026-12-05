---
description: "当你的爬虫从“跑完一次脚本”走向“断点续跑”、“多进程提速”或“多台机器分布式抓同一个站点”时，就需要一个可靠的任务队列来负责：任务持久化、自动去重、防止任务丢失（租约）、失败重试与死信恢复、以及种子初始化断点。"
---

# 第七章：任务队列

当你的爬虫从“跑完一次脚本”走向“断点续跑”、“多进程提速”或“多台机器分布式抓同一个站点”时，就需要一个可靠的**任务队列**来负责：**任务持久化、自动去重、防止任务丢失（租约）、失败重试与死信恢复、以及种子初始化断点**。

Bricks 的 `bricks.queues` 提供了三套接口完全一致的任务队列实现（运行同一份契约测试），只需换一行构造代码即可在单机内存、单机重启恢复和跨机分布式之间无缝切换。

## 先选型：三种队列怎么选？

| 队列实现 | 导入路径 | 额外依赖 | 进程重启保留 | 多进程 / 多机共享 | 适用场景 |
| --- | --- | --- | --- | --- | --- |
| **`MemoryTaskQueue`** | `bricks.queues` | 无（默认） | 否（内存） | 仅同进程同实例 | 开发调试、`survey`、一次性小任务 |
| **`SqliteTaskQueue`** | `bricks.queues.sqlite` | 无（标准库 `sqlite3`） | **是**（本地文件） | 同机多线程 / 多进程共享（不支持 NFS/跨机） | **单机生产首选**：零外部运维、重启断点续跑 |
| **`RedisTaskQueue`** | `bricks.queues.redis` | `redis` extra（Redis ≥ 5.0） | 取决于 Redis AOF/RDB | **是**（跨机器多 Worker 竞争消费） | 多机水平扩展分布式爬取 |

先跑一遍本地与 Redis 演示脚本（源码见 [examples/crawler_queue.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_queue.py)）：

```bash
# 本地内存快速演示
uv run --locked python -m examples.crawler_queue

# 安装 Redis 支持并启动分布式生产者 + 消费者
uv sync --locked --extra redis
uv run --locked python -m examples.crawler_queue --redis-url redis://127.0.0.1:6379/0 --role produce --queue demo-run-1 --count 100
uv run --locked python -m examples.crawler_queue --redis-url redis://127.0.0.1:6379/0 --role consume --queue demo-run-1 --concurrency 2
```

## 核心概念：一条任务的生命周期

```mermaid
stateDiagram-v2
    [*] --> pending: put / put_many
    pending --> leased: claim / put_claim (签发随机 token + deadline)
    leased --> leased: renew / renew_many (心跳续租)
    leased --> acked: ack / ack_many (result="success"|"failure"|None)
    leased --> pending: retry(未达上限) / 租约过期回收 / release(未开始，不计次，可选 delay)
    leased --> dead: reject / retry 达到 max_attempts / 毒消息隔离
    dead --> pending: revive / revive_dead (清零交付次数)
    acked --> [*]: forget(id) 显式清除
    dead --> [*]: forget(id) 显式清除
```

理解这 4 个核心机制，后面就全通了：

1. **内容寻址去重（`Work.id`）**：用 `make_work(graph, inputs)` 生成任务时，默认按规范化 JSON 内容算出 `sha256:...` 作为 ID。相同内容重复入队会返回 `False`（自动跳过）；同一 ID 对应不同内容会抛 `TaskConflictError`。已完成的任务（`acked`/`dead`）默认保留去重记录，新一轮重抓请换一个新的 `queue_name`。
2. **租约与续租（`TaskLease`）**：消费者 `claim()` 领走任务后会获得一张带 `token` 和过期时间 `deadline` 的租约。所有写入操作（续租、确认、重试、拒绝、释放）都原子校验 `owner + token + 状态 + 未过期`。如果某台 Worker 突然宕机，租约到期后其他 Worker 会自动接管重试，且旧 Worker 恢复后也无法覆盖新状态（抛 `LeaseLostError`）。
3. **ACK ≠ 业务成功**：`ack(lease)` 只表示“这次交付已处理完”，是否业务成功可显式登记 `ack(lease, result="success" | "failure")`；死信（`dead`）随时可以用 `revive()` / `revive_dead()` 捞回来重跑。
4. **初始化断点租约（`InitLease`）**：多机同时启动同一个爬虫时，通过 `acquire_init()` 抢占唯一生产权（带递增 `fence`），边投放种子边用 `save_init(lease, progress)` 存进度，就算生产者挂了，接管者也能从上次进度继续，且重复投放的最后一批会被稳定 `Work.id` 自动去重。

---

## 场景 1：单机断电/重启续跑（`SqliteTaskQueue` + `air.Spider`）

不需要部署 Redis，只要把默认内存队列换成 `SqliteTaskQueue`，程序意外退出或 `Ctrl+C` 中断后重新运行，就能从断点接着抓：

```python
from bricks.queues.sqlite import SqliteTaskQueue
from bricks.spider import air


class NewsSpider(air.Spider):
    def make_seeds(self, context: air.InitContext, **kwargs):
        return [{"url": f"https://example.com/news/{i}"} for i in range(1, 501)]

    def parse(self, context: air.Context):
        return [{"url": context.response.url, "title": context.response.css_first("h1", output="text")}]

    def item_pipeline(self, context: air.Context):
        # 真实项目请在这里按主键幂等写库
        pass


# 同一个文件可存放多个不同名字的队列；新一轮抓取换一个 queue_name 即可
queue = SqliteTaskQueue("tasks.sqlite3", "news-2026-11-29", max_attempts=3)
try:
    report = NewsSpider(
        task_queue=queue,
        queue_name="news-2026-11-29",
        concurrency=4,
    ).run()
    print(report.counts)
finally:
    queue.close()
```

## 场景 2：多机分布式爬取（`RedisTaskQueue` + `air.Spider`）

在多台机器上运行同一份代码，共享同一个 Redis 和相同的 `queue_name`：

```python
from redis import Redis

from bricks.queues.redis import RedisTaskQueue
from bricks.spider import air

# 客户端由应用创建与关闭，务必设置连接与读写超时，防止续租或关闭无限阻塞
client = Redis.from_url(
    "redis://127.0.0.1:6379/0",
    socket_connect_timeout=5,
    socket_timeout=5,
)
queue = RedisTaskQueue(client, "news-2026-11-29", prefix="bricks", max_attempts=3)

try:
    # 节点 A 可以跑 mode="all"（既抢初始化又消费），节点 B 可以跑 mode="spider"（纯消费）
    report = NewsSpider(
        task_queue=queue,
        queue_name="news-2026-11-29",
        concurrency=8,
    ).run(mode="all")
    print(report.counts)
finally:
    client.close()
```

## 场景 3：不通过 Spider，用 `with queue.reserve(...)` 手动消费并自动续租

如果你只想把 Bricks 队列当作通用分布式任务队列使用，三种具体队列都提供了同步上下文管理器 **`reserve()`** 和 **`hold()`**——自动在后台共享一个惰性续租线程，正常退出时写回决定，发生异常时自动重投：

```python
from bricks.queues import MemoryTaskQueue, make_work

queue = MemoryTaskQueue("jobs", max_attempts=3)
queue.put(make_work("process@v1", {"order_id": 1001}))

# 1. reserve：进入时自动领取（队列空时 task 为 None）
with queue.reserve("worker-1", lease_seconds=60) as task:
    if task is not None:
        order_id = task.work.inputs["order_id"]
        # 长耗时步骤中间可以随时检查后台续租是否丢失
        task.check()
        # 登记退出决定（不会提前解锁，直到 with 正常退出时才真正写入存储）
        task.ack(result="success")

# 2. hold：已经通过 queue.claim() 拿到了 lease，交给上下文托管续租与收尾
lease = queue.claim("worker-1", lease_seconds=60)
if lease is not None:
    with queue.hold(lease, lease_seconds=60) as task:
        # 可以登记 task.ack() / task.retry(delay=5) / task.reject(error="bad data")
        task.ack()
```

### `with` 上下文退出行为速查

| 块内操作与退出情况 | 实际写入结果 |
| --- | --- |
| `task.ack()` 后正常退出 | 确认交付（`result=None`） |
| `task.ack(result="success")` 后正常退出 | 确认交付并登记业务结果 |
| `task.retry(delay=5)` 后正常退出 | 请求有界重投（达到上限进 `dead`） |
| `task.reject(error="...")` 后正常退出 | 直接拒绝并写入死信（`dead`） |
| 未登记任何决定就正常退出 | 请求有界重投，回到 `pending` |
| 块内抛出异常（即使此前已调用 `ack`） | 撤销预定决定，请求有界重投并继续抛出原异常 |

## 场景 4：排查并批量重跑死信（`revive` / `revive_dead`）

线上因为目标网站临时改版或代理全挂导致一批任务进了 `dead`，修复代码后无需重建队列，直接把死信复活重跑：

```python
# 1. 查看队列状态快照
print(queue.counts())  # {"pending": 0, "leased": 0, "acked": 480, "dead": 20}

# 2. 复活单个死信任务（交付次数清零，清除上次 error 和 result）
queue.revive("sha256:...")

# 3. 批量按进入 dead 的先后顺序复活全部死信（每次最多 limit=10000）
restored = 0
while n := queue.revive_dead(limit=1000):
    restored += n
print(f"已恢复 {restored} 个死信任务")
```

> **提醒**：复活任务不会撤销之前已产生的外部副作用，请确认问题原因已修复且下游写入幂等后再执行。

## 场景 5：直接把队列接入 `Interlace Runtime`（高级装配）

如果你自己构建 `Graph` 和 `Runtime`（而不是用 `air.Spider`），通过 Interlace 的公开基础设施插件 `LocalInfrastructurePlugin` 注入 `QueueBackend`：

```python
from interlace import Runtime
from interlace.runtime import LocalInfrastructurePlugin

from bricks.queues import QueueBackend
from bricks.queues.sqlite import SqliteTaskQueue

queue = SqliteTaskQueue("tasks.sqlite3", "custom-queue")
backend = QueueBackend({queue.name: queue}, lease_seconds=30)

try:
    with Runtime(plugins=[LocalInfrastructurePlugin(tasks=backend)]) as runtime:
        # runtime.register("my_graph@v1", graph)
        # runtime.consume("custom-queue", ...)
        # runtime.wait_idle(timeout=60)
        pass
finally:
    # 显式装配时：先关闭 backend（停止领取并排空），再关闭 Runtime、Slot 会话和外部客户端
    backend.close()
    queue.close()
```

---

## 参考手册：完整操作清单、数量上限与各实现边界

### `TaskQueue` 协议操作清单与数量上限

| 操作 | 契约与上限 |
| --- | --- |
| `put(work, *, init=None) -> bool` | 原子保存任务与索引；同 ID 同内容返回 `False`，同 ID 不同内容抛 `TaskConflictError`；传 `init` 时原子校验初始化租约 |
| `put_many(works, *, init=None) -> list[bool]` | 整批原子校验租约与内容冲突，任一失败整批不写；批内同 ID 同内容只新增一次；**单批上限 10,000**（超出报 `ValueError`，空序列不访问存储） |
| `claim(owner, *, lease_seconds=30) -> TaskLease \| None` | 非阻塞领取一项；每次最多回收 **100** 个过期租约；无法解码的毒消息隔离为 `dead` 并继续领取（连续至多 **100** 个后返回 `None`） |
| `put_claim(work, owner, *, lease_seconds=30) -> TaskLease \| None` | 原子完成去重、持久化和按 ID 领取；任务已 `leased`、处于 `retry` 延迟或终态时返回 `None`，内容冲突抛 `TaskConflictError` |
| `renew(lease, *, lease_seconds=30) -> TaskLease` | 原子校验并续租，只返回新 `deadline`（不回传任务内容），失效抛 `LeaseLostError` |
| `renew_many(leases, *, lease_seconds=30) -> list[TaskLease \| None]` | 批量原子续租（超过 **1,000** 时分块原子执行）；单项失效返回 `None` 不影响其他项；属其他队列抛 `LeaseLostError` |
| `ack(lease, *, result=None) -> None` | 原子确认交付，可选显式登记 `"success"` / `"failure"` |
| `ack_many(leases, *, result=None) -> list[bool]` | 批量原子确认交付（**单批上限 1,000**，空序列不访问存储）；有效租约转 `acked` 并返回 `True`，过期/不匹配/批内重复项返回 `False` 而不影响其他项；属其他队列抛 `LeaseLostError` |
| `retry(lease, *, delay=0, error="") -> Literal["pending", "dead"]` | 有界延迟重投；达到任务首次入队时保存的 `max_attempts` 进入 `dead` |
| `reject(lease, *, error="") -> None` | 显式拒绝，直接进入 `dead` |
| `release(lease, *, delay=0) -> None` | **不计次释放**确认从未开始执行的租约：支持非负延迟秒数 `delay`（默认 `0` 立即可领取），回到 `pending`，`attempt` 回退到领取前，不写错误，不会因次数耗尽进入 `dead` |
| `revive(id) -> bool` / `revive_dead(limit=1000) -> int` | 将 `dead` 恢复为立即可领 `pending`（清零次数、错误与结果）；`revive_dead` 按入死信先后恢复，`limit` 范围 **1–10,000** |
| `get(id)` / `counts()` / `has_unfinished()` / `forget(id)` | 查询快照（副本）；`has_unfinished()` 只读判断是否存在 `pending`/`leased`；`forget(id)` 仅允许删除 `acked`/`dead` |
| `acquire_init` / `renew_init` / `save_init` / `finish_init` / `initialization` | 初始化租约（随机 `token` + 递增 `fence`）与 JSON 进度保存；仅 `failed` 或过期 `running` 可重申，`succeeded` 不可重申 |

### 序列化、编码与身份边界

- **`make_work(graph, inputs, *, id=None, ...)`**：默认按 ASCII 转义规范 JSON（`ensure_ascii=True`，覆盖信封版本 1、graph、inputs、options、limits、trigger；字典键排序、列表保序）计算 `sha256:` 指纹。队列存储信封时采用原始 UTF-8（避免中文膨胀），内容 ID 与存储编码相互独立；显式 `id=""` 不视为缺省；构造后修改嵌套对象不会重算 ID；不自动规范化 URL，`1` 与 `1.0` 区分。
- **严格 JSON 信封**：仅接受 JSON 标量、`list` 和 `str` 键 `dict`；拒绝 `bytes`、`tuple`、`NaN`/`Infinity`、循环引用、`pickle`、动态类加载以及解析器的 `MISSING` 标记；`Request`/`Response`/`Context`/`Slot`/`Client` 不可跨队列序列化。
- **UTF-8 文本规则**：三种队列一致要求 `name`、`owner`、`Work.id` 可按 UTF-8 编码（含孤立代理项如 `"\ud800"` 抛 `ValueError`）；`retry`/`reject` 的 `error` 必须为 `str`（否则 `TypeError`），其中的孤立代理项自动转义为 `\ud800` 保存，避免写回失败。

### 三种存储的实现与时钟边界

- **时钟互不可比**：`TaskLease.deadline` 在内存实现来自单调时钟（`time.monotonic`，可注入）、SQLite 来自本机墙上时钟（`time.time`）、Redis 来自服务端 `TIME`——**只能与同一存储比较**，框架本地过期判定统一使用单调时钟。
- **`MemoryTaskQueue`**：进程内锁 + 单调时钟，同名不同实例不共享数据，进程退出即丢失；与 SQLite 共用纯 Python 状态迁移表。
- **`SqliteTaskQueue`**：
  - 使用标准库 `sqlite3` + WAL 模式，拒绝 `:memory:`，不支持跨机或网络文件系统；每线程独占缓存连接（`threading.local`，fork 后子进程不复用父连接）；通过部分索引 `bricks_tasks_deadline`（`WHERE status = 'leased'`）与状态计数表 `bricks_task_counts` 加速过期扫描、`counts()` 与 `has_unfinished()`，`get`/`counts`/`initialization`/`has_unfinished` 为无写锁只读查询。
  - **组提交优化**：同进程并发写操作由队首领导线程在单次 `BEGIN IMMEDIATE` 中合并提交（每批最多 64 项），每项包在独立 `SAVEPOINT` 中互不影响，COMMIT 成功后返回。
  - **等锁预算与持久性**：`timeout` 默认 10 秒；带租约操作（claim、续租等）的“组提交排队 + 等写锁”合计预算不超过 `min(timeout, lease_seconds / 3)`，超时报 `database is locked`，防止等锁耗尽租约。`synchronous` 可选 `"FULL"`（默认，断电不丢已提交事务）或 `"NORMAL"`（进程崩溃不丢，断电可能丢最近提交，写入更快）。
  - **墙上时钟注意**：NTP 向前跳变可能令有效租约提前过期导致重复交付，向后回拨会延后过期回收。
- **`RedisTaskQueue`**：
  - 仅支持同步 `redis.Redis` 单实例，要求 **Redis ≥ 5.0**（Lua 读取 `TIME` 后写入依赖效果复制），不支持 `RedisCluster`；前缀禁止含 `{`、`}`（内部使用统一 hash tag）。
  - 任务拆分为状态记录与原始信封两个字段，Lua 不解码用户业务 JSON（避免大整数精度丢失或空列表变空对象），状态迁移不重复读写信封。
  - 过期索引与截止时间均以 17 位有效数字写入，回收前二次核对记录以防浮点偏差误回收；持久性取决于服务端 AOF/复制/切换配置。

### `QueueBackend` 与 `with` 占用边界

- **`QueueBackend`**：
  - 每个绑定最多预取 `concurrency` 项根任务（`submit_local` 本槽延续任务独立登记，不会因单槽停靠饥饿其他空闲槽），组合 Interlace 公开内存后端管理线程与 `Slot`；后台线程按 `1,000` 项分块经 `renew_many` 批量续租所有在途与等待交付；`submit` 或 `wake(queue)` 立即唤醒本进程领取循环，本地交付结束与关闭经条件变量即时唤醒 `wait_idle`，其他进程写入的任务由轮询间隔发现。
  - 续租暂时存储错误按心跳重试至本地租约截止；领取连续存储错误（含 `TimeoutError`）约一个租约时长后停止绑定并传播；同 Work ID 在本进程不并发；本地调度放弃或关闭时的未开始等待租约经 `release` 不计次归还（通过 Interlace `on_undelivered` 精确结算），已开始的交付走 `retry`。
  - 实现 `LocalTaskPublisher.submit_local`：通过 `put_claim` 原子持久化并领取快照，在本进程同一 `Slot` 延续执行（不保证同一 OS 线程，RETRY 后不保证原 Slot）。
  - `wait_idle` / `close` 仅观察到一个错误时原样抛出，多个错误聚合为 `DeliveryFailures`（每个绑定与后端最多保留 **32** 个异常对象，超出记入 `dropped`）；可选 `raise_dead(work, error)` 返回 `False` 时死信错误仅保留在存储中不向等待方传播。
  - 可选 `before_claim`（同步门控，返回 `None` 放行或非负秒数延迟领取，不阻塞续租）与 `before_execute`（在 `SlotLease.execution()` 串行边界内运行，返回 `None` 继续或返回 `DeliveryResult` 终结交付）。
  - `backend.wait_idle(timeout)` 检查已配置队列的全部 `pending`/`leased` 与本地 Slot 清理（关闭后只检查本地清理，允许纯生产者正常退出）。
- **`reserve` / `hold` 上下文**：
  - 同一队列实例的全部 `with` 占用共享一个惰性续租线程（批量 `renew_many`，空队列不启动，最后退出后保留约 1 秒宽限期再退出）；不支持 `async with`；禁止两上下文管同一 `token` 或绕过上下文直接操作凭据。
  - `hold` 进入时立即续租校验，进入失败只注销登记并传播异常（不释放调用方原租约）；`task.check()` 每次抛出链接原异常的新实例（`LeaseLostError` 或 `RuntimeError`），退出时传播原始失败对象（原异常已有 `__cause__` 时，二次续租/写回错误附加至 `__notes__`）。

### 队列验证命令

```bash
# 运行全部队列契约测试（指向专用测试 Redis；测试只清理随机前缀，不执行 FLUSHDB）
BRICKS_TEST_REDIS_URL=redis://127.0.0.1:6379/0 uv run --locked pytest tests/crawler/queues -q
```

未设置 `BRICKS_TEST_REDIS_URL` 时自动跳过 Redis 用例，内存与 SQLite 契约照常执行。
