---
title: 笔记语法与样式块完整参考
description: 小有纪笔记（Yoji Notes）支持的全部 Markdown、行内富样式、马赛克隐藏遮挡与 GitBook 样式块——每项均附语法说明、真实渲染效果与标准源码对照。
icon: spark
---

# 笔记语法与样式块完整参考

本页按照 **小有纪笔记（Yoji Notes）** 的标准语法编写，逐一给出每种样式块的 **语法说明 → 真实渲染效果 → 标准源码对照**，你可以直接在当前页面点击、拖拽、切换，检验全部样式在电脑端与手机端的真实阅览效果。

{% hint style="info" %}
**设计原则**：全部扩展样式均兼容 GitBook Markdown 并保证 **字节级无损往返**——在编辑器里所见即所得，在 Git Diff、离线阅读或打印导出中同样结构清晰。
{% endhint %}

---

## 0. 页内自动目录（`{% toc %}`）

- **用途**：根据当前文档的标题自动生成可点击跳转的页内目录（适合长文、规范手册与周月复盘）。
- **属性**：`minLevel`（起始标题级别，默认 `"2"`）、`maxLevel`（截止标题级别，默认 `"3"`）。
- **编辑器快捷入口**：输入 `/目录` 或 `/toc` 插入，可直接在上方切换层级范围。

{% toc minLevel="2" maxLevel="3" %}

<details>
<summary>查看页内目录源码</summary>

```markdown
{% toc minLevel="2" maxLevel="3" %}
```

</details>

---

## 1. 基础 Markdown 排版、对齐表格与脚注

- **用途**：支持 1–6 级标题（自动生成锚点与大纲）、引用块、多级无序/有序列表、可勾选任务清单、左/中/右对齐表格以及文末可跳转脚注[^1]。
- **编辑器快捷入口**：常规 Markdown 输入规则（`# `、`> `、`- `、`1. `、`- [ ] `）自动生效，表格支持可视化增删行列与对齐。

> 好的知识库文档克制而清晰：结构先行，只在样式块能显著降低理解成本时使用。

- 无序列表项一
- 无序列表项二
  - 支持多级嵌套缩进

1. 有序列表第一步
2. 有序列表第二步

- [x] 支持字节级无损往返与 Git 协同
- [x] 支持 `LANGS.md` 多语言镜像文档
- [ ] 在自己的书籍里试试这些样式块

| 特性维度 | 编辑器体验 | 公开站 / 打印 |
| :--- | :---: | ---: |
| 字节级无损往返 | 原样保留 | 零噪点 Diff |
| 深浅色与 8 套主题 | 自动同步 | 自动同步 |
| 无脚本降级阅读 | — | 完整可读 |

[^1]: 脚注会自动归集到页面底部，并提供返回正文锚点的链接。

<details>
<summary>查看基础排版与脚注源码</summary>

```markdown
> 引用块内容

- [x] 已完成任务
- [ ] 待办任务

| 左对齐 | 居中对齐 | 右对齐 |
| :--- | :---: | ---: |
| A | B | C |

正文里引用脚注[^1]。

[^1]: 脚注说明内容。
```

</details>

---

## 2. 行内富样式与行内公式

- **用途**：对段落或表格中的局部文字做强调、色彩区分、按键提示、状态标注、局部防剧透遮挡或行内数学表达。
- **支持语法**：
  - 常规强调：`**粗体**`、`*斜体*`、`<u>下划线</u>`、`~~删除线~~`、`` `行内代码` ``、`[链接](url)`
  - 七色荧光高亮：`<mark>`（默认琥珀黄）及 `<mark data-bg="orange|red|green|blue|purple|gray">`
  - 七色文字：`<span data-color="red|orange|yellow|green|blue|purple|gray">`
  - 键盘按键：`<kbd>⌘</kbd>`
  - 五色状态徽章：`<span data-badge="neutral|info|success|warning|danger">`
  - 行内点击马赛克：`<span data-spoiler>…</span>`（**仅点击揭开，鼠标悬停不会泄露**）
  - 行内 LaTeX 公式：`$...$`（编辑器内实时预览，点击弹出编辑框）
- **编辑器快捷入口**：选中文本后通过悬浮工具条或顶部格式栏一键切换，支持嵌套与一键清除格式。

**真实效果：**

- **基础强调**：**粗体**、*斜体*、<u>下划线</u>、~~删除线~~、`行内代码`、[内部页面链接](notes.md)
- **七色荧光高亮**：
  <mark>琥珀黄（默认）</mark>、
  <mark data-bg="orange">暖橙</mark>、
  <mark data-bg="red">绯红</mark>、
  <mark data-bg="green">青苔绿</mark>、
  <mark data-bg="blue">晴空蓝</mark>、
  <mark data-bg="purple">丁香紫</mark>、
  <mark data-bg="gray">石灰</mark>
