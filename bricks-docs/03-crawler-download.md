---
description: "本章解决爬虫开发中最核心的传输问题：怎么发请求、选哪个 HTTP 客户端、如何模拟浏览器 TLS 指纹、如何高效复用连接池和 Cookie 会话，以及如何按请求动态切换下载器。"
---

# 第三章：爬虫下载

本章解决爬虫开发中最核心的传输问题：**怎么发请求、选哪个 HTTP 客户端、如何模拟浏览器 TLS 指纹、如何高效复用连接池和 Cookie 会话，以及如何按请求动态切换下载器**。

- 如果你直接用 `air.Spider` / `form.Spider`，框架已经自动帮你管好了默认会话复用，你通常只需要传一个 `downloader=...` 实例。
- 如果你想精细控制多下载器路由、自定义 `Interlace Graph`，或排查某个下载器的底层行为差异，本章就是完整指南。

## 先选型：8 种下载器怎么选？

Bricks 默认内置 `curl_cffi`，其余传输按需通过 `extra` 安装（默认导入路径不加载任何可选库）：

| 下载器 | 模块路径 | 同步 / 异步 | TLS 指纹伪装 | Slot 会话复用 | 安装 extra | 推荐场景 |
| --- | --- | --- | --- | --- | --- | --- |
| **curl_cffi（默认）** | `bricks.downloaders.curl_cffi` | 同步 + 异步 | 支持（如 `"chrome"`，可逐请求覆盖） | 支持 | 默认内置 | **首选通用后端**：性能好、支持 TLS 指纹、支持重复请求头 |
| **HTTPX** | `bricks.downloaders.httpx` | 同步 + 异步 | 不支持 | 支持 | `httpx` | 常规 API 抓取、需要完整逐跳请求快照与 `history` |
| **requests** | `bricks.downloaders.requests` | 仅同步 | 不支持 | 支持 | `requests` | 老项目迁移、依赖标准 `requests` CookieJar 语义 |
| **wreq** | `bricks.downloaders.wreq` | 同步 + 原生异步 | 支持（原生 Profile 如 `"Chrome149"`，可逐请求覆盖） | 支持 | `wreq`（Python ≥ 3.11） | Rust 原生高性能指纹下载 |
| **primp** | `bricks.downloaders.primp` | 同步 + 原生异步 | 支持（会话内指纹固定，如 `"chrome_146"`） | 支持 | `primp` | 轻量指纹下载（无需会话内动态换指纹时） |
| **requests-go** | `bricks.downloaders.requests_go` | 仅同步 | 支持（如 `"TLS_CHROME_LATEST"`） | 支持 | `requests-go` | 仅在显式接受 `verify=False` 时用于特殊 Go TLS 场景 |
| **Playwright** | `bricks.downloaders.playwright` | 同步 + 异步 | 真实浏览器（`page` 模式） | 显式装配 | `playwright` | 需要执行 JS、点击交互或渲染 SPA（见[第四章](04-browser-download.md)） |
| **Camoufox** | `bricks.downloaders.camoufox` | 同步 + 异步 | 反检测 Firefox 浏览器 | 显式装配 | `camoufox` | 强反爬浏览器场景（见[第四章](04-browser-download.md)） |

## 场景 1：在 Spider 或单次脚本里快速切换下载器

```python
from bricks import Request
from bricks.downloaders.curl_cffi import CurlCffiDownloader, AsyncCurlCffiDownloader
from bricks.spider import air

# 1. 直接单独调用下载器发一次请求（临时会话，用完即关）
downloader = CurlCffiDownloader(impersonate="chrome")
resp = downloader.fetch(Request("https://example.com"))
print(resp.status_code, resp.size())


# 2. 在 Air Spider 中使用异步 curl_cffi（框架自动为每个 Slot 装配异步会话）
class FastSpider(air.Spider):
    def make_seeds(self, context: air.InitContext, **kwargs):
        return [{"url": f"https://example.com/page/{i}"} for i in range(1, 6)]

    def parse(self, context: air.Context):
        return [{"url": context.response.url, "status": context.response.status_code}]


report = FastSpider(
    concurrency=4,
    downloader=AsyncCurlCffiDownloader(impersonate="chrome"),
).run()
```

