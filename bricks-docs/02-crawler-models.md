---
description: "在写爬虫时，你每天打交道最多的就是 4 个核心对象：Request（怎么发请求）、Response（怎么读响应与 Cookie）、Items（怎么整理提取到的记录），以及两类配置模型 CrawlerOptions / SpiderSetti"
---

# 第二章：爬虫领域模型

在写爬虫时，你每天打交道最多的就是 4 个核心对象：**`Request`**（怎么发请求）、**`Response`**（怎么读响应与 Cookie）、**`Items`**（怎么整理提取到的记录），以及两类配置模型 **`CrawlerOptions` / `SpiderSettings`**。

这一章用大量日常场景演示它们的用法，并在每节末尾列出关键细节与避坑指南。

## Request：构造与编辑请求

`Request` 只描述请求本身的数据，不绑死任何下载器，也不隐式保存重试状态或会话状态。

### 常见请求体写法（JSON / 表单 / 文件上传 / 原始文本）

```python
from bricks import Request, UploadFile

# 1. GET + 查询参数（列表值会展开为重复参数 ?tag=a&tag=b）
search = Request(
    "https://example.com/search",
    params={"q": "python", "tag": ["async", "crawler"], "debug": False},
)

# 2. POST JSON（body_type="auto" 时，dict/list/tuple 默认按 JSON 编码并补 Content-Type）
create = Request(
    "https://example.com/api/items",
    method="POST",
    body={"title": "Bricks", "active": True},
)

# 3. POST 表单（application/x-www-form-urlencoded）
login = Request(
    "https://example.com/login",
    method="POST",
    body={"user": "alice", "remember": True, "role": ["reader", "editor"]},
    body_type="form",
)

# 4. POST 文件上传（multipart/form-data，基于内存字节或文本）
upload = Request(
    "https://example.com/upload",
    method="POST",
    body_type="multipart",
    body={
        "description": "月度报表",
        "file": UploadFile("report.txt", b"hello bricks", "text/plain"),
    },
)

# 5. POST 原始 XML 或已有 JSON 字符串（避免被再次 JSON 转义）
raw_json = Request(
    "https://example.com/webhook",
    method="POST",
    body='{"event":"ping"}',
    body_type="raw",
    headers={"Content-Type": "application/json"},
)
```

#### `body_type` 五种模式速查

| `body_type` | 支持输入与编码方式 | `Content-Type` 行为 |
| --- | --- | --- |
| `auto`（默认） | `dict`/`list`/`tuple` 编码为 JSON；`str` 按 UTF-8 编码；`bytes` 原样保留 | 编码为 JSON 且未手工指定时自动添加 `application/json` |
| `json` | JSON 对象、数组、字符串、数字、布尔值（拒绝 `bytes`、`NaN`、`Infinity`） | 未手工指定时自动添加 `application/json` |
| `form` | 字典或有序键值对，列表展开为重复字段，`None` 省略；`str`/`bytes` 视为已编码表单 | 未手工指定时自动添加 `application/x-www-form-urlencoded` |
| `multipart` | 字典或有序键值对，值可为标量、`bytes`、`UploadFile` 或列表 | 始终覆写为带实际 `boundary` 的 `multipart/form-data` |
| `raw` | `str` 按 UTF-8 编码，`bytes` 原样保留 | 不自动添加，由调用方通过 `headers` 指定 |

> **小细节**：
> - 所有模式中 `body=None` 表示无请求体；HTTP `method` 不会随传入 `body` 自动从 `GET` 改为 `POST`，发 POST 时记得写 `method="POST"`。
> - 查询参数、`form` 和 `multipart` 中的布尔值统一序列化为小写 `true` / `false`（与 JSON 一致），数字用 `str()`；需要 `"True"` 或 `"1"` 时请先自行转为字符串。
> - 显式 `body_type="json"` 会给字符串加引号（`"abc"` 变成 `'"abc"'`），如果你手里已经是 JSON 文本，请用 `body_type="raw"` 并手工设置 `Content-Type`。
> - `UploadFile` 只接收内存中的 `bytes` 或 `str`，不打开本地文件句柄，也不支持流式上传。