- **七色文字**：
  <span data-color="red">绯红</span>、
  <span data-color="orange">暖橙</span>、
  <span data-color="yellow">琥珀黄</span>、
  <span data-color="green">青苔绿</span>、
  <span data-color="blue">晴空蓝</span>、
  <span data-color="purple">丁香紫</span>、
  <span data-color="gray">石灰</span>
- **键盘按键**：按下 <kbd>⌘</kbd> + <kbd>K</kbd> 唤起全文搜索，输入 <kbd>/</kbd> 打开斜杠命令菜单。
- **五色状态徽章**：
  <span data-badge="neutral">默认</span>
  <span data-badge="info">Beta</span>
  <span data-badge="success">已上线</span>
  <span data-badge="warning">实验性</span>
  <span data-badge="danger">已废弃</span>
- **行内点击马赛克**：点击后面灰色马赛克区域 → <span data-spoiler>恭喜你点开了隐藏文字，再次点击可重新遮挡</span>。
- **行内数学公式**：质能方程 $E = mc^2$，二次方程求根公式 $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$。

<details>
<summary>查看行内富样式源码</summary>

```markdown
<u>下划线</u>、<mark>琥珀黄</mark>、<mark data-bg="green">青苔绿</mark>、<span data-color="blue">晴空蓝</span>
按下 <kbd>⌘</kbd> + <kbd>K</kbd>
<span data-badge="neutral">默认</span>
<span data-badge="info">Beta</span>
<span data-badge="success">已上线</span>
<span data-badge="warning">实验性</span>
<span data-badge="danger">已废弃</span>
<span data-spoiler>点击后才显示的隐藏文字</span>
质能方程 $E = mc^2$
```

</details>

---

## 3. 马赛克隐藏遮挡（点击才显示真实内容）

- **用途**：保护隐私截图、个人证件/账单、复习自测答案或防剧透内容。
- **行为规则**：默认重度高斯模糊 + 像素马赛克网格遮罩；**严格点击遮罩后才揭开真实内容**（未揭开前点击图片不会触发灯箱放大），揭开后可随时点击右上角「重新遮挡」恢复打码。
- **编辑器快捷入口**：
  - 整块图文马赛克：输入 `/马赛克`、`/隐藏` 或 `/spoiler`
  - 单张图片马赛克：点击/悬浮图片后，在图片悬浮工具条点「马赛克」图标一键切换

### 3.1 整块图文马赛克（`{% spoiler %}`）

- **属性**：`label`（可选，遮罩按钮上的自定义提示文案，默认「点击查看隐藏内容」）。
- **特点**：内部可自由混合放置段落、图片、列表、公式或代码块。

{% spoiler label="点击揭开隐藏的图文内容" %}
![隐藏示例卡片](../.gitbook/assets/syntax-secret-card.png)

你已经点击揭开了整块马赛克内容：

- 内部支持任意图片、文字、列表与代码块
- 点击右上角「重新遮挡」可随时恢复打码
{% endspoiler %}

### 3.2 单张图片马赛克（`<figure><img data-spoiler="true">`）

- **属性**：在 `<figure>` 内的 `<img>` 上添加 `data-spoiler="true"`；下方 `<figcaption>` 图注默认保持清晰可见，仅对图片本体打码。

<figure><img src="../.gitbook/assets/syntax-private-photo.png" alt="暮色山湖风景（默认马赛克遮挡）" data-spoiler="true"><figcaption>单张图片默认马赛克，点击遮罩后查看清晰原图；再次点击原图可放大灯箱预览</figcaption></figure>

<details>
<summary>查看马赛克隐藏遮挡源码</summary>

```markdown
{% spoiler label="点击揭开隐藏的图文内容" %}
![隐藏示例卡片](../.gitbook/assets/syntax-secret-card.png)

默认打码的说明文字。
{% endspoiler %}

<figure><img src="../.gitbook/assets/syntax-private-photo.png" alt="暮色山湖风景" data-spoiler="true"><figcaption>单张图片默认马赛克</figcaption></figure>
```

</details>

---

## 4. 四色语义提示块与折叠详情

- **提示块（`{% hint %}`）**：
  - **属性**：`style="info"`（默认）/ `"success"` / `"warning"` / `"danger"`，内部可嵌套列表、代码块与链接。
  - **编辑器快捷入口**：输入 `/提示` 或 `/hint`，点击左上角图标可随时切换四种语义颜色。