> **性能提醒**：单独调用 `downloader.fetch(req)` 或无参 `DownloadNode()` 会**每次请求都新建并关闭一个临时 Client/Session**，无法复用 TCP/TLS 连接池，也不保留 Cookie。高频抓取同一站点时应使用 `air.Spider`（自动按 Slot 管理会话）或通过 `prepare_session()` 显式装配会话。

## 场景 2：一个节点内按 URL 动态路由多个下载器

同一个抓取流程里，经常会有“普通页面走默认下载器、特殊接口禁止重定向、某些路径切另一个客户端”的需求。

`DownloadNode` / `AsyncDownloadNode` 支持注册一个下载器字典，再注入一个轻量的 `select(request) -> str | None` 路由函数：

```python
from urllib.parse import urlsplit

from interlace import Graph, Runtime

from bricks import DownloadNode, Request
from bricks.downloaders.curl_cffi import CurlCffiDownloader


def select_downloader(request: Request) -> str | None:
    """按路径决定使用哪个下载器；返回 None 表示走 default。"""
    if urlsplit(request.url).path.startswith("/strict/"):
        return "strict"
    return None


node = DownloadNode(
    downloaders={
        "default": CurlCffiDownloader(impersonate="chrome"),
        "strict": CurlCffiDownloader(max_redirects=0),
    },
    default="default",
    select=select_downloader,
)

graph = Graph(entrypoint="download").add(download=node)
with Runtime() as runtime:
    runtime.register("crawl", graph)
    response = runtime.run("crawl", Request("https://example.com/strict/check"))[0].value
    print(response.status_code)
```

关键约定：
- `DownloadNode`（同步）与 `AsyncDownloadNode`（异步）均继承 `interlace.Node`，输入端口为 `request: Request`，输出端口为 `response: Response`。
- `select` 必须是**同步、快速、无副作用**的函数（即使在 `AsyncDownloadNode` 中也保持同步）；返回未注册的名称或非字符串会直接报错，不会静默回退。
- 节点在调用下载器之前会先复制 `Request`，确保下载器与 `select` 不会污染上游请求。
- 本地可运行完整示例：`uv run python -m examples.crawler_download https://example.com`（源码：[crawler_download.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_download.py)）。

## 场景 3：单次执行覆盖 TLS 指纹或跳过会话复用

有时大部分请求都要复用登录态和默认指纹，但**偶尔某一次请求**希望：
1. 换一个浏览器 TLS 指纹（比如本次改为 `"safari"`）；
2. 或者完全脱离当前 Slot 的登录会话（发一个“干净无 Cookie”的请求）。

这两种需求都通过执行配置 `context.options`（对应 `CrawlerOptions`）控制，无需修改 `Request` 结构：

### 3.1 单次覆盖指纹：`crawler.fingerprint.impersonate`

```python
from interlace import Graph, Runtime
from bricks import DownloadNode, Request

graph = Graph(entrypoint="download").add(download=DownloadNode())
with Runtime() as runtime:
    runtime.register("crawl", graph)
    response = runtime.run(
        "crawl",
        Request("https://example.com"),
        options={"crawler.fingerprint.impersonate": "chrome"},
    )[0].value
```

- 默认缺省或显式 `None` 不覆盖指纹，此时也不要求下载器实现指纹协议。
- 传入非空无首尾空白的字符串时，节点调用下载器的可选协议 `FingerprintDownloader.fetch_with_fingerprint` / `AsyncFingerprintDownloader.fetch_with_fingerprint`。
- **不会破坏原会话**：在支持会话内切换指纹的后端（`curl_cffi`、`wreq`、`requests-go`）中，仅影响本次请求，Cookie 照常保留，后续未覆盖请求仍沿用原指纹。
- 不支持指纹的后端（`HTTPX`、`requests`、浏览器）或会话指纹固定的 `primp` 会话在收到变更要求时会明确报错，绝不静默忽略。