### 在 Hook 中修改与派生 Request

`Request` 允许原地编辑 `headers`、`params`、`cookies`、`body` 和 `body_type`，非常适合在 `BEFORE_REQUEST` 插件里加签名、改请求头或切代理：

```python
req = Request("https://example.com/api", method="POST", body={"page": 1})

# 1. 原地修改请求头（查询不区分大小写；赋值会替换同名头，add 追加重复头）
req.headers["X-Token"] = "secret"
req.headers.add("X-Tag", "a")
req.headers.add("X-Tag", "b")

# 2. 原地修改查询参数（键名区分大小写）
req.params["page"] = "2"
req.params.add("filter", "in_stock")

# 3. 修改 body 或切换 body_type 会自动重编码并清除旧 Content-Length
req.body = {"page": 2}
as_form = req.copy(body_type="form")  # 派生独立副本，不影响原 req
```

#### 修改与复制的关键契约

- **共享与隔离**：`request.body` 读取的是编码后的 `bytes | None`，内部保存只读原始数据快照；修改失败时保留原状态。`copy()` 会隔离 `headers`、`params`、`cookies` 三个可变容器，只重新校验被覆盖的字段：
  - 未覆盖 `body`、`body_type`、`headers`：原样保留请求头与请求体字节（含已被手工删掉的自动 `Content-Type`）。
  - 仅覆盖 `headers`：请求体字节不变（`multipart` 保留原 boundary）；新 `headers` 缺少 `Content-Type` 时补回匹配类型，显式提供的 `Content-Type` / `Content-Length` 原样保留。
  - 覆盖 `body` 或 `body_type`：重新编码并清除旧 `Content-Length`（包括传入 `headers` 中的），同步更新自动生成的 `Content-Type`（`multipart` 始终更新为新 boundary）。
- **多值容器语义**：`headers`（`MutableHeaders`）和 `params`（`QueryParams`）的 `update()` 遵循普通映射语义，传入另一个多值容器时只取每个键的最后一个值。需要保留全部重复项时，遍历 `source.raw` 逐项调用 `add(name, value)` 或直接整体赋值容器。`headers` 赋值会把该名称移到末尾，迭代与 `len()` 按不区分大小写的名称计数；`QueryParams` 相等性比较每个键的全部有序值（与普通 `Mapping` 比较时要求每个键仅含单个匹配值）。
- **`Cookie` 头与 `Request.cookies` 严格互斥**：两者不能同时存在。只要设置了 `request.cookies`，再去写 `request.headers["Cookie"]` 或 `headers.add("Cookie", ...)` 就会抛出 `ValueError`，反之亦然，且失败时不改变原状态。`request.cookies`（`RequestCookies`）接受空值、合法 cookie-octet 或双引号包裹值，不自动转义；`MutableHeaders.update()` 与 `RequestCookies.update()` 均先整批校验，任一条目非法或违反互斥约束时保留原容器不变。被整体替换下来的旧容器与请求脱离。
- **`proxy` 校验**：`Request.proxy` 要求是非空字符串且不含空白或控制字符（或 `None`）；具体协议和端口校验交给下载器或 `bricks.proxies.format_proxy`。
- **公共属性类型**：`MutableHeaders`、`Headers`、`QueryParams`、`RequestCookies`、`Cookies`、`Items` 均从 `bricks.models` 导出（不在顶层 `bricks` 导出）。

## cURL 一键导入与导出

抓包调试时，直接把浏览器开发者工具里的“复制为 cURL (bash)”粘贴进代码，是最高效的还原请求方式：