- **折叠详情（`<details>`）**：
  - **属性**：默认折叠；加上 `open`（`<details open>`）则默认展开。
  - **编辑器快捷入口**：输入 `/折叠` 或 `/details`。

{% hint style="info" %}
**信息（info）**：用于补充背景前提、概念定义或温和提示。
{% endhint %}

{% hint style="success" %}
**成功（success）**：用于标注最佳实践、推荐配置或结果确认。
{% endhint %}

{% hint style="warning" %}
**警告（warning）**：用于提醒常见坑点、兼容性边界或变更影响。
{% endhint %}

{% hint style="danger" %}
**危险（danger）**：用于强调不可逆操作、安全风险或破坏性变更。
{% endhint %}

<details>
<summary>折叠详情块：点击展开查看提示块与折叠块源码</summary>

```markdown
{% hint style="info" %}
提示块内部可嵌套列表、代码块与链接。
{% endhint %}

{% hint style="success" %}成功提示{% endhint %}
{% hint style="warning" %}警告提示{% endhint %}
{% hint style="danger" %}危险提示{% endhint %}

<details>
<summary>折叠标题</summary>

折叠正文内容（空一行后支持完整 Markdown 块）。
</details>
```

</details>

---

## 5. 关键指标卡、卡片网格与多栏布局

### 5.1 关键指标卡 / KPI 看板（`<table data-view="metrics">`）

- **用途**：周月复盘、财务汇总、运动统计、核心业务指标展示。
- **语法约定**：标准 HTML `<table>` 加上 `data-view="metrics"`，按列对应 **指标名 / 核心数值 / 变化趋势**；第 3 列以 `+`/`↑`/`▲` 开头自动标绿，以 `-`/`↓`/`▼` 开头自动标红，其余中性灰。
- **编辑器快捷入口**：输入 `/指标` 或 `/metrics`，支持直接填格并与卡片网格一键互转。

<table data-view="metrics"><thead><tr><th>指标</th><th>数值</th><th>变化</th></tr></thead><tbody><tr><td>本月支出</td><td>¥4,280</td><td>↓ 12%</td></tr><tr><td>运动打卡</td><td>18 天</td><td>+20%</td></tr><tr><td>体重变化</td><td>64.2 kg</td><td>-0.8 kg</td></tr><tr><td>知识沉淀</td><td>12 篇</td><td>↑ 4 篇</td></tr></tbody></table>

### 5.2 卡片网格（`<table data-view="cards">`）

- **用途**：功能特性总览、工具导航、对比清单；每行渲染为一张自适应网格卡片，第 1 列自动作为卡片标题。
- **编辑器快捷入口**：输入 `/卡片` 或 `/cards`。

<table data-view="cards"><thead><tr><th>标题</th><th>说明</th></tr></thead><tbody><tr><td>Git 原生存储</td><td>所有书本均以纯 Markdown 保存在你自己的仓库，零锁定。</td></tr><tr><td>多语言文档站</td><td>基于 LANGS.md 维护多语言镜像页面，自动生成语言切换器。</td></tr><tr><td>统一 MCP + Skill</td><td>一个端点接入主流 AI 客户端，按方法论协同写作与复盘。</td></tr></tbody></table>

### 5.3 多栏布局（`{% columns %}`）

- **用途**：并排对比方案优劣、放置简短图文或参数对照。
- **特点**：由外层 `{% columns %}` 和 2–4 个内层 `{% column %}` 组成；手机端自动按 `minmax(148px, 1fr)` 实现双栏并排卡片展示（极窄屏自动换行），桌面端宽屏自适应多列。
- **编辑器快捷入口**：输入 `/多栏` 或 `/columns`，可随时增减列数。

{% columns %}
{% column %}
**左侧 · 适用场景**

- 并排对比方案优劣
- 展示简短图文或参数对照
{% endcolumn %}
{% column %}
**右侧 · 排版建议**

- 支持 2–4 列，手机端也能双栏并排
- 长段内容更适合改用标签页或表格
{% endcolumn %}
{% endcolumns %}

<details>
<summary>查看指标卡、卡片网格与多栏布局源码</summary>

```markdown
<table data-view="metrics">
  <thead><tr><th>指标</th><th>数值</th><th>变化</th></tr></thead>
  <tbody>
    <tr><td>本月支出</td><td>¥4,280</td><td>↓ 12%</td></tr>
    <tr><td>运动打卡</td><td>18 天</td><td>+20%</td></tr>
  </tbody>
</table>

<table data-view="cards">
  <thead><tr><th>标题</th><th>说明</th></tr></thead>
  <tbody>
    <tr><td>Git 原生存储</td><td>纯 Markdown 保存，零锁定。</td></tr>
    <tr><td>多语言文档站</td><td>基于 LANGS.md 自动切换语言。</td></tr>
  </tbody>
</table>

{% columns %}
{% column %}
**左栏标题**

左栏正文内容。
{% endcolumn %}
{% column %}
**右栏标题**

右栏正文内容。
{% endcolumn %}
{% endcolumns %}
```

