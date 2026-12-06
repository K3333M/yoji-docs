---
title: Notes Syntax & Blocks Reference
description: Complete reference of all Markdown, rich inline formatting, click-to-reveal mosaic spoilers, and GitBook-compatible blocks supported by Yoji Notes — each with syntax guidance, live rendered preview, and source code.
icon: spark
---

# Notes Syntax & Blocks Reference

Every block on this page is written using the exact production syntax of **Yoji Notes**, structured as **Syntax Notes → Live Rendered Preview → Source Code**. Click, drag, and toggle any block below to inspect its real desktop and mobile rendering.

{% hint style="info" %}
**Design principle**: All extensions stay **GitBook Markdown compatible** and preserve **byte-exact round-tripping**, so pages stay clean in WYSIWYG editing, Git diffs, static exports, and print.
{% endhint %}

---

## 0. Auto Table of Contents (`{% toc %}`)

- **Purpose**: Automatically generates an in-page anchor index from document headings.
- **Attributes**: `minLevel` (default `"2"`), `maxLevel` (default `"3"`).
- **Editor shortcut**: Type `/toc` to insert and adjust heading levels inline.

{% toc minLevel="2" maxLevel="3" %}

<details>
<summary>View TOC source</summary>

```markdown
{% toc minLevel="2" maxLevel="3" %}
```

</details>

---

## 1. Core Markdown, Tables & Footnotes

- **Purpose**: Headings (`h1`–`h6` with automatic anchors), blockquotes, nested lists, checkable task lists, aligned tables, and linked footnotes[^1].
- **Editor shortcut**: Standard Markdown input rules (`# `, `> `, `- `, `1. `, `- [ ] `) trigger automatically.

> Great documentation is restrained and structured — reach for a rich block only when it genuinely lowers reading friction.

- Unordered list item 1
- Unordered list item 2
  - Nested bullet supported

1. First ordered item
2. Second ordered item

- [x] Byte-exact round-tripping with Git sync
- [x] `LANGS.md` multi-language mirror pages
- [ ] Try these blocks in your own book

| Capability | Visual Editor | Public Site / Print |
| :--- | :---: | ---: |
| Byte-exact round-trip | Preserved | Clean Git diffs |
| Light / Dark & 8 themes | Synced | Synced |
| No-JS graceful fallback | — | Fully readable |

[^1]: Footnotes collect automatically at the bottom of the page with jump-back links.

<details>
<summary>View core Markdown source</summary>

```markdown
> Blockquote content

- [x] Done
- [ ] Todo

| Left | Center | Right |
| :--- | :---: | ---: |
| A | B | C |

Inline footnote reference[^1].

[^1]: Footnote definition.
```

</details>

---

## 2. Rich Inline Formatting & Inline Math

- **Supported syntax**:
  - Basics: `**bold**`, `*italic*`, `<u>underline</u>`, `~~strike~~`, `` `code` ``, `[link](url)`
  - 7 highlight backgrounds: `<mark>` (default amber) and `<mark data-bg="orange|red|green|blue|purple|gray">`
  - 7 text colors: `<span data-color="red|orange|yellow|green|blue|purple|gray">`
  - Keyboard shortcuts: `<kbd>⌘</kbd>`
  - 5 status badges: `<span data-badge="neutral|info|success|warning|danger">`
  - Click-to-reveal inline mosaic: `<span data-spoiler>…</span>` (**click only; hover never leaks**)
  - Inline KaTeX math: `$...$`
- **Editor shortcut**: Select text to format from the floating bar or top format bar.

**Live preview:**

- **Basics**: **bold**, *italic*, <u>underline</u>, ~~strikethrough~~, `inline code`, [internal page link](notes.md)
- **7 highlight backgrounds**:
  <mark>Amber (default)</mark>,
  <mark data-bg="orange">Orange</mark>,
  <mark data-bg="red">Red</mark>,
  <mark data-bg="green">Green</mark>,
  <mark data-bg="blue">Blue</mark>,
  <mark data-bg="purple">Purple</mark>,
  <mark data-bg="gray">Gray</mark>
- **7 text colors**:
  <span data-color="red">Red</span>,
  <span data-color="orange">Orange</span>,
  <span data-color="yellow">Amber</span>,
  <span data-color="green">Green</span>,
  <span data-color="blue">Blue</span>,
  <span data-color="purple">Purple</span>,
  <span data-color="gray">Gray</span>