### 3.2 单次跳过会话复用：`crawler.session.reuse = False`

```python
from bricks import DownloadNode
from bricks.downloaders.curl_cffi import CurlCffiDownloader

node = DownloadNode(
    slot_downloaders,  # 默认复用 Slot 会话
    isolated_downloaders={"default": CurlCffiDownloader()},  # 禁用复用时使用临时下载器
)

# 本次执行走 isolated_downloaders，不读取也不污染当前 Slot 的 CookieJar
# runtime.run("crawl", req, options={"crawler.session.reuse": False})
```

- `crawler.session.reuse` 默认为 `True`（仅接受 `bool`）；设为 `False` 时无需 `Slot`，走 `isolated_downloaders`（未装配则明确报错）。
- 配置作用于当前 Graph execution 内的全部下载，**不会随跨图事件继承**。
- 单元测试里直接调用节点时，可使用 Interlace 公开的 `bind_context`：
  ```python
  from interlace.spi import bind_context

  ctx = bind_context(lambda event: None, None, options={"crawler.session.reuse": False})
  response = node.execute({"request": Request("https://example.com")}, ctx).value
  ```

## 场景 4：自定义下载器与 Slot 会话装配

### 4.1 用窄协议编写自己的下载器

不需要继承任何基类，只要实现 `fetch` 即可结构化替换：

```python
from bricks import Request, Response


class MockDownloader:
    """最简自定义同步下载器（异步版写成 async def fetch 即可）。"""

    def fetch(self, request: Request) -> Response:
        return Response(b"hello", status_code=200, url=request.url, request=request)
```

> **契约红线**：自定义下载器不得修改入参 `Request`、不得把单次请求/响应保存在共享实例属性中；仅把网络传输失败转为 `Response(status_code=-1, error=...)`，配置错误、编程错误和取消/控制异常必须原样抛出。

### 4.2 用 Slot 隔离每个并发执行链的会话

在 Interlace 中，**Slot 代表一条逻辑执行链的资源槽**（同槽串行，不同槽并发，不绑定物理线程）。当你想自己组装 `Graph` 并实现多并发 Cookie 隔离时，把会话装进 `Slot` 即可：

```python
from collections.abc import Mapping

from interlace.engine import Slot, SlotPool
from bricks import Downloader, DownloadNode
from bricks.downloaders.curl_cffi import CurlCffiDownloader

factory = CurlCffiDownloader(impersonate="chrome")
sessions = [factory.prepare_session() for _ in range(2)]

# 为每个 Slot 放入独立会话
pool = SlotPool([
    Slot({"crawler.downloaders": {"default": s}}) for s in sessions
])

# 节点通过同步解析函数读取当前 Slot 对应的下载器
node = DownloadNode(lambda slot: slot["crawler.downloaders"])

# ... 运行 Runtime 后，由调用方先关闭 Runtime，再逐个 close_session 与 pool.close() ...
for s in sessions:
    factory.close_session(s)
pool.close()
```

> **重要提醒**：
> - `SlotPool.close()` **不会**自动帮你关闭放进 Slot 里的会话或客户端；装配方必须先停 `Runtime`，再成对调用 `close_session`（完整示例见 [crawler_session.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_session.py)）。
> - `Slot` 归还池后 Cookie 仍保留，后续根执行链可能复用该槽，因此 **Slot 不自动等于账号**；多账号场景需按账号隔离会话或池。
> - **异步会话的事件循环约束**：异步会话（`AsyncCurlCffiSessionDownloader`、`AsyncHttpxSessionDownloader` 等）记录创建时的事件循环，**必须在同一个事件循环内使用与 `await close_session(...)`**，切勿在后台执行器用完后在外层另起 `asyncio.run(...)` 关闭。

