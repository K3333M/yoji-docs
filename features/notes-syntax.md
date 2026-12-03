---
title: 笔记语法与样式块演示
description: 小有纪笔记支持的全部 Markdown、行内富样式、马赛克隐藏遮挡与 GitBook 样式块实时交互演示。
icon: spark
---

# 笔记语法与样式块演示

本页实时演示 **小有纪笔记（Yoji Notes）** 编辑器与公开文档站共同支持的全部排版语法与富内容样式块。你可以直接在本页点击**联动标签页**、拖动**图片对比滑块**、点击**马赛克遮罩**、试听**内嵌音频**，感受所有组件的真实交互效果。

{% hint style="info" %}
所有扩展样式均遵循 **GitBook Markdown 兼容** 与 **字节级无损往返** 原则——在任意 Markdown 工具、Git Diff 或打印导出中依然干净可读。
{% endhint %}

{% toc minLevel="2" maxLevel="3" %}

---

## 1. 基础排版、表格与脚注

支持 1–6 级标题（自动生成右侧大纲与锚点）、引用块、多级列表、可勾选任务清单、多列对齐表格与文末脚注[^1]：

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

[^1]: 脚注会在页面底部自动生成可往返跳转的注释区。

---

## 2. 行内富样式与行内公式

在编辑器中选中文本后，可通过悬浮工具条或顶部格式栏快速应用（支持任意嵌套与一键清除格式）：

- **基础强调**：**粗体**、*斜体*、<u>下划线</u>、~~删除线~~、`行内代码`、[内部或外部链接](notes.md)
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
- **键盘按键**：按下 <kbd>⌘</kbd> + <kbd>K</kbd> 唤起检索，输入 <kbd>/</kbd> 打开斜杠命令菜单。
- **五色状态徽章**：
  <span data-badge="neutral">默认</span>
  <span data-badge="info">Beta</span>
  <span data-badge="success">已上线</span>
  <span data-badge="warning">实验性</span>
  <span data-badge="danger">已废弃</span>
- **行内点击马赛克**：试试点击后面的马赛克 → <span data-spoiler>恭喜你揭开了隐藏文字（鼠标悬停不会偷跑显示）</span>。
- **行内公式**：质能方程 $E = mc^2$，求根公式 $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$（在编辑器里输入 `$...$` 自动渲染，点击可改）。

<details>
<summary>查看行内富样式源码</summary>

```markdown
<u>下划线</u>、<mark data-bg="green">绿高亮</mark>、<span data-color="blue">蓝字</span>
<kbd>⌘</kbd> + <kbd>K</kbd>
<span data-badge="success">已上线</span>
<span data-spoiler>点击才显示的隐藏文字</span>
行内公式 $E = mc^2$
```

</details>

---

## 3. 马赛克隐藏遮挡（点击才显示真实内容）

适合保护隐私截图、敏感信息、复习自测答案或防剧透内容。支持**整块图文马赛克**、**单张图片马赛克**与**行内文字马赛克**三种方式，默认重度模糊并叠加像素马赛克网格，**只有点击后才显示真实内容**，并可随时点右上角「重新遮挡」。

### 整块图文马赛克（`{% spoiler %}`）

内部可混合放置图片、段落、列表或代码块（未揭开前点击图片不会触发灯箱放大）：

{% spoiler label="点击揭开隐藏的图文内容" %}
![隐藏示例卡片](../.gitbook/assets/syntax-secret-card.png)

你已经点击揭开了整块马赛克内容：

- 内部支持任意图片、文字、列表与代码块
- 点击右上角「重新遮挡」可随时恢复打码
{% endspoiler %}

### 单张图片马赛克（`<figure><img data-spoiler="true">`）

编辑器中悬浮任意单张图片，点击悬浮工具条的马赛克图标即可一键开启：

<figure><img src="../.gitbook/assets/syntax-private-photo.png" alt="暮色山湖风景示意图（默认马赛克遮挡）" data-spoiler="true"><figcaption>单张图片默认马赛克，点击遮罩后查看清晰原图</figcaption></figure>

<details>
<summary>查看马赛克隐藏块源码</summary>

```markdown
{% spoiler label="点击揭开隐藏的图文内容" %}
![隐藏示例卡片](../.gitbook/assets/syntax-secret-card.png)

默认打码的说明文字。
{% endspoiler %}

<figure><img src="../.gitbook/assets/syntax-private-photo.png" alt="暮色山湖风景" data-spoiler="true"><figcaption>单张图片打码</figcaption></figure>
```

</details>

---

## 4. 四色语义提示块与折叠详情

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
<summary>折叠详情块：点开查看提示块与折叠块源码</summary>

```markdown
{% hint style="warning" %}
提示块内部可嵌套列表、代码块与链接。
{% endhint %}

<details>
<summary>折叠标题</summary>
折叠正文内容。
</details>
```

</details>

---

## 5. 关键指标卡、卡片网格与多栏布局

### 关键指标卡 / KPI 看板（`<table data-view="metrics">`）

专为周月复盘、财务汇总、运动统计与项目报告设计；第 3 列以 `+`/`↑`/`▲` 开头自动标绿，以 `-`/`↓`/`▼` 开头自动标红，编辑器内可与卡片网格一键切换：

<table data-view="metrics"><thead><tr><th>指标</th><th>数值</th><th>变化</th></tr></thead><tbody><tr><td>本月支出</td><td>¥4,280</td><td>↓ 12%</td></tr><tr><td>运动打卡</td><td>18 天</td><td>+20%</td></tr><tr><td>体重变化</td><td>64.2 kg</td><td>-0.8 kg</td></tr><tr><td>知识沉淀</td><td>12 篇</td><td>↑ 4 篇</td></tr></tbody></table>