</details>

---

## 6. 联动标签页（`{% tabs sync="..." %}`）

- **用途**：展示多平台命令、多语言代码片段或多方案切换。
- **属性**：
  - 外层 `{% tabs %}`：可选 `sync="组名"`，同组标签页会自动跨块联动并在本地记住读者偏好。
  - 内层 `{% tab title="标签名" %}`：设置每个页签标题，内部支持任意 Markdown 块。
- **无脚本 / 打印降级**：所有页签自动依次展开并显示各自标题，不丢失任何内容。
- **编辑器快捷入口**：输入 `/标签页` 或 `/tabs`。

试试切换下面第一组的包管理器，第二组会自动同步切换：

{% tabs sync="pkg" %}
{% tab title="pnpm" %}
```bash
pnpm install
```
{% endtab %}
{% tab title="npm" %}
```bash
npm install
```
{% endtab %}
{% tab title="yarn" %}
```bash
yarn install
```
{% endtab %}
{% endtabs %}

{% tabs sync="pkg" %}
{% tab title="pnpm" %}
```bash
pnpm dev:h5
```
{% endtab %}
{% tab title="npm" %}
```bash
npm run dev:h5
```
{% endtab %}
{% tab title="yarn" %}
```bash
yarn dev:h5
```
{% endtab %}
{% endtabs %}

<details>
<summary>查看联动标签页源码</summary>

~~~~markdown
{% tabs sync="pkg" %}
{% tab title="pnpm" %}
```bash
pnpm install
```
{% endtab %}
{% tab title="npm" %}
```bash
npm install
```
{% endtab %}
{% endtabs %}
~~~~

</details>

---

## 7. 分步教程与富文本时间轴

### 7.1 分步教程（`{% stepper %}`）

- **用途**：按先后顺序呈现操作步骤、安装引导或工作流程，左侧自动生成带连接线的圆形序号。
- **编辑器快捷入口**：输入 `/步骤` 或 `/stepper`。

{% stepper %}
{% step %}
### 接入仓库或云工作区
一键授权 GitHub / GitLab / Gitea / Gitee，或直接使用云端空间。
{% endstep %}
{% step %}
### 斜杠菜单高效写作
输入 `/` 检索并插入任意样式块，改动先存云端草稿。
{% endstep %}
{% step %}
### 提交并发布分享站
审阅 Diff 后原子提交，按需发布公开或加密文档站。
{% endstep %}
{% endstepper %}

### 7.2 富文本时间轴 / 更新日志（`{% updates %}`）

- **用途**：版本更新日志（Changelog）、项目里程碑、学习进度或阶段复盘。
- **属性**：内层每个 `{% update date="..." %}` 通过 `date` 指定日期、版本号或阶段名；右侧支持任意 Markdown 富文本块；手机端自动转为紧凑竖排时间线。
- **编辑器快捷入口**：输入 `/时间轴`、`/更新日志` 或 `/updates`。

{% updates %}
{% update date="2026-12-03" %}
**样式块全面增强**

- 新增 `{% updates %}` 时间轴、`{% toc %}` 页内目录、`{% gallery %}` 画廊、`{% compare %}` 前后对比滑块
- 新增 `<table data-view="metrics">` 指标卡与 `{% spoiler %}` 图文马赛克遮挡
{% endupdate %}

{% update date="2026-11-28" %}
**多语言与编辑器升级**

- 支持 `LANGS.md` 双模式多语言与页面级一键译文
- 支持多栏布局、卡片网格、多色高亮与字体颜色
{% endupdate %}
{% endupdates %}

<details>
<summary>查看分步教程与时间轴源码</summary>

```markdown
{% stepper %}
{% step %}
### 第一步标题
步骤说明文字。
{% endstep %}
{% step %}
### 第二步标题
步骤说明文字。
{% endstep %}
{% endstepper %}

{% updates %}
{% update date="2026-12-03" %}
**里程碑标题**

- 变更要点一
- 变更要点二
{% endupdate %}
{% endupdates %}
```

</details>

---

## 8. 代码块、文件名与行高亮

- **两种写法**：
  1. **普通围栏代码块**：信息串直接支持语言、可选 `title="文件名"` 以及 `{2,4-5}` 行高亮（支持单行与区间，逗号分隔）。
  2. **带标题包装（`{% code %}`）**：支持 `title`、`lineNumbers="true"`（显示行号）、`overflow="wrap"`（自动换行）与 `highlight="2,5-6"`。