### 4.3 按代理自动分会话：`ProxySessions` 与 `AsyncProxySessions`

因为 HTTP 客户端会话的代理一般在创建时固定（且固定会话拒绝 `Request.proxy`），如果你希望**同一个 Slot 内根据每次请求的 `Request.proxy` 自动懒建并按 LRU 复用独立会话**，可以直接用内置的代理会话路由器（这也是 `air.Spider` 自动会话的底层实现）：

```python
from bricks.downloaders.curl_cffi import CurlCffiDownloader, AsyncCurlCffiDownloader
from bricks.downloaders.proxy_sessions import ProxySessions
from bricks.downloaders.async_proxy_sessions import AsyncProxySessions

# 同步版：放在单个 Slot 中，最多保留 4 个代理的会话，超出按 LRU 关闭最久未用的会话
sync_router = ProxySessions(CurlCffiDownloader(), max_sessions=4)

# 异步版：同一事件循环内并发安全（支持回调里 asyncio.gather）
async_router = AsyncProxySessions(AsyncCurlCffiDownloader(), max_sessions=4)
```

两者的核心机制：
- **隔离粒度**：按“Slot × 代理地址（`None` 为直连）”分别懒建会话与 CookieJar，转发前自动清除 `Request.proxy`，收到响应后把 `response.request.proxy` 还原为原始代理。
- **同步 `ProxySessions`**：依赖 Interlace 同槽串行语义，不加锁；不得跨 Slot 共享同一实例；停止所有下载后调用 `close()`，全部会话依次尝试关闭，若有多个失败会通过 `__context__` 链接并抛出最后一个（`KeyboardInterrupt` 等 `BaseException` 立即传播）。
- **异步 `AsyncProxySessions`**：构造时不需要运行中的事件循环，首次 `await fetch` 时在当前事件循环懒建；按代理地址使用独立的引用计数门控锁保证同代理并发请求只 `prepare_session` 一次，同时慢代理不会阻塞其他代理建会话；跟踪每个会话的在途请求数，被 LRU 淘汰但仍在途的会话延后到在途归零再关闭（延后关闭的异常保留最近 16 条，在 `await aclose()` 时一并抛出）；若从未创建过任何会话，可直接无事件循环调用 `close_unused()`。
- **Air 自动装配规则**：在 `air.Spider` 中，只要未手工注入 `slots`、`spider.session.reuse` 为 `True`、下载器实现了同步或异步会话协议（`fetch`/`prepare_session`/`close_session` 同步异步类别一致）且 `getattr(downloader, "slot_session_reuse", True)` 为 `True`，框架就会按 `concurrency` 自动装配 `ProxySessions` / `AsyncProxySessions` 并在关闭时配对清理（异步会话通过共享事件循环内的临时清理图安全关闭）。浏览器下载器声明了 `slot_session_reuse = False`，退出自动装配。

---

## 参考手册：协议与各后端实现边界

以下汇总全部下载协议与各传输后端的精确行为边界，便于排障和选型核对。

### 通用协议与统一会话校验

- **协议家族**（位于 `bricks.downloaders`）：
  - 基础：`Downloader.fetch(Request) -> Response`、`AsyncDownloader.fetch(Request) -> Response`
  - 可选指纹：`FingerprintDownloader.fetch_with_fingerprint(request, *, impersonate)`、`AsyncFingerprintDownloader`
  - 可选会话：`SessionDownloader.prepare_session(*, proxy=None)` / `close_session(session)`、`AsyncSessionDownloader`
