---
description: "当目标页面依赖前端 JavaScript 渲染、复杂签名计算、滑块/交互操作，或必须使用真实浏览器内核时，HTTP 客户端就不够用了。"
---

# 第四章：浏览器下载

当目标页面依赖前端 JavaScript 渲染、复杂签名计算、滑块/交互操作，或必须使用真实浏览器内核时，HTTP 客户端就不够用了。

Bricks 内置了 **Playwright** 与 **Camoufox** 两个浏览器下载器：它们共用同一套页面下载、API 请求与会话生命周期管理，只是底层启动的浏览器不同（Chromium/Firefox/WebKit vs 反检测 Firefox）。

## 安装与准备工作

浏览器和驱动不会在运行时自动下载，使用前需手动安装对应 extra 和浏览器二进制文件：

```bash
# 安装 Python 依赖（固定 Playwright 1.62.0、Camoufox 0.5.6）
uv sync --extra playwright --extra camoufox

# 安装浏览器二进制（Playwright 按需装 chromium / firefox / webkit）
uv run python -m playwright install chromium
uv run python -m camoufox fetch official/stable/152.0.4-beta.30
```

> Linux 服务器运行还需安装对应浏览器的系统共享库（如 `playwright install-deps chromium`）。Camoufox 默认禁用内置附加扩展，避免因扩展下载失败阻塞启动。

| 模块 | 同步下载器 | 异步下载器 | 适用场景 |
| --- | --- | --- | --- |
| `bricks.downloaders.playwright` | `PlaywrightDownloader` | `AsyncPlaywrightDownloader` | 常规前端渲染、页面交互、多引擎支持（`chromium` 默认 / `firefox` / `webkit`） |
| `bricks.downloaders.camoufox` | `CamoufoxDownloader` | `AsyncCamoufoxDownloader` | 需要更强反指纹检测能力的 Firefox 渲染场景 |

## 两种请求模式：`page` vs `api`

同一个浏览器会话支持两种互补模式，**共享同一个 `BrowserContext` 的 Cookie**：

| 模式 | 底层发送方式 | 返回内容 | 执行页面 JS | 支持方法与请求体 | Cookie 与 TLS |
| --- | --- | --- | --- | --- | --- |
| **`page`（默认）** | 在复用的 Tab 中 `page.goto()` | 默认渲染后 DOM HTML（可选原始主文档响应） | 是 | 仅无请求体 `GET` | 浏览器真实 TLS 与 Context Cookie |
| **`api`** | `context.request.fetch()` | 原始 HTTP 响应体 | 否 | `GET`/`POST`/`PUT`/`PATCH`/`DELETE` 等（支持 JSON/表单/multipart，拒绝 `CONNECT`） | 共享 Context Cookie，但走 Node.js HTTP 栈（**无浏览器 TLS 指纹**） |

## 场景 1：API 登录 + Page 渲染抓取（复用同一个 Tab）

不要在批量抓取时反复调用临时 `downloader.fetch(req)`——每次临时 `fetch` 都会启动再关闭整个 driver、Browser 和 Context，非常慢。

批量抓取的标准姿势是用 `prepare_session()` 复用会话，并混用 `fetch_api()` 与 `fetch_page()`：

```python
from bricks import Request
from bricks.downloaders.camoufox import CamoufoxDownloader

downloader = CamoufoxDownloader()
session = downloader.prepare_session()
try:
    # 1. 用 api 模式提交 POST 登录，服务端返回的 Set-Cookie 会自动写入当前 BrowserContext
    login_resp = session.fetch_api(
        Request("https://example.com/api/login", method="POST", body={"token": "demo"})
    )
    print("登录状态:", login_resp.status_code)

    # 2. 用 page 模式访问受保护页面：首次调用创建 Tab，后续导航复用同一个 Tab，自动携带登录 Cookie
    account = session.fetch_page(Request("https://example.com/account"))
    orders = session.fetch_page(Request("https://example.com/orders"))
    print("账号页标题:", account.css_first("h1", output="text"))
    print("订单数量:", len(orders.css(".order-row", output="node")))
finally:
    downloader.close_session(session)
```

## 场景 2：等待异步内容与页面交互（`after_load`）

SPA 页面经常在 `load` 事件后还要等接口渲染出真实数据。通过 `after_load` 回调直接操作原生 Playwright `Page`，显式等待目标元素出现、点击按钮或执行 JS：