- **分享页交互**：自动附带顶部工具栏，支持行号切换、自动换行、长代码展开/收起、一键复制与整块折叠。

普通围栏（带文件名 + 第 2、4–5 行高亮）：

```ts title="greet.ts" {2,4-5}
export function greet(name: string): string {
  const clean = name.trim() || 'Yoji'
  const hour = new Date().getHours()
  const prefix = hour < 12 ? '早安' : '你好'
  return `${prefix}，${clean}！`
}
```

带标题包装的代码块（行号 + 换行 + 第 2、5–6 行高亮）：

{% code title="config.yaml" lineNumbers="true" overflow="wrap" highlight="2,5-6" %}
```yaml
server:
  port: 8080
  public_url: https://notes.example.com
notes:
  roundtrip: byte-exact
  prose_version: 4
```
{% endcode %}

<details>
<summary>查看代码块与行高亮源码</summary>

~~~~markdown
```ts title="greet.ts" {2,4-5}
export function greet(name: string): string {
  const clean = name.trim() || 'Yoji'
  const hour = new Date().getHours()
  const prefix = hour < 12 ? '早安' : '你好'
  return `${prefix}，${clean}！`
}
```

{% code title="config.yaml" lineNumbers="true" overflow="wrap" highlight="2,5-6" %}
```yaml
server:
  port: 8080
  public_url: https://notes.example.com
notes:
  roundtrip: byte-exact
  prose_version: 4
```
{% endcode %}
~~~~

</details>

---

## 9. 图片排版、多图画廊、前后对比与富媒体

### 9.1 带宽度与对齐的图片（`<figure>`）

- **属性**：`width="75%"`（或像素值）、`data-align="left|center|right"`、可选 `data-spoiler="true"` 与 `<figcaption>` 图注；分享页点击图片默认支持高清灯箱放大。

<figure><img src="../.gitbook/assets/syntax-compare-after.png" alt="小有纪排版效果示意" width="75%" data-align="center"><figcaption>支持拖拽缩放宽度、左/中/右对齐、图注与一键打码</figcaption></figure>

### 9.2 多图画廊（`{% gallery %}`）

- **属性**：`columns="2"` / `"3"`（默认）/ `"4"`，自动等高网格裁剪，手机端自动保持 2 列紧凑网格；点击任意图片可灯箱放大。
- **编辑器快捷入口**：输入 `/画廊` 或 `/gallery`，支持批量上传多图与实时切列数。

{% gallery columns="3" %}
<figure><img src="../.gitbook/assets/syntax-gallery-1.png" alt="青苔暖纸"><figcaption>青苔暖纸</figcaption></figure>

<figure><img src="../.gitbook/assets/syntax-gallery-2.png" alt="落日暖橙"><figcaption>落日暖橙</figcaption></figure>

<figure><img src="../.gitbook/assets/syntax-gallery-3.png" alt="晴空蔚蓝"><figcaption>晴空蔚蓝</figcaption></figure>
{% endgallery %}

### 9.3 图片前后对比滑块（`{% compare %}`）

- **属性**：`before`、`after`（前后两张图路径），可选 `beforeLabel`、`afterLabel`（角标文案）。
- **交互**：桌面端鼠标拖动、手机端手指左右滑动均可实时对比；无脚本或打印自动降级为左右并排双图。
- **编辑器快捷入口**：输入 `/对比` 或 `/compare`。

{% compare before="../.gitbook/assets/syntax-compare-before.png" after="../.gitbook/assets/syntax-compare-after.png" beforeLabel="纯文本排版" afterLabel="富样式块排版" %}

### 9.4 富信息书签与视频嵌入（`{% embed %}`）

- **属性**：`url`（必填），可选 `title` 与 `description`。
- **智能识别**：YouTube / B站（Bilibili）/ Vimeo 链接自动渲染 16:9 嵌入式播放器；普通网页带上标题与简介则渲染为精致书签卡片。
- **编辑器快捷入口**：输入 `/嵌入` 或 `/embed`。

{% embed url="https://github.com/K3333M/yoji-docs" title="yoji-docs · 小有纪官方文档仓库" description="你正在阅读的公开文档站源码仓库，基于标准 GitBook Markdown 与 LANGS.md 维护。" %}

### 9.5 本地音视频就地播放与附件（`{% file %}`）

