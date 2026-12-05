---
description: "bricks.parsers 是一套完全独立的解析工具库——它不依赖 Response、Items 或 Runtime，既可以脱离爬虫单独使用，也可以通过 response.get(...) / response.extract(...) "
---

# 第六章：独立解析与批量规则

`bricks.parsers` 是一套完全独立的解析工具库——**它不依赖 `Response`、`Items` 或 `Runtime`**，既可以脱离爬虫单独使用，也可以通过 `response.get(...)` / `response.extract(...)` 在爬虫里无缝调用。

无论是简单的取个标题、还是从 HTML `<script>` 标签里掏出内嵌 JSON 再把商品颜色 × 尺码展开成扁平 SKU 记录，都可以用声明式规则一气呵成。

先跑一遍自带的完整演示感受效果（源码见 [examples/crawler_parse.py](https://git.kemlab.top/kem/bricks/src/branch/main/examples/crawler_parse.py)）：

```bash
uv run python -m examples.crawler_parse
```

## 工具箱速览：5 种解析器 + 7 个规则积木

### 5 种内置解析器

| 解析器 | 输入类型 | 返回形状 | 常用选项 |
| --- | --- | --- | --- |
| `CssParser` | HTML/XML 文本、字节、lxml 树/元素 | `list` | `output="element" / "text" / "html"`、`attribute`、`namespaces` |
| `XPathParser` | HTML/XML 文本、字节、lxml 树/元素 | 保留原生结果（`list`/`str`/`float`/`bool`） | `namespaces`、`variables` |
| `JmesPathParser` | 已解码的 JSON 值（`dict`/`list` 等） | 保留原生查询结果 | `options`（原生 `jmespath.Options`） |
| `JsonPathParser` | 已解码的 JSON 值 | 始终返回命中值 `list`（严格模式） | 无 |
| `RegexParser` | 已解码文本 `str` | 始终返回匹配 `list` | `flags`、`group`（默认 `0`） |

### 7 个声明式规则积木（用于 `match`）

| 类型 | 归类 | 一句话作用 |
| --- | --- | --- |
| `Rule` | 值规则 | 单个字段的完整管道：条件 → 前处理 → 提取 → 取值模式 → 缺失/默认/必填 → 后转换 |
| `Constant` | 值规则 | 输出固定常量（每次深复制，不互相污染） |
| `Group` | 值规则 | 按顺序尝试多个候选规则，返回**第一个非 `MISSING`** 的值（常用于多字段兜底） |
| `Pipeline` | 值规则 | 把上一步结果传给下一步，适合跨格式连续提取（如 CSS 取 `<script>` → `json.loads` → JMESPath） |
| `Collect` | 值规则 | 在同一源上执行多条规则并收集所有有效结果（`values` 或单层拼接 `concat`） |
| `Rows` | 记录规则 | 选出一个列表，对列表中每一项套用子规则生成多条记录 |
| `Product` | 记录规则 | 在同一源上提取多个分支并做**笛卡尔积**合并（常用于 SKU 规格组合、父子字段继承） |

---

## 场景 1：单表达式快速提取

```python
import json

from bricks.parsers import (
    CssParser,
    JmesPathParser,
    JsonPathParser,
    RegexParser,
    XPathParser,
)

html = '<article><h2>笔记本</h2><a href="/item/1">查看详情</a></article>'

# 1. CSS：多次查询同一页面时，先 prepare 一次避免重复解析 DOM
css = CssParser()
doc = css.prepare(html)
titles = css.extract(doc, "h2", output="text")                     # ['笔记本']
href = css.extract_first(doc, "a", attribute="href", default=None) # '/item/1'

# 2. XPath（可直接复用上面的 doc）
total = XPathParser().extract(doc, "count(//article)")             # 1.0

# 3. 正则（默认 group=0 返回完整匹配；显式传 group 取捕获组）
prices = RegexParser().extract("price=12 price=3", r"price=(\d+)", group=1)  # ['12', '3']

# 4. JSON（先自行 json.loads，解析器绝不把字符串偷偷当作 JSON 文本解码）
data = json.loads('{"products": [{"id": 1}, {"id": 2}]}')
ids_jmes = JmesPathParser().extract(data, "products[*].id")        # [1, 2]
ids_jp = JsonPathParser().extract(data, "$.products[*].id")        # [1, 2]
```

> **新手提醒**：
> - `CssParser` **不支持**非标准的 `::text`、`::attr(href)` 伪语法，请明确写 `output="text"` 或 `attribute="href"`，且文本不会自动去掉首尾空白。
> - `extract_first()` 只接受列表结果，只看第 0 项：空列表或第 0 项是 `MISSING`（例如首个命中元素缺少指定 `attribute`）时返回 `default`（默认 `None`），不会往后跳过。想直接取 XPath 标量（如 `count(...)`）或 JMESPath 对象时请用 `extract()`。
> - `JmesPathParser` 与 `JsonPathParser` 只接收已解码的 JSON 值；字符串始终视为普通字符串值（不会自动 `json.loads`）。

## 场景 2：用 `match` 批量提取结构化记录

`parser.match(source, rules)` 与顶层函数 `match(source, rules, parser=parser)` 等价，始终返回 `list[dict]`：

```python
from bricks.parsers import CssParser, Rows, Rule, XPathParser

html = """
<section>
  <article><h2>笔记本</h2><a href="/1">详情</a></article>
  <article><h2>钢笔</h2><a>无链接</a></article>
</section>
"""

records = CssParser().match(
    html,
    [
        # 第 1 组：混用 XPath 取整页统计（生成 1 条记录）
        {"total": Rule("count(//article)", parser=XPathParser())},
        # 第 2 组：逐个 <article> 提取（拼接在后面）
        Rows(
            "article",
            {
                "title": Rule("h2", mode="first", options={"output": "text"}),
                "url": Rule("a", mode="first", default=None, options={"attribute": "href"}),
            },
        ),
    ],
)
# 结果：
# [
#   {"total": 2.0},
#   {"title": "笔记本", "url": "/1"},
#   {"title": "钢笔", "url": None},
# ]
```

再看 JSON 批量提取中 **JMESPath vs JSONPath** 的写法对比：

```python
from bricks.parsers import JmesPathParser, JsonPathParser, Rows, Rule

data = {"products": [{"id": 1, "name": "A"}, {"id": 2, "name": "B"}]}

# JMESPath：裸字符串即可直接取值
r1 = JmesPathParser().match(data, Rows("products", {"id": "id", "name": "name"}))

# JSONPath：$.products[*] 展开数组成员；字段提取返回列表，需 mode="first" 取标量
r2 = JsonPathParser().match(
    data,
    Rows("$.products[*]", {"id": Rule("$.id", mode="first"), "name": Rule("$.name", mode="first")}),
)
```

> **注意**：在 `Rows` 作用域里，CSS 选择器只匹配当前行元素的**后代**（不会匹配行元素本身；用 `:scope` 可指代行元素自身，如 `:scope > li`）；XPath 中 `.//` 相对当前行查找，而 `//` 仍从整篇文档根开始查找。

## 场景 3：字段清洗、缺失判定与多字段兜底（`Rule` + `Group` + `Constant`）

`Rule` 的执行顺序非常明确，一共 7 步：

```mermaid
flowchart LR
    W["when 条件"] --> B["before 转源"]
    B --> E["extract 提取"]
    E --> M["mode (value/first)"]
    M --> MS["missing 判定"]
    MS --> D["required / default"]
    D --> T["transform 后转换"]
```

遇到“优先取 `display_name`，为空再取 `name`，都没有就填默认值”的场景，用 `Group`：

```python
from bricks.parsers import Constant, Group, JmesPathParser, Rule

data = {"price": " 12.50 ", "name": "中性笔"}

records = JmesPathParser().match(
    data,
    {
        "price": Rule("price", transform=lambda s: float(s.strip())),
        "title": Group(
            (
                Rule("display_name", missing=lambda v: v is None),
                Rule("name", missing=lambda v: v is None),
            ),
            default="未命名",
        ),
        "source": Constant("catalog"),
    },
)
# 结果：[{"price": 12.5, "title": "中性笔", "source": "catalog"}]
```

### `MISSING` vs `None`：一定要分清

- **`MISSING`** 是 Bricks 专用的“缺失哨兵”。字段最终结果为 `MISSING` 时，**该键会从输出字典中省略**。
- **`None`、`0`、`False`、`""`、`[]`** 全都是合法业务值，**不会**被当作缺失，也不会触发 `default` 或 `Group` 回退。
- 因为 JMESPath 语法本身不区分“键不存在”和“显式 `null`”（两者都返回 `None`），所以上例里用 `missing=lambda v: v is None` 显式告诉 `Rule` 把 `None` 当成缺失处理；如果要严格区分键缺失（`[]`）与显式 `null`（`[None]`），可用 `JsonPathParser`。

## 场景 4：跨格式连续提取（`Pipeline`）

很多现代网站把完整数据塞在 HTML 的 `<script type="application/json">` 或 `window.__INITIAL_STATE__` 里。用 `Pipeline` 可以把“CSS 提取文本 → `json.loads` → JMESPath 取字段 → 清洗”串成一条规则：

```python
import json

from bricks.parsers import CssParser, Group, JmesPathParser, Pipeline, Rows, Rule

html = '<script id="state">{"products": [{"id": "A", "name": " 笔记本 "}, {"id": "B", "name": " 钢笔 "}]}</script>'

# 1. 作为单个字段的值规则
first_name = Pipeline((
    Rule("script#state", mode="first", options={"output": "text"}),
    json.loads,
    Rule("products[0].name", parser=JmesPathParser()),
    str.strip,
))
# 给整条链加默认值或必填，直接在外层套一层 Group：
safe_name = Group((first_name,), default="未知")

# 2. 直接作为 Rows.select：先掏出脚本里的列表，再用 JMESPath 逐行展开
select_products = Pipeline((
    Rule("script#state", parser=CssParser(), mode="first", options={"output": "text"}),
    json.loads,
    Rule("products"),
))
records = CssParser().match(
    html,
    Rows(select_products, {"id": "id", "name": Rule("name", transform=str.strip)}, parser=JmesPathParser()),
)
# 结果：[{"id": "A", "name": "笔记本"}, {"id": "B", "name": "钢笔"}]
```

`Pipeline` 关键行为：
- 步骤可以是值规则（`Rule`/`Constant`/`Group`/`Pipeline`/`Collect`）或单参数同步函数（不接受异步函数、裸字符串、`Rows`、`Product`）。
- 任一步返回 `MISSING` 立即短路停止，后续步骤不再执行；`None`、`[]` 等假值会照常传给下一步。
- 某一步 `Rule` 指定了 `parser=...` 只影响它自己，后续未指定 `parser` 的步骤仍沿用当前作用域的默认解析器。

## 场景 5：从页面多处汇总数据（`Collect`）

有时同一类信息散落在页面的不同角落（比如电话号码同时出现在 `<a>` 属性、`<meta>` 标签和内嵌 `<script>` JSON 里）。用 `Collect` 一次全部收齐：

```python
import json

from bricks.parsers import Collect, CssParser, JmesPathParser, Pipeline, Rule, XPathParser

html = """
<main>
  <a data-phone="13800000000">联系</a>
  <meta name="phone" content="010-12345678">
  <script>{"phones": ["400-1234567", "13800000000"]}</script>
</main>
"""

phones = Collect(
    (
        Rule("a", options={"attribute": "data-phone"}),
        Rule('//meta[@name="phone"]/@content', parser=XPathParser()),
        Pipeline((
            Rule("script", mode="first", options={"output": "text"}),
            json.loads,
            Rule("phones", parser=JmesPathParser()),
        )),
    ),
    mode="concat",  # concat 把各成员返回的 list 单层拼接；默认 "values" 保留各自结构
)

records = CssParser().match(html, {"phones": phones})
# 结果：[{"phones": ["13800000000", "010-12345678", "400-1234567", "13800000000"]}]
```

> `Collect` 刻意**不去重、不递归拍平、不删内部 `MISSING`**，只跳过整个成员返回 `MISSING` 的情况；全部缺失或零成员返回 `[]`（属于有效值，不触发外层 `Group` 回退）。需要去重或把空列表转为 `MISSING` 时，在外层 `Pipeline` 加一个普通 Python 函数即可。

## 场景 6：嵌套结构、SKU 笛卡尔积与父子继承（`Rows` + `Product`）

### 6.1 保留嵌套结构

字段位置放普通字典会产出嵌套 `dict`，放 `Rows` / `Product` 会产出嵌套 `list[dict]`：

```python
from bricks.parsers import JmesPathParser, Rows

data = {"orders": [{"id": 1, "lines": [{"sku": "A"}, {"sku": "B"}]}]}
nested = JmesPathParser().match(
    data,
    Rows("orders", {
        "id": "id",
        "summary": {"count": "length(lines)"},
        "lines": Rows("lines", {"sku": "sku"}),
    }),
)
# 结果：[{"id": 1, "summary": {"count": 2}, "lines": [{"sku": "A"}, {"sku": "B"}]}]
```

### 6.2 商品规格笛卡尔积（`Product`）

```python
from bricks.parsers import JmesPathParser, Product, Rows

data = {"colors": ["red", "blue"], "sizes": ["S", "M", "L"]}
skus = JmesPathParser().match(
    data,
    Product((
        Rows("colors", {"color": "@"}),
        Rows("sizes", {"size": "@"}),
    )),
)
# 生成 2 × 3 = 6 条记录：red/S, red/M, red/L, blue/S, blue/M, blue/L（最右分支变化最快）
```

### 6.3 父子扁平展开并继承父字段

把 `Product` 放在 `Rows.fields` 里，父字段和子列表就会在**同一个父对象作用域内**合并，不会跨订单串行：

```python
from bricks.parsers import JmesPathParser, Product, Rows

orders = {
    "orders": [
        {"id": "o1", "lines": [{"sku": "A"}, {"sku": "B"}]},
        {"id": "o2", "lines": []},  # 空子列表
    ]
}

flat = JmesPathParser().match(
    orders,
    Rows(
        "orders",
        Product(
            (
                {"order_id": "id"},
                Rows("lines", {"sku": "sku"}),
            ),
            keep_empty=True,  # 订单没有明细时仍保留 {"order_id": "o2"}，不补 None
        ),
    ),
)
# 结果：[{"order_id": "o1", "sku": "A"}, {"order_id": "o1", "sku": "B"}, {"order_id": "o2"}]
```

## 场景 7：接入自己的解析器（`Parser` 协议）

只要实现 `prepare(source)` 和 `extract(source, expression, **options)` 两个同步方法，无需继承任何基类，就能直接交给 `match`、`Rule`、`Rows`、`Product` 使用（需要 `.match()` 和 `.extract_first()` 便捷方法时可选继承 `BaseParser`）：

```python
from typing import Any
from bricks.parsers import MISSING, Parser, match


class MappingParser:
    """极简自定义字典键解析器。"""

    def prepare(self, source: Any) -> Any:
        return source

    def extract(self, source: Any, expression: str, **options: Any) -> Any:
        if options:
            raise TypeError("unsupported options")
        if not expression.strip():
            raise ValueError("expression must not be empty")
        return source.get(expression, MISSING)


parser: Parser = MappingParser()
assert match({"id": 1}, {"id": "id"}, parser=parser) == [{"id": 1}]
```

---

## 参考手册：配置项与实现边界

### `Rule` 全部参数

| 参数 | 默认值 | 说明 |
| --- | --- | --- |
| `expression` | 必填 | 非空查询表达式 |
| `parser` | `None` | 覆盖本次规则的解析器实例（不接受字符串名）；根作用域内每个覆盖解析器只 `prepare` 一次原始输入；`Rows` 行作用域内对当前行源逐行准备；设置 `before` 或在 `Pipeline` 后续步骤时准备实际收到的源 |
| `mode` | `"value"` | `"value"` 保留原结果；`"first"` 要求列表且空列表转为 `MISSING` |
| `when` | `None` | 同步谓词（接收默认解析器准备后的当前源），返回假时省略该字段，不走 `default`/`required`/`transform` |
| `before` | `None` | 同步转换函数（接收默认解析器准备后的当前源），可用于跨格式转换 |
| `missing` | `None` | 同步谓词，将满足条件的值额外判定为 `MISSING` |
| `default` | `MISSING` | 缺失时深复制该默认值（与 `required=True` 互斥） |
| `required` | `False` | 缺失时抛出 `MissingValueError` |
| `transform` | `None` | 对有效值或默认值执行同步转换，异常原样传播 |
| `options` | `{}` | 传给 `parser.extract` 的选项快照 |

### `Product` 冲突与空分支边界

| 选项 / 情况 | 行为 |
| --- | --- |
| `keep_empty=False`（默认） | 任一分支产出 `[]` 时，整个乘积为 `[]` |
| `keep_empty=True` | 空分支视作 `[{}]` 参与组合，保留其他分支字段，不为缺失列补 `None` |
| `Product(())` | 零分支乘积为 `[{}]`（区别于空序列 `[]`） |
| `on_conflict="raise"`（默认） | 顶层字段名冲突即抛 `ValueError`（即使值相同）；已省略的 `MISSING` 不冲突 |
| `on_conflict="first"` / `"last"` | 分别保留靠前或靠后分支的同名字段（整字段替换，不递归合并嵌套字典） |
| 拷贝与 DOM 节点身份 | 每条合并记录独立深复制 `dict`/`list` 等可变容器；标准容器中的 lxml 元素/树以及自定义 `Parser` 可选声明的 `node_types` 节点**保留原对象身份不克隆子树**（维持 `getparent()` 与绝对 XPath 一致，开销不随组合数增长）；不可深复制的自定义值直接报错 |
| 执行与异常 | 每个分支只执行一次，再用 `itertools.product` 组合；空分支不吞掉其他分支已发生的语法/转换/必填/取消异常；策略不跨嵌套 `Product` 继承 |

### 各内置解析器精确边界

- **HTML / XML（`CssParser` / `XPathParser`）**：
  - 显式传 `format="xml"` 解析 XML，不根据内容猜测；文本输入统一按 UTF-8 解析（带 `<?xml ... encoding=...?>` 的 XHTML 文本可直接使用），构造器 `encoding` 仅作用于 `bytes` 输入；空文档报错。
  - **XML XXE/实体炸弹防护**：XML 模式禁用外部 DTD 加载，并在返回文档或执行查询前**拒绝所有 `DOCTYPE`**（抛 `ValueError`，传入现成元素时也检查其所属文档）；标准实体（如 `&amp;`）与数字字符引用仍正常支持。
  - 文本/字节输入准备为文档树（CSS 可匹配根元素）；传入 lxml 元素为元素作用域（CSS 仅匹配后代，需要文档语义请传 `element.getroottree()`）；元素作用域中含 `:scope` 时整条表达式以该元素为起点。
  - CSS/XPath 编译结果使用**线程局部有界缓存**，每次 `prepare()` 新建 lxml 解析器（避免跨线程锁争用）。
- **JSON（`JmesPathParser` / `JsonPathParser`）**：
  - `JsonPathParser` 使用 `python-jsonpath` 严格模式（编译结果有界缓存且可跨线程重入），根值仅接受 `dict`/`list`/`str`/`int`/`float`/`bool`/`None`，明确拒绝文件对象（含任何带 `read` 属性对象）和 `bytes`（不移动文件游标）。
- **正则（`RegexParser`）**：
  - 仅接受 `str`；默认 `group=0` 返回完整匹配，`group=1` 或组名取单个捕获组，`group=None` 返回命名组字典（未命中可选组为 `None`）；引用不存在的组即使没有匹配也立即报错。
- **同步与不变性**：所有 `Parser` 方法、规则回调与 `Pipeline` 函数都必须是同步函数（返回 `Awaitable` 立即报 `TypeError`）。`Rule` 等规则对象冻结且按对象身份比较与哈希；`match` 返回完整内存列表，无流式截断或磁盘溢写。