- **Keyboard keys**: Press <kbd>⌘</kbd> + <kbd>K</kbd> to search, or type <kbd>/</kbd> for slash commands.
- **5 status badges**:
  <span data-badge="neutral">Default</span>
  <span data-badge="info">Beta</span>
  <span data-badge="success">Live</span>
  <span data-badge="warning">Experimental</span>
  <span data-badge="danger">Deprecated</span>
- **Inline mosaic spoiler**: Click to reveal → <span data-spoiler>Hidden answer revealed only on click (click again to mask)</span>.
- **Inline math**: Mass–energy equivalence $E = mc^2$ and quadratic formula $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$.

<details>
<summary>View inline formatting source</summary>

```markdown
<u>underline</u>, <mark>amber</mark>, <mark data-bg="green">green</mark>, <span data-color="blue">blue</span>
Press <kbd>⌘</kbd> + <kbd>K</kbd>
<span data-badge="info">Beta</span> <span data-badge="success">Live</span>
<span data-spoiler>Click-to-reveal secret text</span>
Inline math: $E = mc^2$
```

</details>

---

## 3. Click-to-Reveal Mosaic Spoilers

- **Purpose**: Hide sensitive screenshots, personal data, study answers, or plot spoilers behind a heavy blur + pixel mosaic veil until explicitly clicked.
- **Behavior**: Hover never leaks content; clicking an unrevealed image never opens the lightbox; clicking the top-right button re-masks anytime.
- **Editor shortcuts**: `/spoiler` for rich containers, or click the mosaic icon on any image toolbar for single-image masking.

### 3.1 Rich Block Mosaic (`{% spoiler %}`)

- **Attribute**: Optional `label="..."` to customize the reveal pill text. Wraps arbitrary images, paragraphs, lists, and code blocks.

{% spoiler label="Click to reveal hidden images & text" %}
![Hidden illustration](../../.gitbook/assets/syntax-secret-card.png)

You just revealed the mosaic container:

- Supports arbitrary images, paragraphs, lists, and code inside
- Click the top-right toggle anytime to mask it again
{% endspoiler %}

### 3.2 Single-Image Mosaic (`<figure><img data-spoiler="true">`)

- **Attribute**: Add `data-spoiler="true"` to the `<img>` inside `<figure>`. The `<figcaption>` stays clearly readable below the masked image.

<figure><img src="../../.gitbook/assets/syntax-private-photo.png" alt="Twilight mountain lake photo (mosaicked by default)" data-spoiler="true"><figcaption>Single-image mosaic — click the veil to reveal; click again to open lightbox</figcaption></figure>

<details>
<summary>View mosaic spoiler source</summary>

```markdown
{% spoiler label="Click to reveal hidden images & text" %}
![Hidden illustration](../../.gitbook/assets/syntax-secret-card.png)

Hidden text inside the mosaic block.
{% endspoiler %}

<figure><img src="../../.gitbook/assets/syntax-private-photo.png" alt="Twilight lake" data-spoiler="true"><figcaption>Single-image mosaic</figcaption></figure>
```

</details>

---

## 4. Semantic Callouts & Expandable Details

- **Callouts (`{% hint %}`)**: `style="info"` (default), `"success"`, `"warning"`, or `"danger"`. Insert with `/hint`.
- **Details (`<details>`)**: Collapsed by default; add `open` (`<details open>`) to start expanded. Insert with `/details`.

{% hint style="info" %}
**Info**: Context, definitions, and helpful background notes.
{% endhint %}

{% hint style="success" %}
**Success**: Recommended practices and confirmations.
{% endhint %}

{% hint style="warning" %}
**Warning**: Caveats, edge cases, and migration notes.
{% endhint %}

{% hint style="danger" %}
**Danger**: Irreversible actions or security-critical warnings.
{% endhint %}

<details>
<summary>Expandable details: click to view callout & details source</summary>

```markdown
{% hint style="warning" %}
Callouts can contain lists, code blocks, and links.
{% endhint %}

<details>
<summary>Toggle heading</summary>

Hidden details body.
</details>
```

</details>

---