- **属性**：`src`（仓库内资源路径），标签内部文字作为附件说明。
- **智能识别**：`.mp3` / `.m4a` / `.wav` / `.ogg` / `.flac` 自动前置原生 `<audio controls>` 播放器；`.mp4` / `.webm` / `.mov` 自动前置 `<video controls playsinline>` 播放器；其余扩展名展示为下载卡片。
- **编辑器快捷入口**：输入 `/附件`、`/文件` 或 `/file`。

{% file src="../.gitbook/assets/syntax-demo-chime.wav" %}
示例提示音（点击上方播放器可直接试听）
{% endfile %}

### 9.6 页面引用卡片与按钮

- **页面引用（`{% content-ref url="..." %}`）**：用于强调站内关联页面跳转，自动带文档图标卡片样式。
- **行动按钮（`<a class="button primary|secondary">`）**：支持主按钮（`primary`）与次按钮（`secondary`）。

{% content-ref url="notes.md" %}
[返回：Git 知识库与多语言文档站](notes.md)
{% endcontent-ref %}

<a href="../quickstart.md" class="button primary">三分钟快速上手</a>

<a href="../guides/ai-mcp.md" class="button secondary">接入 AI 助手与 MCP</a>

<details>
<summary>查看图片、画廊、对比滑块、嵌入、附件与按钮源码</summary>

```markdown
<figure><img src="../.gitbook/assets/syntax-compare-after.png" alt="说明" width="75%" data-align="center"><figcaption>图注文字</figcaption></figure>

{% gallery columns="3" %}
<figure><img src="../.gitbook/assets/syntax-gallery-1.png" alt="图1"><figcaption>图1</figcaption></figure>
<figure><img src="../.gitbook/assets/syntax-gallery-2.png" alt="图2"><figcaption>图2</figcaption></figure>
<figure><img src="../.gitbook/assets/syntax-gallery-3.png" alt="图3"><figcaption>图3</figcaption></figure>
{% endgallery %}

{% compare before="../.gitbook/assets/syntax-compare-before.png" after="../.gitbook/assets/syntax-compare-after.png" beforeLabel="之前" afterLabel="之后" %}

{% embed url="https://github.com/K3333M/yoji-docs" title="标题" description="简介说明" %}

{% file src="../.gitbook/assets/syntax-demo-chime.wav" %}
音频说明文字
{% endfile %}

{% content-ref url="notes.md" %}
[关联页面标题](notes.md)
{% endcontent-ref %}

<a href="../quickstart.md" class="button primary">主按钮</a>
<a href="../guides/ai-mcp.md" class="button secondary">次按钮</a>
```

</details>

---

## 10. 块级数学公式与 Mermaid 图表

- **块级公式（`$$...$$`）**：基于 KaTeX 按需渲染，编辑器内支持实时预览与源码编辑；输入 `/公式` 或 `/math` 插入。
- **Mermaid 图表（```` ```mermaid ````）**：支持流程图、时序图、状态图、甘特图、类图、ER 图、思维导图、时间线、柱/折线图（`xychart-beta`）、四象限（`quadrantChart`）等 10 种内置快捷模板，深浅色主题自动重绘；输入 `/图表` 或 `/mermaid` 插入。

$$
\int_{-\infty}^{+\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$

{% tabs %}
{% tab title="流程图" %}
```mermaid
flowchart LR
  A[编写 Markdown] --> B{预览与校验}
  B -->|满意| C[提交到 Git]
  C --> D[公开站实时刷新]
```
{% endtab %}
{% tab title="时间线" %}
```mermaid
timeline
  title 文档站演进路线
  2026 Q1 : 无损编辑器与 Git 同步
  2026 Q2 : LANGS.md 多语言与统一 MCP
  2026 Q3 : 指标卡、画廊、对比滑块与马赛克块
```
{% endtab %}
{% tab title="柱状 / 折线图" %}
```mermaid
xychart-beta
  title "月度输出篇数"
  x-axis ["7月", "8月", "9月", "10月", "11月", "12月"]
  y-axis "篇数" 0 --> 20
  bar [6, 9, 11, 13, 15, 18]
  line [6, 9, 11, 13, 15, 18]
```
{% endtab %}
{% tab title="四象限" %}
```mermaid
quadrantChart
  title 任务优先级矩阵
  x-axis 低投入 --> 高投入
  y-axis 低价值 --> 高价值
  核心架构: [0.75, 0.85]
  速赢优化: [0.25, 0.82]
  日常琐事: [0.30, 0.25]
```
{% endtab %}
{% endtabs %}

<details>
<summary>查看数学公式与 Mermaid 源码</summary>

~~~~markdown
$$
\int_{-\infty}^{+\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$

```mermaid
flowchart LR
  A[编写 Markdown] --> B[提交到 Git]