```python
from bricks import Request

# 从 cURL 导入
req = Request.from_curl(
    "curl 'https://example.com/api/list' "
    "-H 'Accept: application/json' "
    "-H 'Authorization: Bearer demo-token' "
    "-b 'sid=abc123' "
    "--data-raw '{\"page\":1}'"
)
print(req.method, req.url, req.cookies)

# 导出回 cURL（方便排查问题或贴给同事复现）
print(req.to_curl())
```

如果 cURL 里引用了本地文件（`-F 'file=@...'` 或 `--data-binary @...`），Bricks **不会偷偷读取磁盘文件**，而是通过 `files` 参数显式传入字节内容：

```python
upload = Request.from_curl(
    "curl https://example.com/upload -F 'file=@report.txt;type=text/plain'",
    files={"report.txt": b"file contents"},
)

# 包含二进制或 NUL 字节的请求体导出时需显式给出 body_file 占位路径（不自动写盘）
cmd = upload.to_curl(body_file="request-body.bin")
```

### cURL 转换边界

- 仅解析单条 POSIX cURL 命令，**不执行 shell、不展开变量、不读本地文件**；不支持 Bash `$'...'` 转义串或 PowerShell 语法。
- 支持选项：URL、`-X`、重复 `-H`、`-b` 内联 Cookie、`-A`、`-e`、`-u user:password`、`-x`、`-m`、`-L`、`-G`、`-I`、`--compressed`、`-d`、`--data-raw`、`--data-binary`、`--data-urlencode`、`--json`、`-F`、`--form-string`；忽略 `-s`、`-S`、`-i`、`-v`。
- 默认遵循 cURL 习惯：`GET`、不跟随重定向、不限超时；有请求体时默认 `POST`；已编码请求体保留为字节不重解析。无请求体的 `HEAD` 导出为 `--head`。
- 混用不同请求体选项族、出现多个 URL 或不支持的选项（包括模型无法表达的 `--insecure`）会直接报错；取值选项无条件消费下一个参数（因此 `-d '-foo=1'` 可正常导入）。
- HTTP 方法限定为 `GET`、`HEAD`、`POST`、`PUT`、`DELETE`、`CONNECT`、`OPTIONS`、`TRACE`、`PATCH`。
- `to_curl()` 默认将 UTF-8 文本请求体放入 `--data-raw`，且**包含认证信息与 Cookie，不做脱敏**，打印到公共日志前请自行处理。

## Response：读取内容、解析与失败表示

### 正常响应与网络失败响应

在 Bricks 里，网络异常（超时、断连、DNS 失败等）不会被下载器直接抛崩溃，而是包装成 **`status_code == -1` 且携带原始 `error` 的 `Response`**；HTTP 4xx/5xx 则作为普通响应保留状态码：

```python
from bricks import Response

# 1. 构造普通响应（常用于单元测试）
resp = Response(
    b'{"code": 0, "data": {"items": [{"id": 1, "name": "Bricks"}]}}',
    status_code=200,
    url="https://example.com/api",
    headers={"Content-Type": "application/json", "Set-Cookie": "sid=xyz; Path=/"},
)
print(resp.ok)          # True（200–399）
print(resp.size())      # 响应体字节数（int），不读 Content-Length
print(resp.text)        # 按编码解码后的文本（首次读取后缓存）
print(resp.json())      # 每次调用重新严格解码并返回可变对象

# 2. 构造网络失败响应
failed = Response(status_code=-1, error=ConnectionError("proxy unavailable"))
print(failed.status_code, failed.reason, type(failed.error))
```

> **重要提醒**：`response.ok` 仅表示 HTTP 状态码在 `200–399`，不代表业务接口成功；`status_code == -1` 也不能保证服务端一定没收到请求（例如发包后读超时），重发非幂等请求前需结合业务判断。

### 便捷解析方法一览

`Response` 内置了一组零样板代码的解析入口（背后复用 `bricks.parsers` 引擎）：