### 卡片网格（`<table data-view="cards">`）

<table data-view="cards"><thead><tr><th>标题</th><th>说明</th></tr></thead><tbody><tr><td>Git 原生存储</td><td>所有书本均以纯 Markdown 保存在你自己的仓库，零锁定。</td></tr><tr><td>多语言文档站</td><td>基于 LANGS.md 维护多语言镜像页面，自动生成语言切换器。</td></tr><tr><td>统一 MCP + Skill</td><td>一个端点接入主流 AI 客户端，按方法论协同写作与复盘。</td></tr></tbody></table>

### 多栏布局（`{% columns %}`）

{% columns %}
{% column %}
**左侧 · 适用场景**

- 并排对比方案优劣
- 展示简短的图文或参数对照
{% endcolumn %}
{% column %}
**右侧 · 排版建议**

- 支持 2–4 列，手机端也能双栏并排（极窄屏自动换行）
- 内容较长时更适合用标签页或表格
{% endcolumn %}
{% endcolumns %}

---

## 6. 联动标签页（`{% tabs sync="pkg" %}`）

带相同 `sync` 组名的标签页会自动跨块联动并记住你的偏好——切换下面第一组的包管理器，第二组会同步切换：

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

---

## 7. 步骤教程与富文本时间轴

### 分步教程（`{% stepper %}`）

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

### 富文本时间轴 / 更新日志（`{% updates %}`）

左侧展示日期或版本号，右侧支持任意 Markdown 富文本块：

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

---

## 8. 代码块、文件名与行高亮

普通围栏支持在信息串写 `{2,4-5}` 高亮指定行：

```ts title="greet.ts" {2,4-5}
export function greet(name: string): string {
  const clean = name.trim() || 'Yoji'
  const hour = new Date().getHours()
  const prefix = hour < 12 ? '早安' : '你好'
  return `${prefix}，${clean}！`
}
```

带标题包装的代码块支持 `title`、`lineNumbers="true"`、`overflow="wrap"` 与 `highlight="2,5-6"`：

{% code title="config.yaml" lineNumbers="true" overflow="wrap" highlight="2,5-6" %}
```yaml
server:
  port: 8080
  public_url: https://notes.example.com
notes:
  roundtrip: byte-exact
  prose_version: 3
```
{% endcode %}

---

## 9. 图文画廊、前后对比与富媒体

### 带宽度与对齐的图片（`<figure>`）

<figure><img src="../.gitbook/assets/syntax-compare-after.png" alt="小有纪排版效果示意" width="75%" data-align="center"><figcaption>支持拖拽缩放宽度、左/中/右对齐、图注与一键打码</figcaption></figure>

### 多图画廊（`{% gallery columns="3" %}`）

支持 2 / 3 / 4 列等高网格排布，点击任意图片支持灯箱放大：

{% gallery columns="3" %}
<figure><img src="../.gitbook/assets/syntax-gallery-1.png" alt="松绿暖纸"><figcaption>青苔暖纸</figcaption></figure>

<figure><img src="../.gitbook/assets/syntax-gallery-2.png" alt="落日暖橙"><figcaption>落日暖橙</figcaption></figure>

<figure><img src="../.gitbook/assets/syntax-gallery-3.png" alt="晴空蔚蓝"><figcaption>晴空蔚蓝</figcaption></figure>
{% endgallery %}

### 图片前后对比滑块（`{% compare %}`）

直接左右拖动中间滑块，实时对比排版前后的视觉差异（无脚本或打印自动退化为并排双图）：

{% compare before="../.gitbook/assets/syntax-compare-before.png" after="../.gitbook/assets/syntax-compare-after.png" beforeLabel="纯文本排版" afterLabel="富样式块排版" %}

### 富信息书签与视频嵌入（`{% embed %}`）

粘贴 B站 / YouTube / Vimeo 链接自动渲染 16:9 播放器；普通网页填写可选 `title` 与 `description` 即呈现精致书签卡：

{% embed url="https://github.com/K3333M/yoji-docs" title="yoji-docs · 小有纪官方文档仓库" description="你正在阅读的公开文档站源码仓库，基于标准 GitBook Markdown 与 LANGS.md 维护。" %}

### 本地音视频就地播放与附件（`{% file %}`）

上传 `.mp3` / `.m4a` / `.wav` / `.ogg` 音频或 `.mp4` / `.webm` / `.mov` 视频时自动前置原生播放器，其余文件展示为下载卡片：

{% file src="../.gitbook/assets/syntax-demo-chime.wav" %}
示例提示音（点击上方播放器可直接试听）
{% endfile %}

### 页面引用卡片与按钮

{% content-ref url="notes.md" %}
[返回：Git 知识库与多语言文档站](notes.md)
{% endcontent-ref %}

<a href="../quickstart.md" class="button primary">三分钟快速上手</a>

<a href="../guides/ai-mcp.md" class="button secondary">接入 AI 助手与 MCP</a>

---

## 10. 数学公式与 Mermaid 图表

块级 LaTeX 公式（`$$...$$`）：

$$
\int_{-\infty}^{+\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$

Mermaid 图表（内置 10 种快捷模板，深浅色主题自动重绘）：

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
  x-axis [7月, 8月, 9月, 10月, 11月, 12月]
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