## 5. Metrics KPI Cards, Card Grids & Multi-Column Layout

### 5.1 Metrics / KPI Dashboard (`<table data-view="metrics">`)

- **Purpose**: Weekly/monthly reviews, finance summaries, workout streaks, and benchmarks.
- **Convention**: Standard `<table>` with `data-view="metrics"`. Columns map to **Label / Value / Trend**; column 3 automatically tints `+`/`↑`/`▲` green and `-`/`↓`/`▼` red. Insert with `/metrics`.

<table data-view="metrics"><thead><tr><th>Metric</th><th>Value</th><th>Trend</th></tr></thead><tbody><tr><td>Monthly Spend</td><td>$620</td><td>↓ 12%</td></tr><tr><td>Workout Days</td><td>18 days</td><td>+20%</td></tr><tr><td>Weight Delta</td><td>64.2 kg</td><td>-0.8 kg</td></tr><tr><td>Notes Published</td><td>12 pages</td><td>↑ 4 pages</td></tr></tbody></table>

### 5.2 Card Grid (`<table data-view="cards">`)

- **Purpose**: Feature overviews, link directories, and structured summaries. Column 1 styles as the card title. Insert with `/cards`.

<table data-view="cards"><thead><tr><th>Title</th><th>Description</th></tr></thead><tbody><tr><td>Git-Native</td><td>Plain Markdown stored in your own Git repo with zero lock-in.</td></tr><tr><td>Multi-Language</td><td>Mirror pages with LANGS.md and automatic hreflang switcher.</td></tr><tr><td>Unified MCP + Skills</td><td>Connect Claude, Cursor, or Antigravity through one endpoint.</td></tr></tbody></table>

### 5.3 Multi-Column Layout (`{% columns %}`)

- **Purpose**: Side-by-side comparisons and concise parallel notes (2–4 columns).
- **Responsive layout**: Displays framed cards side-by-side even in 2 columns on mobile (`minmax(148px, 1fr)`) and wraps cleanly on ultra-narrow viewports. Insert with `/columns`.

{% columns %}
{% column %}
**Left Column · Strengths**

- Clean side-by-side comparisons
- Supports lists, code, and callouts inside
{% endcolumn %}
{% column %}
**Right Column · Guidelines**

- Supports 2–4 columns; fits 2 side-by-side on mobile
- Prefer tabs or tables for longer content
{% endcolumn %}
{% endcolumns %}

<details>
<summary>View metrics, cards & columns source</summary>

```markdown
<table data-view="metrics">
  <thead><tr><th>Metric</th><th>Value</th><th>Trend</th></tr></thead>
  <tbody>
    <tr><td>Monthly Spend</td><td>$620</td><td>↓ 12%</td></tr>
    <tr><td>Workout Days</td><td>18 days</td><td>+20%</td></tr>
  </tbody>
</table>

<table data-view="cards">
  <thead><tr><th>Title</th><th>Description</th></tr></thead>
  <tbody>
    <tr><td>Git-Native</td><td>Plain Markdown with zero lock-in.</td></tr>
  </tbody>
</table>

{% columns %}
{% column %}
**Left**

Left column content.
{% endcolumn %}
{% column %}
**Right**

Right column content.
{% endcolumn %}
{% endcolumns %}
```

</details>

---

## 6. Synced Tabs (`{% tabs sync="..." %}`)

- **Attributes**: Optional `sync="group"` on `{% tabs %}` links all tab groups sharing that key across the page and remembers the reader's choice; `title="..."` sets each tab label.
- **Fallback**: Without JS or in print, every tab panel expands with its heading visible. Insert with `/tabs`.

Switch the package manager in the first group — the second group updates in sync:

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
<summary>View synced tabs source</summary>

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

## 7. Step-by-Step Guides & Rich Timelines

### 7.1 Stepper (`{% stepper %}`)

- **Purpose**: Sequential tutorials and onboarding flows with automatic numbered badges. Insert with `/stepper`.

{% stepper %}
{% step %}
### Connect a Repo or Cloud Workspace
Authorize GitHub / GitLab / Gitea / Gitee, or start immediately in a cloud workspace.
{% endstep %}
{% step %}
### Write with Slash Commands
Press `/` to search and insert any rich block; edits save to cloud drafts first.
{% endstep %}
{% step %}
### Commit & Publish
Review clean diffs, commit atomically, and share publicly or behind a password.
{% endstep %}
{% endstepper %}