```python
from bricks.parsers import Rows

# JMESPath 查询（基于 response.json()；字段缺失或值为 null 返回 default）
if resp.get("code") == 0:
    items = resp.extract("json", Rows("data.items", {"id": "id", "name": "name"}))

# 单表达式便捷方法与 *_first
links = resp.css("a.item", attribute="href")
title = resp.css_first("h1", output="text", default="无标题")
price = resp.xpath_first("//span[@class='price']/text()", default="0")
total = resp.xpath("count(//li)")
ids = resp.jsonpath("$.data.items[*].id")
token = resp.re_first(r'token="(\w+)"', group=1)
```

使用这些便捷方法时注意：

- `extract(engine, rules)` 的 `engine` 区分大小写，仅支持 `"json"`、`"jsonpath"`、`"css"`、`"xpath"`、`"regex"`（前两者读 `json()`，后三者读 `text`）。需要 XML 格式、显式字节编码或自定义解析器时，直接使用 `bricks.parsers` 对应解析器。
- `*_first` 只取结果列表第一项，列表为空时返回 `default`；`css_first(..., attribute=...)` 若首元素缺少该属性同样返回 `default`（不向后跳，也不泄漏 `MISSING`）。需要全部元素时请用 `css()`，缺失位置为 `MISSING`。
- **性能提示**：`response.json()` 和 `css/xpath/re` **不缓存**解析后的对象或 DOM 树。如果同一份大响应要做十几次查询，建议先存一份 `data = response.json()`，或者用 `doc = parser.prepare(response.text)` 预处理后再复用（见[第六章](06-parsers.md)）。

### Response 的可变性与内存细节

- 允许原地修改 `response.content` 和 `response.encoding`（常用于 Hook 里解密或纠偏编码），修改后 `text` 与 `resolved_encoding` 缓存自动失效，`size()` 立即同步；大响应读取 `.text` 后会同时持有 `bytes` 和 `str` 两份内存。
- 其他字段通过 `response.copy(...)` 创建变体；状态码只允许 `-1` 或 `100–999`（允许部分站点的非标准三位码如 `999`），`status_code=-1` 时必须传 `Exception`，遇到引擎控制异常或取消信号会直接抛出而不包装。`cost` 必须为非负数字（不能为 `None`）。
- 响应头名称按服务端原样保留（只要求是 `str`，不要求严格 HTTP token）；未提供响应 URL 时默认取关联 `Request` 的实际 URL。`copy.copy`、`deepcopy` 与 `pickle` 保持具体子类类型，且关联的 `request` 与 `history` 都会保存独立副本。

## Cookies：读取、筛选与安全边界

省略 `cookies` 参数构造 `Response` 时，会自动结合来源 URL 从 `Set-Cookie` 响应头中解析 `response.cookies`：

```python
resp = Response(
    b"ok",
    url="https://shop.example.com/cart",
    headers=[
        ("Set-Cookie", "sid=abc; Path=/; Secure"),
        ("Set-Cookie", "lang=zh; Path=/"),
    ],
)

print("sid" in resp.cookies)                           # True
print(resp.cookies.get("sid"))                         # "abc"
print(resp.cookies.get_all("sid"))                     # ["abc"]
print(resp.cookies.to_string())                        # 提取全部记录，不筛选有效期
print(resp.cookies.to_string(url="https://shop.example.com/cart"))  # 按域、路径、Secure、有效期筛选
```

### Cookie 处理边界