```
~~~~

</details>

---

## 11. 交互式数据图表（ECharts）

- **用途**：周月复盘趋势、财务收支对比、消费占比、多维能力自评与打卡热力图。采用与 KaTeX / Mermaid 相同的**按需加载**机制，只在包含图表的页面加载 ECharts，自动跟随深浅色与 8 套主题调色板重绘。
- **交互能力**：鼠标悬浮 / 手机点按查看精确数值 Tooltip、点击图例开关数据系列、窗口缩放自适应、隐藏标签页内懒渲染。
- **两种写法**：
  1. **声明式代码块 ```` ```chart ````**：用简洁 YAML 描述 `type`（`line` / `area` / `bar` / `pie` / `donut` / `radar` / `scatter` / `heatmap`）、`title`、`unit`、`stack`、`x` 与 `series` / `data`。编辑器输入 `/交互图表` 或 `/chart` 插入，内置 6 套一键模板。
  2. **表格直出图表 `<table data-view="chart" data-type="bar|line|area|donut|radar">`**: 复用标准数据表，顶部自带「图表 / 数据视图」标签切换，无脚本或打印自动降级为完整表格。

### 11.1 全部 6 类交互式图表（点击标签切换体验）

{% tabs %}
{% tab title="折线 / 面积" %}
```chart
type: area
title: 近 6 个月支出与储蓄趋势
unit: 元
x: [7月, 8月, 9月, 10月, 11月, 12月]
series:
  - name: 支出
    data: [4800, 4520, 4690, 4310, 4450, 4280]
  - name: 储蓄
    data: [3200, 3480, 3310, 3690, 3550, 3720]
```
{% endtab %}
{% tab title="柱状对比" %}
```chart
type: bar
title: 分类支出月度对比
unit: 元
x: [餐饮, 交通, 居家, 学习, 娱乐]
series:
  - name: 上月
    data: [1580, 420, 1200, 680, 560]
  - name: 本月
    data: [1420, 380, 1180, 790, 510]
```
{% endtab %}
{% tab title="环形占比" %}
```chart
type: donut
title: 本月时间分配
unit: 小时
data:
  - { name: 深度工作, value: 92 }
  - { name: 学习阅读, value: 34 }
  - { name: 运动健康, value: 22 }
  - { name: 休闲陪伴, value: 48 }
```
{% endtab %}
{% tab title="多维雷达" %}
```chart
type: radar
title: 月度复盘五维自评
indicators:
  - { name: 健康, max: 10 }
  - { name: 财务, max: 10 }
  - { name: 学习, max: 10 }
  - { name: 产出, max: 10 }
  - { name: 状态, max: 10 }
series:
  - name: 上月
    data: [7.0, 7.5, 6.5, 8.0, 7.2]
  - name: 本月
    data: [8.6, 8.2, 8.8, 9.0, 8.5]
```
{% endtab %}
{% tab title="打卡热力图" %}
```chart
type: heatmap
title: 第四季度运动与写作打卡热力图
unit: 次
range: ["2026-10-01", "2026-12-31"]
data:
  - ["2026-10-02", 2]
  - ["2026-10-05", 4]
  - ["2026-10-09", 3]
  - ["2026-10-12", 5]
  - ["2026-10-16", 3]
  - ["2026-10-20", 4]
  - ["2026-10-24", 2]
  - ["2026-10-29", 5]
  - ["2026-11-02", 4]
  - ["2026-11-06", 3]
  - ["2026-11-11", 5]
  - ["2026-11-15", 4]
  - ["2026-11-19", 3]
  - ["2026-11-24", 5]
  - ["2026-11-28", 4]
  - ["2026-12-01", 5]
  - ["2026-12-03", 4]
```
{% endtab %}
{% tab title="散点分布" %}
```chart
type: scatter
title: 投入时长与产出质量分布
xName: 投入(h)
yName: 产出分
series:
  - name: 技术专题
    data: [[2, 72, 12], [4.5, 86, 22], [6, 92, 30], [7.5, 95, 34]]
  - name: 复盘笔记
    data: [[1.5, 78, 14], [3, 84, 18], [5, 89, 24]]
```
{% endtab %}
{% endtabs %}

### 11.2 表格直出交互图表（`<table data-view="chart">`）

通过顶部「图表 / 数据视图」标签可随时切回原始表格核对明细；编辑器里可在 **卡片 / 指标 / 图表** 三种视图间一键互转：