- **统一会话生命周期基类**：`curl_cffi`、`HTTPX`、`wreq`、`primp`、`requests`、`requests-go` 的会话统一按固定顺序校验：① 异步事件循环归属（跨循环报 `RuntimeError`）→ ② 关闭状态（关闭后调用报 `RuntimeError`，重复关闭安全）→ ③ `Request.proxy`（会话内非 `None` 报 `ValueError`）→ ④ 请求级指纹校验。
- **显式 `Cookie` 请求头与重定向通用边界**：
  - `Request.headers["Cookie"]` 与 `Request.cookies` 不可同时设置（模型层直接拒绝）。
  - `requests` 保留显式 `Cookie` 头原值且不合并 Jar；`curl_cffi`、`HTTPX`、`wreq`、`primp` 在会话 Jar 非空时明确拒绝手工 `Cookie` 头，防止静默合并或覆盖。
  - 显式 `Cookie` 头与 `Request.cookies` 只承诺随**初始请求**发送：自动重定向时，`requests`、`requests-go`、`HTTPX` 不再发送显式 `Cookie` 头，`curl_cffi` 在重定向中途收到 `Set-Cookie` 后改为只发送会话 Cookie。需逐跳精确控制 Cookie 时，请设 `allow_redirects=False` 自行跟随。
  - 允许自动重定向时，无法解析或非 `http`/`https` 的跳转目标统一转换为 `Response(status_code=-1, error=...)`。

### curl_cffi 实现边界

- 默认配置：`verify=True`、`trust_env=False`、`max_redirects=20`、`impersonate=None`（默认不模拟浏览器、不执行 JS、不自动加浏览器默认请求头）。
- 支持缓冲响应、内存 JSON/表单/multipart 上传及**重复请求头**；Cookie、重定向和解压交给 libcurl。
- `trust_env=False` 时显式禁用环境代理（`proxies={"all": ""}`）并以空 `CURLOPT_NOPROXY` 屏蔽 `NO_PROXY`，确保显式代理不会被环境变量绕过。
- 同步会话禁用线程局部句柄，支持同 Slot 串行跨线程使用（不可多线程并发调用同一会话）；异步会话遵守事件循环归属。
- `Request.timeout` 为 libcurl 单次传输总超时（含自动重定向），`None` 不设超时。
- 服务端下发非 UTF-8 的 `Set-Cookie`（如 GBK 站点）导致无法解码时转为 `status_code=-1`；仅明确网络错误码转为 `-1`，未知/配置/非法指纹异常直接抛出。
- `Response.request` 保留初始请求（不含 libcurl 自动补充的 Cookie 等头）；`history` 仅包含重定向 URL、状态码、原因和响应头，不含逐跳请求体或耗时。

### requests 实现边界

- 仅提供同步 `RequestsDownloader` / `RequestsSessionDownloader`；默认 `verify=True`、`trust_env=False`、`max_redirects=20`。
- 会话固定代理逐请求显式传入，即便 `trust_env=True` 也不会被环境代理覆盖。
- **不支持重复请求头**（发现同名重复请求头抛出 `ValueError`）；保留重复响应头，`history` 包含逐跳响应与实际请求快照。
- `Request.timeout` 作用于连接与读取阶段（不是整个重定向链总超时）。
- `Request.cookies` 按初始 URL 创建 host-only Cookie（HTTPS 请求自动带 `Secure`），不会随重定向泄漏到子域、其他主机或降级 HTTP；同主机同名同路径时优先于会话 Cookie。
- 公共后缀（PSL）校验同时作用于接收与发送两个方向。

### HTTPX 实现边界

- 可选依赖（`httpx` extra），提供 `HttpxDownloader` / `AsyncHttpxDownloader` 及 `HttpxSessionDownloader` / `AsyncHttpxSessionDownloader`（支持注入外部 `Client`/`AsyncClient`，由调用方管理关闭）。
- 默认 `verify=True`、`trust_env=False`、`max_redirects=20`；自动解压响应并保留重复响应头与 `Set-Cookie`（`size()` 可能与 `Content-Length` 不同）。
- HTTPX 以 ASCII 写 Cookie 头，服务端下发的非 ASCII Cookie 会在请求后从会话 Jar 移除以防污染后续请求；重定向中途写入非 ASCII Cookie 失败返回 `status_code=-1`。
- `Request.timeout` 作用于连接/读/写/连接池等待阶段，不是整个重定向链总截止时间；`Response.cost` 记录请求构造完成到响应转换的耗时。
- 成功响应的 `Response.request` 为最终实际请求快照（`body_type="raw"`，查询参数已合入 URL，Cookie 在实际请求头），`history` 含逐跳响应与请求；不支持 TLS 指纹。