### 7.2 Rich Timeline / Changelog (`{% updates %}`)

- **Purpose**: Release notes, project milestones, and periodic recaps.
- **Attribute**: `date="..."` on each `{% update %}` for dates, versions, or phases; right column accepts full rich Markdown. Insert with `/updates`.

{% updates %}
{% update date="2026-12-03" %}
**Rich Block Expansion**

- Added `{% updates %}`, `{% toc %}`, `{% gallery %}`, and `{% compare %}` slider
- Added `<table data-view="metrics">` KPI cards and click-to-reveal `{% spoiler %}` mosaics
{% endupdate %}

{% update date="2026-11-28" %}
**Multi-Language & Editor Upgrade**

- Added `LANGS.md` dual-mode multi-language books and one-click page translation
- Added multi-column layouts, card grids, multi-color highlights, and text colors
{% endupdate %}
{% endupdates %}

<details>
<summary>View stepper & updates source</summary>

```markdown
{% stepper %}
{% step %}
### Step 1
Step body text.
{% endstep %}
{% endstepper %}

{% updates %}
{% update date="2026-12-03" %}
**Release Title**

- Highlight one
- Highlight two
{% endupdate %}
{% endupdates %}
```

</details>

---

## 8. Code Blocks, Titles & Line Highlighting

- **Two forms**:
  1. Fenced code block with optional `title="..."` and `{2,4-5}` line highlight ranges.
  2. Wrapped `{% code title="..." lineNumbers="true" overflow="wrap" highlight="2,5-6" %}`.
- **Interactive toolbar**: Line numbers, word wrap, height expand/collapse, one-click copy, and fold.

