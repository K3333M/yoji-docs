---
description: "爬虫遇到 IP 限流或封禁时，需要稳定、可控地接入固定代理、API 隧道代理池、Redis 代理池或 Clash 节点切换。"
---

# 第十章：代理管理

爬虫遇到 IP 限流或封禁时，需要稳定、可控地接入固定代理、API 隧道代理池、Redis 代理池或 Clash 节点切换。

`bricks.proxies` 的设计非常干净：**没有全局单例、不偷偷新建线程或客户端、全部按 `Slot` 隔离状态**——既可以一行传给 `air.Spider(proxy=...)` 自动轮换，也可以脱离 Spider 单独配合 `Manager(Slot)` 使用。

按需安装可选依赖（默认导入 `bricks.proxies` 不会加载 Redis、Mongo 或 PyYAML）：

```bash
uv sync --locked --extra redis --extra clash
```

---

## 4 种内置代理供应源一览

| 供应源 | 构造示例 | 核心机制 |
| --- | --- | --- |
| **`CustomProxy`** | `CustomProxy("http://127.0.0.1:7890", threshold=10)` | 固定代理地址（支持 `host:port`、URL、显式 `username`/`password` 编码） |
| **`ApiProxy`** | `ApiProxy("https://api.example/ips", handle_response=...)` | 批量拉取并本地缓冲（`max_cached=1024`）；空池时并发请求采用 **single-flight**，只放行一个调用方请求供应商，其余等待后复查缓存 |
| **`RedisProxy`** | `RedisProxy("proxy_pool", redis_client, key_type="set")` | 从 `set` 或 `list` 原子弹出代理，`recover` 按原始池值原样归还 |
| **`ClashProxy`** | `ClashProxy("http://127.0.0.1:9090", selector="Proxy", proxy="http://127.0.0.1:7890")` | 通过 Mihomo/Clash 控制器切换节点（同一实例拒绝并发未归还占用） |

所有内置供应源继承 `BaseProxy`（支持统一参数 `scheme`、`username`、`password`、同步 `auth(request)`、`threshold` 最大请求次数、`ttl` 最大占用秒数）；自定义供应源只需实现窄协议 `ProxyProvider`（`get(timeout) -> Proxy`、`recover(proxy)`、`clear(proxy)`），不要求继承基类。

---

## 场景 1：在 `air.Spider` 中开箱即用（自动轮换 + 独立代理重试预算）

把字符串、供应源或 `Manager` 直接传给 `Spider(proxy=...)`，默认注册的 `Before.set_proxy` 会自动为你管理代理：

```python
from bricks.proxies import ApiProxy, CustomProxy, Manager
from bricks.spider import air

# 方式 A：直接传固定代理字符串
spider1 = MySpider(proxy="http://127.0.0.1:7890")

# 方式 B：接入供应商 API 代理池（支持自定义 JSON 解析 + 使用次数与过期时间控制）
provider = ApiProxy(
    "https://proxy-provider.example/api",
    handle_response=lambda resp: resp.json()["addresses"],
    threshold=20,  # 单个代理最多使用 20 次请求后自动换新
    ttl=120,       # 单个代理最多持有 120 秒
)
spider2 = MySpider(proxy=provider, concurrency=4)

# 方式 C：多供应源级联兜底（第一个超时无可用代理时，在剩余预算内自动回退下一个）
fallback_manager = Manager(
    provider,
    CustomProxy("http://127.0.0.1:7890"),
)
spider3 = MySpider(proxy=fallback_manager, concurrency=4)
```

### 代理轮换与重试的 4 条关键规则

1. **重试自动换代理（默认）**：由 `Before.set_proxy` 选定的代理一旦用于下载，若触发重试回到 `BEFORE_REQUEST`，框架会调用 `context.clear_proxy()` 丢弃旧代理（**不放回供应池**）并获取新代理；下载前触发的 `Retry` 因尚未使用该代理，不会轮换。
2. **重试时保留原代理（如保登录态）**：设置 `options={"crawler.proxy.rotate": False}`（可在 Spider 构造时全局设，也可在 `context.submit(..., options=...)` 按单任务覆盖）。
3. **显式 `Request.proxy` 始终优先**：你在 `make_request` 中手工赋值的 `request.proxy` 不会被 `set_proxy` 覆盖，重试中也始终保留，除非显式调用 `context.clear_proxy()`。
4. **独立代理错误预算**：代理连接失败（由 `Spider.is_proxy_error` 判定）优先消耗 `crawler.proxy.retry`（默认 `5`），**不消耗**常规业务重试预算 `crawler.retry.max`；无可用代理时明确抛 `TimeoutError`，绝不静默降级为直连暴露本机 IP。

## 场景 2：显式按 `Slot` 管理代理（脱离 Air 使用）

`Manager` 不维护全局字典、单例或线程局部状态，也不加锁，而是把占用保存在显式传入的 Interlace `Slot` 中（依赖 Interlace 同槽串行）：