### wreq 实现边界

- 可选依赖（`wreq` extra，仅支持 Python ≥ 3.11），提供同步 `blocking.Client` 与原生异步 `Client`，支持连接池、Cookie 存储和逐请求指纹。
- `impersonate` 使用原生大小写敏感 Profile 名称（如 `"Chrome149"`、`"Firefox151"`），不自动转换 `curl_cffi` 名称；会话内请求级覆盖可能使用不同连接池连接，但共享原客户端 Cookie 存储。
- 保留重复请求头和响应头；`Response.request` 为初始请求快照；`history` 含重定向 URL、状态码（`int`）和响应头，不含逐跳请求体或耗时，未提供 reason 时为空串。
- `Request.timeout` 为连接到响应体读完的总时限；**不支持 `CONNECT` 方法**（发请求前明确失败）。

### primp 实现边界

- 可选依赖（`primp` extra，锁定 `2.0.0`），支持 `impersonate="chrome_146"` 和可选 `impersonate_os`，适配器按公开预设表预校验指纹名（避免原生库对未知指纹静默回退）。
- **会话内指纹固定**：允许省略指纹、`None` 或传入相同名称，指定不同指纹直接报错；需切换指纹请用 `crawler.session.reuse=False` 或独立 Slot。
- primp 2.0.0 无原生 `Client.close`，`close_session` 仅清除包装器引用并使后续调用报 `RuntimeError`（异步会话仍要求在创建它的事件循环内关闭）；异步响应通过 `stream=True` + `aread()` 缓冲，避免阻塞事件循环。
- **不提供 `trust_env` 开关**（遵循原生 `PRIMP_PROXY` 等规则）；拒绝重复请求头；响应头已合并；响应 Cookie 仅暴露名称和值（无完整 Domain/Path 属性）；不提供 `history`、reason 和实际发送请求快照。

### requests-go 实现边界

- 可选依赖（`requests-go` extra，锁定 `1.0.9`），**仅提供同步** `RequestsGoDownloader` / `RequestsGoSessionDownloader`（不把原生线程池 `AsyncSession` 伪装为可取消异步下载器）。
- **证书校验限制**：实测原生 1.0.9 Go 后端会接受无效 HTTPS 证书，因此默认 `verify=True` 时适配器在发请求前**直接拒绝 HTTPS**；仅在调用方显式传入 `verify=False` 时启用：
  ```python
  from bricks.downloaders.requests_go import RequestsGoDownloader

  # 显式接受该后端不校验 HTTPS 证书的限制
  downloader = RequestsGoDownloader(verify=False, impersonate="TLS_CHROME_LATEST")
  ```
- 支持原生指纹名（如 `TLS_CHROME_LATEST`、`TLS_FIREFOX_LATEST`）与会话内逐请求覆盖（按名称在当前会话内缓存副本，不同 Slot 不共享）；`close_session` 执行完整上下文退出以释放原生 Go 会话。
- 适配器会从原始 `Set-Cookie` 重新解析属性，修复原生库把 host-only Cookie 扩大成域 Cookie 的问题。
- HTTPS 超时只接受正整数秒（拒绝 `None` 和非整数，防止原生库静默替换为 15 秒）；拒绝重复请求头和 HTTPS 显式 `Content-Length`；Go 后端抛出的 `TLSClientExeption` 缺少稳定错误码，原样传播不猜测分类。