```python
from bricks import Request
from bricks.downloaders.playwright import PlaywrightDownloader


def wait_and_expand(page) -> None:
    """等待商品列表渲染完成，再点击展开更多。"""
    page.wait_for_selector(".product-card", timeout=10_000)
    more = page.locator("button.load-more")
    if more.is_visible():
        more.click()
        page.wait_for_selector(".product-card:nth-child(20)", timeout=10_000)


downloader = PlaywrightDownloader(
    browser_type="chromium",
    wait_until="domcontentloaded",
    after_load=wait_and_expand,       # 同步下载器传同步函数；异步下载器传 async def
    content_mode="html",              # 默认 "html" 返回回调后的 DOM；"response" 返回原始主文档响应体
)

session = downloader.prepare_session()
try:
    resp = session.fetch_page(Request("https://example.com/spa/products"))
    print("渲染后商品数:", len(resp.css(".product-card", output="text")))
finally:
    downloader.close_session(session)
```

## 场景 3：共享一个 Browser，但每个 Tab 使用不同代理

在 Playwright 中，代理绑定在 `BrowserContext` 上。由于每个 Bricks 浏览器会话独占一个 `BrowserContext` 和一个复用 Tab，你可以只启动一个 `Browser` 进程，却给不同会话分配不同代理，大幅节省内存：

```python
from playwright.sync_api import sync_playwright

from bricks import Request
from bricks.downloaders.playwright import PlaywrightDownloader

with sync_playwright() as driver:
    browser = driver.chromium.launch(headless=True)
    # 注入外部 Browser 时，由你负责关闭 browser，关闭单个会话不会影响其他会话
    downloader = PlaywrightDownloader(browser=browser)

    s1 = downloader.prepare_session(proxy="http://127.0.0.1:8081")
    s2 = downloader.prepare_session(proxy="http://127.0.0.1:8082")
    try:
        r1 = s1.fetch_page(Request("https://example.com"))
        r2 = s2.fetch_page(Request("https://example.com"))
    finally:
        downloader.close_session(s1)
        downloader.close_session(s2)
        browser.close()
```

> 完整的异步浏览器 + Interlace Graph 示例见 [examples/crawler_browser.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_browser.py)。

## 场景 4：与 `air.Spider` 配合使用时的注意事项

同步与异步浏览器下载器均显式声明了 **`slot_session_reuse = False`**，因此 `air.Spider` **不会**自动为每个并发 Slot 启动浏览器（避免误配置导致瞬间拉起大量浏览器进程耗尽内存）。

如果你要在异步场景下用浏览器复用会话，请：
1. 在运行该节点的**同一个事件循环**内调用 `await downloader.prepare_session(...)` 准备会话；
2. 通过 `session.closed` 检查会话是否因导航超时/断连已关闭，必要时重建；
3. 停止执行前，在同一事件循环内调用 `await downloader.close_session(session)`。

---

## 参考手册：配置项、模式限制与底层边界

### 构造参数限制

- `PlaywrightDownloader`：`browser_type` 支持 `"chromium"`（默认）、`"firefox"`、`"webkit"`；`mode` 支持 `"page"`（默认）或 `"api"`；`content_mode` 支持 `"html"`（默认）或 `"response"`。
- `CamoufoxDownloader`：使用 Firefox；`browser_version` 选择已安装版本，`launch_options` 可传原生 `os`、`config`、`humanize` 等参数（内部深复制）。
- **保留字段不可混入**：`headless`、`proxy`、`persistent_context`、`user_data_dir` 不能放进 `launch_options`；代理应通过 `prepare_session(proxy=...)`（或临时 fetch 的 `Request.proxy`）设置，证书策略通过 `verify` 设置，`context_options` 不得覆盖这两项。
- **不伪装为 TLS 指纹协议**：浏览器下载器不实现 `FingerprintDownloader`，传入 `crawler.fingerprint.impersonate` 会明确报错；Camoufox 共享 `Browser` 时也不承诺每个 Tab 具备独立设备指纹或自动按代理改写时区/GeoIP/WebRTC。

### Cookie、请求头与路由拦截边界

