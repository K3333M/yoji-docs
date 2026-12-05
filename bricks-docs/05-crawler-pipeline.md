---
description: "前面几章我们既见过了开箱即用的 air.Spider，也认识了底层的 Request、Response、Items 和 DownloadNode。"
---

# 第五章：用 Graph 自由组合完整爬取流水线

前面几章我们既见过了开箱即用的 `air.Spider`，也认识了底层的 `Request`、`Response`、`Items` 和 `DownloadNode`。

你可能好奇：**如果不使用 `air.Spider`，只用 Interlace 的 `Graph` 和 Bricks 的组件，自己拼一条完整的抓取流水线是什么样子？**

这一章通过仓库自带的可运行示例 [examples/crawler_pipeline.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_pipeline.py)，带你完整走一遍：**登录 Cookie 会话复用 -> 列表分页 -> 详情抓取 -> 去重 -> JSONL 落盘**。

## 一键运行体验

无需联网、无需外部服务，直接运行即可启动内置演示站点（[crawler_demo.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_demo.py)）并跑完抓取：

```bash
uv run python -m examples.crawler_pipeline --output products.jsonl
```

执行完成后，控制台会打印 `2 records -> products.jsonl`，并在当前目录生成每行一条 JSON 的结果文件：

```json
{"url": "http://127.0.0.1:xxxxx/product/1", "name": "笔记本", "price": "12.00"}
{"url": "http://127.0.0.1:xxxxx/product/2", "name": "钢笔", "price": "25.50"}
```

这个内置演示站点专门设计了 3 个真实爬虫验证点：
1. 入口列表页会下发 `Set-Cookie`，后续页面会校验该 Cookie（验证会话复用）；
2. 第二页包含重复的商品详情链接和指回第一页的链接（验证去重不会死循环或重复抓取）；
3. 价格保留原始字符串（避免浮点精度丢失）。

## 流水线是如何组装的？

整个示例只用一张非常干净的三节点 `Graph` 完成单页处理，数据通过显式 `Output` 在节点之间流动：

```mermaid
flowchart LR
    Req["Request"] --> D["DownloadNode（注入复用 curl_cffi 会话）"]
    D -->|response: Response| P["Parse 节点（解析链接 + 商品 Items）"]
    P -->|page: Page| W["WriteJsonl 节点（逐条追加写入 JSONL）"]
    W -->|page: Page| Out["返回给调用方调度队列"]
```

核心组装骨架如下（完整代码见 [crawler_pipeline.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_pipeline.py)）：

```python
from collections import deque
from collections.abc import Mapping
from pathlib import Path
from typing import Any

from interlace import Context, Graph, Node, Output, Runtime
from bricks import DownloadNode, Items, Request, Response
from bricks.downloaders.curl_cffi import CurlCffiDownloader


class Parse(Node):
    """把 Response 解析成链接列表与商品 Items。"""

    inputs = {"response": Response}
    outputs = {"page": dict}

    def execute(self, inputs: Mapping[str, Any], context: Context) -> Output:
        response: Response = inputs["response"]
        if not 200 <= response.status_code < 300:
            raise ValueError(f"download failed: {response.status_code}")
        links = response.css("a[rel='item'], a[rel='next']", attribute="href")
        name = response.css_first("meta[name='product:name']", attribute="content")
        price = response.css_first("meta[name='product:price']", attribute="content")
        items = Items([{"url": response.url, "name": name, "price": price}]) if name else Items()
        return Output("page", {"links": links, "items": items})


def run_pipeline(start_url: str) -> list[dict[str, Any]]:
    factory = CurlCffiDownloader(max_redirects=0)
    session = factory.prepare_session()  # 1. 显式创建可复用 Cookie 的会话
    try:
        graph = (
            Graph(entrypoint="download")
            .add(
                download=DownloadNode({"default": session}),
                parse=Parse(),
            )
            .connect("download", "response", "parse", "response")
        )
        results: list[dict[str, Any]] = []
        with Runtime() as runtime:
            runtime.register("page", graph)
            queue, seen = deque([start_url]), {start_url}
            while queue:
                url = queue.popleft()
                page = runtime.run("page", Request(url, allow_redirects=False))[0].value
                results.extend(page["items"])
                for link in page["links"]:
                    if link not in seen:
                        seen.add(link)
                        queue.append(link)
        return results
    finally:
        factory.close_session(session)  # 2. 停完 Runtime 后由调用方配对关闭
```

### 这个组合方式体现了 Bricks 的 3 个设计原则

1. **资源所有权完全透明**：会话（`session`）和输出文件都由外层调用方创建，并在 `Runtime` 退出后由调用方关闭；节点本身无状态、不负责销毁外部注入的资源。
2. **显式数据流**：`DownloadNode` 只产出 `Response`，`Parse` 节点只接收 `Response` 并产出领域对象，各节点天然可单测、可复用。
3. **平滑演进到并发与分布式**：
   - 上例是单链串行抓取（不涉及并发写文件冲突）；
   - 如果需要并发多个执行链，只需像 [crawler_session.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_session.py) 那样给 `SlotPool` 中的每个 `Slot` 装配独立会话，并妥善隔离文件/数据库连接；
   - 如果你需要开箱即用的并发、自动重试、断点续跑、持久化队列、代理轮换和钩子插件，直接使用 **`air.Spider`**（[第八章](08-air-spider.md)）或 **`form.Spider`**（[第十三章](13-form-spider.md)）——它们本质上就是把这套 Graph 组合产品化封装出来的。

## 指向你自己的本地页面

也可以把示例直接指向你本地启动的任意测试站点：

```bash
uv run python -m examples.crawler_pipeline http://127.0.0.1:8000/catalog \
    --output local-products.jsonl \
    --max-pages 100
```

示例内置的 `PageParser` 识别以下 HTML 约定（接入真实网站时替换 `parse_page` 即可）：

```html
<a rel="item" href="/product/1">详情</a>
<a rel="next" href="/catalog?page=2">下一页</a>
<meta name="product:name" content="笔记本">
<meta name="product:price" content="12.00">
```

### 示例边界说明

- 链接相对当前响应 URL 解析，仅跟随与入口同 `scheme` + `netloc` 的同源链接，移除 `#fragment` 后在内存中去重；禁用自动重定向与环境代理。
- 默认最多抓取 `20` 页（列表 + 详情合计），超限报错；输出文件使用独占创建模式（拒绝覆盖已有文件）。
- 任意页面 HTTP 非 2xx、网络失败或字段缺失都会立即报错并保留已写入的部分文件；示例不内置重试、断点恢复或持久化去重（这些能力见第七、八章）。