```python
from interlace.engine import Slot
from bricks.proxies import CustomProxy, Manager

manager = Manager(
    CustomProxy("127.0.0.1:7890", threshold=10, ttl=60),
    namespace="crawler.proxy",  # 同一 Slot 挂载多个 Manager 时请用不同 namespace
)
slot = Slot()

proxy = manager.get(slot, timeout=5)  # 取得或复用当前代理（超阈值/ttl 在下次 get 时才回收换新）
print("当前代理:", proxy.proxy)
manager.use(slot)                     # 登记一次请求使用（不立即回收）
assert manager.now(slot) is proxy     # 只读查看当前占用

# 代理正常用完可放回池：
manager.recover(slot)
# 如果确认该代理已失效，改用 manager.clear(slot) 丢弃，或 manager.fresh(slot) 丢弃并立即换新
```

> **资源归还责任**：Air 自建 Slot 内的托管代理会在停止执行后自动 `recover` 归还；若由调用方外部注入 `slots`，则须在 Spider 停止后自行调用 `manager.recover(slot)`。另外 `RedisProxy` 采用弹出/归还模型而非租约，进程异常崩溃后需由外部代理池补货。

## 场景 3：代理与 HTTP / 浏览器会话如何配合？

记住一个核心原则：**单个 HTTP/浏览器会话的代理在 `prepare_session(proxy=...)` 时固定，不会热切已有会话的代理**。

- **在 `air.Spider` 自动会话模式下**：框架为每个 Slot 自动装配了 [`ProxySessions`](03-crawler-download.md#43-按代理自动分会话proxysessions-与-asyncproxysessions)（同步）或 [`AsyncProxySessions`](03-crawler-download.md#43-按代理自动分会话proxysessions-与-asyncproxysessions)（异步）。Cookie 严格按**“Slot × 代理地址”**隔离，更换代理会自动路由到对应的新会话（最多保留 `spider.session.proxies` 个，超出按 LRU 关闭），不迁移 Cookie。
- **自己装配 `DownloadNode` / 浏览器会话时**：按如下顺序显式绑定代理到会话：
  ```python
  from bricks.downloaders.curl_cffi import CurlCffiDownloader

  factory = CurlCffiDownloader()
  proxy = manager.get(slot)
  session = factory.prepare_session(proxy=proxy.proxy)
  slot["crawler.downloaders"] = {"default": session}
  ```

## 场景 4：Clash / Mihomo 节点控制与订阅解析

### 4.1 控制本地 Clash 控制器轮换出口

```python
from bricks.proxies import ClashProxy

provider = ClashProxy(
    "http://127.0.0.1:9090",
    selector="Proxy",
    proxy="http://127.0.0.1:7890",
    secret="your-secret",
    threshold=10,
)

# 查询节点、配置、规则与延迟（delay 的 timeout 与返回值单位均为毫秒，遵循 Mihomo API）
print(provider.nodes())
print(provider.configs)
# 只有显式调用才会修改运行模式，构造时绝不偷偷改全局配置
provider.configure({"mode": "rule"})
```

### 4.2 解析订阅并生成 Clash 配置

解析内容与联网下载明确分离，不会把字符串自动猜成 URL 或文件路径：

```python
from bricks import Request
from bricks.proxies import cfg_tpl, extract_nodes, fetch_subscription, subscribe

# 1. 解析已有 YAML 或 Base64 VMess 文本（Clash YAML 使用 yaml.safe_load）
local_nodes = extract_nodes(subscription_text, kind="clash")

# 2. 显式联网拉取远端订阅
remote_nodes = fetch_subscription(
    Request("https://provider.example/subscription", timeout=20),
    kind="clash",
)

# 3. 合并节点生成仅监听本机的 Clash 配置（重名节点自动加稳定数字后缀）
config_text = subscribe(local_nodes, remote_nodes, http_port=7890, socks_port=7891)
```

---

## 参考手册：实现与安全边界

- **`ApiProxy` 重试与异常**：仅对网络失败、`429`、`5xx` 和空地址结果在 `timeout` 内重试；配置错误、认证失败、解析异常与取消直接传播；缓存上限 `max_cached`（默认 1024）。
- **多源兜底 `Manager`**：仅在上一供应源抛出 `TimeoutError` 时尝试下一个供应源，所有源共享同一份等待超时预算；回收失败时保留占用并报告错误。
- **`ClashProxy` 并发与安全边界**：
  - 控制器选路影响共享出口：同一 `ClashProxy` 实例已有未归还占用时，第二次 `get()` 以及 `switch`/`configure` 立即失败，不能用多个 Slot 包装同一个共享选择组并假装账号隔离。
  - 若控制器 URL 使用明文 `http`、非回环地址且设置了 `secret`，构造时会发出 `UserWarning`（防止 Bearer 凭据明文泄露）。
  - `cfg_tpl()` 默认使用 `GLOBAL` 选择组并生成随机控制器 `secret`。
  - VMess 订阅仅支持 TCP/WebSocket（其他传输明确失败）；仅当 `host` 非空时生成 `Host` 头；`tls` 只接受 `bool` 或 `""`/`"tls"`（拒绝数字 `0`/`1`）。