<table data-view="chart" data-type="bar" data-title="周运动时长与目标对比" data-unit="分钟"><thead><tr><th>星期</th><th>目标</th><th>实际</th></tr></thead><tbody><tr><td>周一</td><td>45</td><td>50</td></tr><tr><td>周二</td><td>30</td><td>35</td></tr><tr><td>周三</td><td>45</td><td>40</td></tr><tr><td>周四</td><td>30</td><td>45</td></tr><tr><td>周五</td><td>45</td><td>60</td></tr><tr><td>周末</td><td>60</td><td>75</td></tr></tbody></table>

<details>
<summary>查看交互式图表源码</summary>

~~~~markdown
```chart
type: area
title: 近 6 个月支出与储蓄趋势
unit: 元
x: [7月, 8月, 9月, 10月, 11月, 12月]
series:
  - name: 支出
    data: [4800, 4520, 4690, 4310, 4450, 4280]
  - name: 储蓄
    data: [3200, 3480, 3310, 3690, 3550, 3720]
```

<table data-view="chart" data-type="bar" data-title="周运动时长对比" data-unit="分钟">
  <thead><tr><th>星期</th><th>目标</th><th>实际</th></tr></thead>
  <tbody>
    <tr><td>周一</td><td>45</td><td>50</td></tr>
    <tr><td>周二</td><td>30</td><td>35</td></tr>
  </tbody>
</table>
~~~~

</details>

---

## 附录：全部样式块语法速查表

| 样式能力 | 标准语法 | 核心属性 / 备注 |
| :--- | :--- | :--- |
| 页内自动目录 | `{% toc %}` | `minLevel="2"` `maxLevel="3"` |
| 自动项目/章节总览卡片 | `{% subpages %}` | `mode="auto\|groups\|children\|group"` `view="cards\|list"` `columns="2\|3"` |
| 行内高亮 / 改色 | `<mark data-bg="...">` / `<span data-color="...">` | 支持 7 色语义色板 |
| 按键 / 徽章 | `<kbd>…</kbd>` / `<span data-badge="...">` | 徽章 5 色：`neutral/info/success/warning/danger` |
| 行内马赛克 | `<span data-spoiler>…</span>` | 严格点击显示，悬停不泄露 |
| 整块图文马赛克 | `{% spoiler label="..." %}…{% endspoiler %}` | 可混排图文/代码，支持重新遮挡 |
| 单张图片马赛克 | `<figure><img src="..." data-spoiler="true">` | 仅对图片打码，保留清晰图注 |
| 四色提示块 | `{% hint style="info" %}…{% endhint %}` | `info/success/warning/danger` |
| 折叠详情 | `<details><summary>…</summary>…</details>` | 加 `open` 默认展开 |
| 关键指标卡 | `<table data-view="metrics">…</table>` | 第 3 列 `+`/`↑` 标绿、`-`/`↓` 标红 |
| 卡片网格 | `<table data-view="cards">…</table>` | 第 1 列作为卡片标题 |
| 多栏布局 | `{% columns %}{% column %}…{% endcolumn %}{% endcolumns %}` | 支持 2–4 列，手机端支持双栏并排 |
| 联动标签页 | `{% tabs sync="group" %}{% tab title="..." %}…{% endtab %}{% endtabs %}` | 同 `sync` 组跨块同步并记忆选择 |
| 分步教程 | `{% stepper %}{% step %}…{% endstep %}{% endstepper %}` | 自动编号与步骤连接线 |
| 富文本时间轴 | `{% updates %}{% update date="..." %}…{% endupdate %}{% endupdates %}` | 左栏日期/版本，右栏任意富文本 |
| 代码块与行高亮 | ```` ```lang {2,4-5} ```` 或 `{% code highlight="2,5-6" %}` | 支持 `title` / `lineNumbers` / `overflow="wrap"` |
| 多图画廊 | `{% gallery columns="3" %}…{% endgallery %}` | 支持 2 / 3 / 4 列，点击灯箱放大 |
| 前后对比滑块 | `{% compare before="..." after="..." %}` | 支持 `beforeLabel` / `afterLabel`、触屏滑动 |
| 书签 / 视频嵌入 | `{% embed url="..." title="..." description="..." %}` | 自动识别 B站 / YouTube / Vimeo |
| 音视频与附件 | `{% file src="..." %}说明{% endfile %}` | 音视频就地播放，其余附件下载卡 |
| 页面引用与按钮 | `{% content-ref %}` / `<a class="button primary">` | 支持 `primary` / `secondary` |
| 数学公式与图表 | `$...$` / `$$...$$` / ```` ```mermaid ```` | KaTeX 实时公式 + 10 种 Mermaid 模板 |
| 交互式数据图表 | ```` ```chart ```` / `<table data-view="chart">` | ECharts 6 类图表（折线/柱状/环形/雷达/热力图/散点），支持 Tooltip 与数据表切换 |