- **同名歧义保护**：`cookies.get(name)` 在存在多个同名记录（不同 domain/path）时会报错要求指定 `domain`/`path`，可用 `get_all(name, domain=..., path=...)` 获取全部匹配值。
- **删除指令保留在原始头中**：标准库 `CookieJar` 解析时会过滤 `Max-Age=0` 等删除指令，但原始 `Set-Cookie` 仍保留在 `response.headers` 中。如果你自己编写会话更新逻辑，必须用原始 `Set-Cookie` 和来源 URL 更新 `CookieJar`，不要只合并 `response.cookies`。
- **公共后缀安全拦截**：基于内置 `publicsuffixlist`（运行时不联网），`Domain` 为公共后缀（如 `.co.uk`、`github.io`）且不等于来源主机的 Cookie 在接收和发送两个方向均会被拒绝，避免跨站泄漏。
- **顺序与快照**：插入顺序保留，同 `(domain, path, name)` 后者覆盖前者并保持原位；不带来源域的简写字典记录仅用于提取，不会自动匹配任意主机；不模拟浏览器 `SameSite` 上下文。迭代 `for c in cookies:` 返回标准库 `Cookie` 对象副本；`Cookies` 支持按条目与属性做相等比较，且 `repr(cookies)` 仅展示 `<Cookies [name@domain/path, ...]>` 标识而不泄漏敏感值。

## Items：轻量化清洗与去重

`Items` 是字典记录（`dict[str, Any]`）的轻量集合，支持索引、切片、追加，并内置了爬虫最常用的链式清洗操作：

```python
from bricks import Items

items = Items([
    {"title": "Python 指南", "url": "/a", "price": 50, "debug": 1},
    {"title": "重复项", "url": "/a", "price": 50, "debug": 2},
    {"title": "无效项", "url": "", "price": 0, "debug": 3},
    {"title": "Bricks 手册", "url": "/b", "price": 80, "debug": 4},
])

cleaned = (
    items
    .filter(lambda row: bool(row.get("url")))     # 1. 过滤无效记录
    .unique("url")                                # 2. 按 url 去重（保留首次出现）
    .drop("debug")                                # 3. 删除多余字段（或用 .select("title", "url")）
    .rename({"title": "name"})                    # 4. 字段重命名（支持字段互换）
    .map(lambda row: {**row, "price": row["price"] * 100})  # 5. 字段值转换
)

print(cleaned.values("name"))                     # ['Python 指南', 'Bricks 手册']
print(cleaned.to_list())                          # 转成普通 list[dict]
```

### Items 所有权与性能契约（避坑必看）

为了避免大批量抓取时无谓地反复深拷贝，Bricks 对 `Items` 定义了清晰的**单次入口接管**策略：

1. **写入时校验并深复制一次**：构造、`append`、`insert`、`extend`、索引/切片赋值、`update_all` 及 `map` 的返回值都会先整批校验键名是否为 `str`，校验通过后深复制一次并收入容器。
2. **读取路径直接返回活对象**：`items[i]`、迭代、`reversed`、`to_list()`、`values()`，以及传给 `filter` / `map` 回调的 `row`，**都是容器内部的活字典**（外层列表是新建的）。因此在 `filter` / `map` 回调里**不要原地修改 `row`**，应像上面那样返回新字典 `{**row, ...}`。
3. **派生操作的复制粒度**：
   - `filter`、`unique`、切片：返回新 `Items`，与原容器共享记录字典对象。
   - `copy`、`select`、`drop`、`rename`：为每条记录新建一层字典，但嵌套字段值与源共享。需要彻底深拷贝隔离嵌套结构时，使用 `Items(items)` 或 `copy.deepcopy(items)`。
4. **细节说明**：
   - `values(column, default=None)`：字段缺失时填入 `default`，字段存在但值为 `None` 时保留 `None`。
   - `rename(mapping)`：先整体取出再写入，天然支持 `{"a": "b", "b": "a"}` 互换；忽略不存在的源字段，目标名称与保留字段冲突时报错。
   - `unique(*fields)`：按指定字段联合去重（缺字段会报错）；不传字段时比较整条记录。支持嵌套 `dict`/`list`，且标量连同类型比较（`1`、`1.0`、`True` 互不相等），相等的 `set`/`frozenset` 会合并；大集合建议显式传 URL、ID 等可哈希字段。

## 配置模型：CrawlerOptions 与 SpiderSettings

在 Bricks 里，所有扩展配置都使用清晰的**点分命名空间**，分为两类：