```ts title="greet.ts" {2,4-5}
export function greet(name: string): string {
  const clean = name.trim() || 'Yoji'
  const hour = new Date().getHours()
  const prefix = hour < 12 ? 'Good morning' : 'Hello'
  return `${prefix}, ${clean}!`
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

<details>
<summary>View code block & highlight source</summary>

~~~~markdown
```ts title="greet.ts" {2,4-5}
export function greet(name: string): string {
  const clean = name.trim() || 'Yoji'
  const hour = new Date().getHours()
  const prefix = hour < 12 ? 'Good morning' : 'Hello'
  return `${prefix}, ${clean}!`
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

## 9. Figures, Galleries, Image Compare & Rich Media

### 9.1 Sized & Aligned Figures (`<figure>`)

- **Attributes**: `width` (`%` or `px`), `data-align="left|center|right"`, optional `data-spoiler="true"`, and `<figcaption>`. Click any unmasked image to open the lightbox.

<figure><img src="../../.gitbook/assets/syntax-compare-after.png" alt="Yoji rich formatting preview" width="75%" data-align="center"><figcaption>Supports drag resize, left/center/right alignment, captions, and one-click mosaic masking</figcaption></figure>

### 9.2 Image Gallery (`{% gallery %}`)

- **Attribute**: `columns="2|3|4"` (default `"3"`). Auto-adapts to 2 columns on mobile; click any tile for lightbox zoom. Insert with `/gallery`.

{% gallery columns="3" %}
<figure><img src="../../.gitbook/assets/syntax-gallery-1.png" alt="Moss Paper"><figcaption>Moss Paper</figcaption></figure>

<figure><img src="../../.gitbook/assets/syntax-gallery-2.png" alt="Sunset Amber"><figcaption>Sunset Amber</figcaption></figure>

<figure><img src="../../.gitbook/assets/syntax-gallery-3.png" alt="Sky Blue"><figcaption>Sky Blue</figcaption></figure>
{% endgallery %}

### 9.3 Before / After Image Compare (`{% compare %}`)

- **Attributes**: `before`, `after`, and optional `beforeLabel` / `afterLabel`. Supports mouse drag and mobile touch swipe; degrades to side-by-side images without JS or in print. Insert with `/compare`.

{% compare before="../../.gitbook/assets/syntax-compare-before.png" after="../../.gitbook/assets/syntax-compare-after.png" beforeLabel="Plain Text" afterLabel="Rich Blocks" %}

### 9.4 Rich Bookmarks & Video Embeds (`{% embed %}`)

- **Attributes**: `url` (required), optional `title` and `description`. Automatically embeds 16:9 players for YouTube / Bilibili / Vimeo, or renders a rich bookmark card for regular URLs. Insert with `/embed`.

{% embed url="https://github.com/K3333M/yoji-docs" title="yoji-docs · Yoji Official Documentation" description="Source repository powering this public documentation site using GitBook Markdown and LANGS.md." %}

### 9.5 Inline Audio / Video & Attachments (`{% file %}`)

- **Attribute**: `src` (repo-relative asset path); inner text serves as caption. Audio (`.mp3`/`.m4a`/`.wav`/`.ogg`/`.flac`) and video (`.mp4`/`.webm`/`.mov`) render native inline players; other files render download cards. Insert with `/file`.

{% file src="../../.gitbook/assets/syntax-demo-chime.wav" %}
Demo chime audio (press play above to preview inline playback)
{% endfile %}

### 9.6 Page References & Buttons

- **Page reference (`{% content-ref url="..." %}`)**: Framed internal link card.
- **Buttons (`<a class="button primary|secondary">`)**: Primary and secondary call-to-action buttons.

{% content-ref url="notes.md" %}
[Back: Git Knowledge Base & Multi-Language Docs](notes.md)
{% endcontent-ref %}

<a href="../quickstart.md" class="button primary">3-Minute Quickstart</a>

<a href="../guides/ai-mcp.md" class="button secondary">Connect AI & MCP</a>

<details>
<summary>View media, gallery, compare, embed, file & button source</summary>

```markdown
<figure><img src="../../.gitbook/assets/syntax-compare-after.png" alt="Preview" width="75%" data-align="center"><figcaption>Caption</figcaption></figure>

{% gallery columns="3" %}
<figure><img src="../../.gitbook/assets/syntax-gallery-1.png" alt="1"><figcaption>1</figcaption></figure>
<figure><img src="../../.gitbook/assets/syntax-gallery-2.png" alt="2"><figcaption>2</figcaption></figure>
<figure><img src="../../.gitbook/assets/syntax-gallery-3.png" alt="3"><figcaption>3</figcaption></figure>
{% endgallery %}

{% compare before="../../.gitbook/assets/syntax-compare-before.png" after="../../.gitbook/assets/syntax-compare-after.png" beforeLabel="Before" afterLabel="After" %}

{% embed url="https://github.com/K3333M/yoji-docs" title="Title" description="Short summary" %}

{% file src="../../.gitbook/assets/syntax-demo-chime.wav" %}
Audio caption
{% endfile %}

{% content-ref url="notes.md" %}
[Related Page](notes.md)
{% endcontent-ref %}

<a href="../quickstart.md" class="button primary">Primary</a>
<a href="../guides/ai-mcp.md" class="button secondary">Secondary</a>
```

</details>

---

## 10. Display Math & Mermaid Diagrams

- **Display math (`$$...$$`)**: Rendered on demand via KaTeX. Insert with `/math`.
- **Mermaid (` ```mermaid `)**: 10 built-in templates (flowchart, sequence, state, gantt, class, ER, mindmap, timeline, `xychart-beta`, `quadrantChart`), automatically re-themed for light/dark mode. Insert with `/mermaid`.

$$
\int_{-\infty}^{+\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$

{% tabs %}
{% tab title="Flowchart" %}
```mermaid
flowchart LR
  A[Write Markdown] --> B{Review Diff}
  B -->|Approved| C[Commit to Git]
  C --> D[Live Public Site]
```
{% endtab %}
{% tab title="Timeline" %}
```mermaid
timeline
  title Documentation Evolution
  2026 Q1 : Lossless editor & Git sync
  2026 Q2 : LANGS.md & unified MCP
  2026 Q3 : Metrics, gallery, compare & mosaic spoilers
```
{% endtab %}
{% tab title="Bar / Line Chart" %}
```mermaid
xychart-beta
  title "Monthly Published Notes"
  x-axis [Jul, Aug, Sep, Oct, Nov, Dec]
  y-axis "Pages" 0 --> 20
  bar [6, 9, 11, 13, 15, 18]
  line [6, 9, 11, 13, 15, 18]
```
{% endtab %}
{% tab title="Quadrant" %}
```mermaid
quadrantChart
  title Priority Matrix
  x-axis Low Effort --> High Effort
  y-axis Low Impact --> High Impact
  Core Architecture: [0.75, 0.85]
  Quick Wins: [0.25, 0.82]
  Routine Chores: [0.30, 0.25]
```
{% endtab %}
{% endtabs %}

<details>
<summary>View display math & Mermaid source</summary>

~~~~markdown
$$
\int_{-\infty}^{+\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$

```mermaid
flowchart LR
  A[Write Markdown] --> B[Commit to Git]
```
~~~~

</details>

---

## 11. Interactive Data Charts (ECharts)

- **Purpose**: Weekly/monthly review trends, budget comparisons, time distribution, multi-axis self-scoring, and activity heatmaps. Loaded **on demand** just like KaTeX/Mermaid, and automatically re-themed across light/dark mode and all 8 color palettes.
- **Interactive features**: Hover/tap tooltips with units, clickable legend filtering, responsive resizing, and lazy rendering inside hidden tabs/details.
- **Two syntaxes**:
  1. **Declarative ```` ```chart ```` block**: Clean YAML supporting `type: line | area | bar | pie | donut | radar | scatter | heatmap`. Insert via `/chart` with 6 built-in templates.
  2. **Table-backed chart `<table data-view="chart" data-type="bar|line|area|donut|radar">`**: Turns any data table into an interactive chart with a clean top **Chart / Data view** tab switcher and table fallback in print/no-JS.

### 11.1 All 6 Interactive Chart Types

{% tabs %}
{% tab title="Line / Area" %}
```chart
type: area
title: 6-Month Spend vs Savings
unit: USD
x: [Jul, Aug, Sep, Oct, Nov, Dec]
series:
  - name: Spend
    data: [680, 640, 665, 610, 630, 595]
  - name: Savings
    data: [450, 490, 470, 520, 505, 540]
```
{% endtab %}
{% tab title="Bar" %}
```chart
type: bar
title: Category Spend Comparison
unit: USD
x: [Food, Transit, Home, Study, Leisure]
series:
  - name: Last Month
    data: [220, 60, 170, 95, 80]
  - name: This Month
    data: [198, 54, 165, 112, 72]
```
{% endtab %}
{% tab title="Donut" %}
```chart
type: donut
title: Monthly Time Allocation
unit: hrs
data:
  - { name: Deep Work, value: 92 }
  - { name: Study & Reading, value: 34 }
  - { name: Workouts, value: 22 }
  - { name: Family & Rest, value: 48 }
```
{% endtab %}
{% tab title="Radar" %}
```chart
type: radar
title: Monthly 5-Axis Self Review
indicators:
  - { name: Health, max: 10 }
  - { name: Finance, max: 10 }
  - { name: Learning, max: 10 }
  - { name: Output, max: 10 }
  - { name: Energy, max: 10 }
series:
  - name: Last Month
    data: [7.0, 7.5, 6.5, 8.0, 7.2]
  - name: This Month
    data: [8.6, 8.2, 8.8, 9.0, 8.5]
```
{% endtab %}
{% tab title="Heatmap" %}
```chart
type: heatmap
title: Q4 Workout & Writing Activity Heatmap
unit: sessions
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
{% tab title="Scatter" %}
```chart
type: scatter
title: Effort vs Output Quality
xName: Hours
yName: Score
series:
  - name: Deep Dives
    data: [[2, 72, 12], [4.5, 86, 22], [6, 92, 30], [7.5, 95, 34]]
  - name: Retrospectives
    data: [[1.5, 78, 14], [3, 84, 18], [5, 89, 24]]
```
{% endtab %}
{% endtabs %}

### 11.2 Table-Backed Interactive Chart (`<table data-view="chart">`)

Switch between **Chart** and **Data view** tabs at the top anytime to inspect the raw table; in the editor you can switch a single table block between **Cards**, **Metrics**, and **Chart**:

<table data-view="chart" data-type="bar" data-title="Weekly Workout Minutes vs Goal" data-unit="min"><thead><tr><th>Day</th><th>Goal</th><th>Actual</th></tr></thead><tbody><tr><td>Mon</td><td>45</td><td>50</td></tr><tr><td>Tue</td><td>30</td><td>35</td></tr><tr><td>Wed</td><td>45</td><td>40</td></tr><tr><td>Thu</td><td>30</td><td>45</td></tr><tr><td>Fri</td><td>45</td><td>60</td></tr><tr><td>Weekend</td><td>60</td><td>75</td></tr></tbody></table>

<details>
<summary>View interactive chart source</summary>

~~~~markdown
```chart
type: area
title: 6-Month Spend vs Savings
unit: USD
x: [Jul, Aug, Sep, Oct, Nov, Dec]
series:
  - name: Spend
    data: [680, 640, 665, 610, 630, 595]
```

<table data-view="chart" data-type="bar" data-title="Weekly Workout" data-unit="min">
  <thead><tr><th>Day</th><th>Goal</th><th>Actual</th></tr></thead>
  <tbody>
    <tr><td>Mon</td><td>45</td><td>50</td></tr>
  </tbody>
</table>
~~~~

</details>

---

## Appendix: Quick Syntax Cheat Sheet

| Feature | Syntax | Key Attributes / Notes |
| :--- | :--- | :--- |
| Auto TOC | `{% toc %}` | `minLevel="2"` `maxLevel="3"` |
| Auto Subpages / Group Cards | `{% subpages %}` | `mode="auto\|groups\|children\|group"` `view="cards\|list"` `columns="2\|3"` |
| Highlight / Color | `<mark data-bg="...">` / `<span data-color="...">` | 7 semantic palette colors |
| Keys / Badges | `<kbd>…</kbd>` / `<span data-badge="...">` | 5 badge variants: `neutral/info/success/warning/danger` |
| Inline Mosaic | `<span data-spoiler>…</span>` | Strictly click-to-reveal |
| Block Mosaic | `{% spoiler label="..." %}…{% endspoiler %}` | Mixes images, text, lists & code; re-maskable |
| Image Mosaic | `<figure><img src="..." data-spoiler="true">` | Masks image only; keeps caption readable |
| Callout | `{% hint style="info" %}…{% endhint %}` | `info/success/warning/danger` |
| Details | `<details><summary>…</summary>…</details>` | Add `open` to start expanded |
| KPI Metrics | `<table data-view="metrics">…</table>` | Column 3 auto-colors `+`/`↑` green & `-`/`↓` red |
| Card Grid | `<table data-view="cards">…</table>` | Column 1 renders as card title |
| Multi-Column | `{% columns %}{% column %}…{% endcolumn %}{% endcolumns %}` | 2–4 columns; fits 2 side-by-side on mobile |
| Synced Tabs | `{% tabs sync="group" %}{% tab title="..." %}…{% endtab %}{% endtabs %}` | Syncs & remembers selection by `sync` key |
| Stepper | `{% stepper %}{% step %}…{% endstep %}{% endstepper %}` | Auto-numbered steps with connector line |
| Rich Timeline | `{% updates %}{% update date="..." %}…{% endupdate %}{% endupdates %}` | Left date/version, right rich Markdown |
| Code Highlight | ```` ```lang {2,4-5} ```` or `{% code highlight="2,5-6" %}` | Supports `title`, `lineNumbers`, `overflow="wrap"` |
| Image Gallery | `{% gallery columns="3" %}…{% endgallery %}` | 2 / 3 / 4 columns with lightbox zoom |
| Image Compare | `{% compare before="..." after="..." %}` | Optional `beforeLabel` / `afterLabel`, touch drag |
| Bookmark / Video | `{% embed url="..." title="..." description="..." %}` | Auto-embeds YouTube / Bilibili / Vimeo |
| Audio / Video / File | `{% file src="..." %}caption{% endfile %}` | Inline players for audio/video, download card otherwise |
| Page Ref / Button | `{% content-ref %}` / `<a class="button primary">` | `primary` or `secondary` style |
| Math & Diagrams | `$...$` / `$$...$$` / ```` ```mermaid ```` | KaTeX math + 10 Mermaid templates |
| Interactive Charts | ```` ```chart ```` / `<table data-view="chart">` | 6 ECharts types (line/bar/donut/radar/heatmap/scatter) with tooltips & table toggle |