- **重复请求头与禁止头**：`page` 与 `api` 均拒绝重复请求头；`page` 额外拒绝手工 `Host`、`Cookie`、`Content-Length`（请改用 `Request.cookies`），且仅接受无请求体的 `GET`，也不能关闭浏览器的自动重定向。
- **`Request.cookies` 仅限本次请求**：请求前按 URL 写入 `BrowserContext` Jar，请求结束后精确撤销（同作用域合并一次 `clear_cookies` 往返）并恢复被覆盖的原 Cookie（包含值、过期时间、HttpOnly 等全部属性）；服务端在本次请求中下发或改写的 Cookie 保留在会话中。无 `Request.cookies` 时不产生额外 Jar 读写。
- **`api` 模式手工 `Cookie` 头**：Playwright 1.62.0 在请求头已有 `Cookie` 时不读取 Context Jar，首跳按原值发送不合并，因此即使 Jar 非空也不拒绝；自动重定向后续跳会丢弃手工头改用 Jar，需逐跳精确控制请用 `allow_redirects=False` 自行跟随。
- **`page` 模式自定义请求头与性能/安全边界**：
  - 自定义请求头仅在初始主文档导航时通过 `page.route` 注入（子资源和 `after_load` 中的后续请求不携带），导航后立即取消路由。
  - **性能提醒**：启用 `page.route` 会让每个子资源往返 Python 处理器并关闭浏览器 HTTP 缓存（多子资源页面实测耗时约 3 倍、请求量约 4 倍）；没有自定义请求头时不安装路由，仅需 UA 等固定头建议直接用 `context_options`。
  - **跨源重定向凭据提醒**：Playwright 路由处理器只在初始导航触发一次，浏览器会把覆盖的请求头（**含 `Authorization`**）带到该导航的全部重定向跳（包括跨源），Playwright 公开 API 无法逐跳剥离。若需防止凭据泄漏到第三方源，请改用 `api` 模式加 `allow_redirects=False` 自行跟随，或确认目标不跨源重定向。
- **`content_mode` 差异**：
  - `"html"`（默认）：返回回调结束后的 UTF-8 DOM 快照，URL 取当前 Page，状态和头取最后主文档 HTTP 响应（移除 `Content-Length`、`Content-Encoding`、原 `Content-Type`、`Digest`、`ETag` 等不再适用的实体头）。
  - `"response"`：返回最后主文档原始响应体与响应头（仍执行页面脚本与回调，但不把 DOM 改写混入响应体）。
  - 两种模式的 `Response.request` 均为初始输入快照，`history` 当前为空。

### Tab 恢复、错误分类、超时与作用域

- **Tab 复用与崩溃重建**：首次 `page` 下载才创建 Tab；若 Tab 被关闭或渲染进程崩溃（触发 `crash` 事件），会话会丢弃旧 Tab 并在下次请求前自动重建，**会话与 Cookie 保持有效**。
- **超时映射**：`Request.timeout`（秒）转为 Playwright 毫秒；**`None` 有意映射为 `0`**（在 Playwright 中表示禁用原生超时、无限等待）。`max_redirects` 与 `allow_redirects=False` 仅作用于 `api` 模式。
- **哪些错误返回 `status_code=-1` vs 原样抛出**：
  - 严格依据 Playwright 错误信息**首行的具体错误码**判定（不用宽泛词匹配，避免误伤配置错误）：
    - **返回 `-1` 并关闭会话**：明确的页面导航 `TimeoutError`。
    - **返回 `-1` 但保留会话**：Chromium 导航 `net::ERR_*`（`ERR_ABORTED` 与 `ERR_INVALID_URL` 除外，原样传播）；Firefox/Camoufox 网络与证书错误（`NS_ERROR_CONNECTION_REFUSED`、`NS_ERROR_UNKNOWN_HOST`、`NS_ERROR_NET_*`、`NS_ERROR_PROXY_*`、`NS_ERROR_UNKNOWN_PROXY_HOST`、`NS_ERROR_OFFLINE`、`SEC_ERROR_*`、`SSL_ERROR_*`、`MOZILLA_PKIX_ERROR_*` 及重定向循环）；`api` 模式 Node 套接字错误（`ECONNREFUSED`、`ECONNRESET`、`ENOTFOUND`、`ETIMEDOUT`、`EPROTO`、`EPIPE`、`EHOSTDOWN`、代理 CONNECT 中断）、请求超时、证书校验失败和重定向超限。
    - **原样传播并保留会话**：未分类 Playwright 错误、导航或回调期间 Tab 渲染进程崩溃（明确报 `RuntimeError("browser tab crashed during page navigation")` 并丢弃旧 Tab 供下次重建）、没有主文档响应、`after_load` 用户回调异常。
    - **关闭会话并传播**：取消（含 `KeyboardInterrupt` 等非 `Exception` 中断）或 `Browser` 已断开。
- **只读 `session.closed` 属性**：供装配方判断会话是否已因超时/取消/断连关闭；一旦关闭即拒绝后续下载，不自动重建。并发关闭共享同一次清理并收到相同错误；清理失败后再次关闭会重新抛出该错误。异步取消 `Context` 创建或会话关闭时，会等待原生清理完成后再传播取消，防止泄漏到外部 `Browser`。
- **线程与事件循环作用域**：
  - 同步会话**绑定创建线程**（按线程对象判定），不得把主线程建好的同步会话交给其他工作线程使用或关闭。
  - 异步会话**绑定创建事件循环**，跨循环使用或关闭明确报 `RuntimeError`。
  - 单个会话拒绝并发或嵌套下载；需要并发请创建多个独立会话。固定代理会话同样拒绝 `Request.proxy`，更换代理需重新 `prepare_session`。