- **`crawler.*`（执行配置，`CrawlerOptions`）**：会随任务持久化进队列，可以在 `Spider(options=...)` 设置默认值，也可以在 `context.submit(..., options=...)` 或 `runtime.run(..., options=...)` 按单次任务覆盖。
- **`spider.*`（实例配置，`SpiderSettings`）**：只属于当前爬虫进程实例，在构造 `Spider` 时拆出，**不会写入任务队列、不参与 Work ID 计算、不能通过远程 RPC 或任务 `options` 传入**。

### `CrawlerOptions` 全部字段与默认值

| 属性名 | 配置键 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `session_reuse` | `crawler.session.reuse` | `bool` | `True` | 是否复用 Slot 会话；`False` 时使用节点装配的 `isolated_downloaders` |
| `impersonate` | `crawler.fingerprint.impersonate` | `str \| None` | `None` | 请求级浏览器 TLS 指纹名称，如 `"chrome"` |
| `retry_max` | `crawler.retry.max` | `int \| None` | `None` | 最大重试次数（`None` 时先回退 `form` 段级 `Download.max_retry`，再回退 `5`） |
| `retry_delay` | `crawler.retry.delay` | `float` | `0` | 重试默认等待秒数（非负） |
| `proxy_rotate` | `crawler.proxy.rotate` | `bool` | `True` | 重试时是否丢弃已用于下载的代理并换新代理 |
| `proxy_retry` | `crawler.proxy.retry` | `int` | `5` | 代理错误的独立重试上限（不消耗 `retry.max`，耗尽后再消耗常规预算） |
| `form_stage` | `crawler.form.stage` | `int` | `0` | `form.Spider` 当前执行的步骤段序号（非负整数） |

### `SpiderSettings` 全部字段与默认值

| 属性名 | 配置键 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- | --- |
| `strict` | `spider.run.strict` | `bool` | `False` | `True` 时在队列排空后若有被拒绝任务则抛出 `RejectedTasksError` |
| `init_timeout` | `spider.init.timeout` | `float \| None` | `None` | 单次初始化执行的超时秒数（正数或 `None`） |
| `lease` | `spider.queue.lease` | `float` | `30` | 初始化租约与任务交付租约时长（正秒数） |
| `poll` | `spider.queue.poll` | `float` | `0.05` | 队列领取循环的轮询间隔（正秒数） |
| `session_reuse` | `spider.session.reuse` | `bool` | `True` | 是否由 `air.Spider` 自动为每个并发 Slot 装配按代理隔离的会话 |
| `session_proxies` | `spider.session.proxies` | `int` | `4` | 自动会话模式下，每个 Slot 最多同时保留的代理会话数（正整数，超出按 LRU 淘汰） |
| `response_ok` | `spider.response.ok` | `str \| Mapping[str, str] \| None` | `None` | 可信 Python 成功判断表达式或动作映射 |
| `response_scripts` | `spider.response.scripts` | `Mapping[str, str]` | `{}` | 可信 Python 条件脚本映射（供 `After.conditional_scripts` 使用） |

### 类型安全地构造与校验配置

不想手拼字符串键名时，可以用数据类构造再转成 `options` 字典：

```python
from bricks.models import CrawlerOptions, SpiderSettings

# 生成只包含非默认键的配置字典，可与自定义业务键自由合并
opts = {
    **CrawlerOptions(retry_max=3, impersonate="chrome").to_options(),
    **SpiderSettings(strict=True, session_proxies=8).to_options(),
    "app.source": "homepage",  # 自定义业务键不受影响
}

# 解析与拆分（未知的 crawler.* 或 spider.* 键都会立刻报 ValueError）
settings, task_options = SpiderSettings.split(opts)
crawler = CrawlerOptions.parse(task_options)
```

> **安全边界**：正因为 `spider.response.ok` 与 `spider.response.scripts` 属于实例级配置且被禁止写入任务 `options`，即使有人拥有任务队列写入权或调用了 `Spider.serve()` 的远程接口，也**无法注入或执行任意 Python 代码**。
