---
title: Notes Syntax & Block Showcase
description: Live interactive showcase of all Markdown, inline styles, click-to-reveal mosaic spoilers, and GitBook rich blocks supported by Yoji Notes.
icon: spark
---

# Notes Syntax & Block Showcase

This page demonstrates every Markdown extension, inline style, and rich content block supported across both the **Yoji Notes** visual editor and SSR public documentation sites. Try switching **synced tabs**, dragging the **image compare slider**, clicking the **mosaic spoilers**, or playing the **embedded audio** right on this page.

{% hint style="info" %}
Every block follows **GitBook-compatible Markdown** and **byte-exact round-tripping**, ensuring clean Git diffs and graceful degradation in plain text, print, or third-party Markdown viewers.
{% endhint %}

{% toc minLevel="2" maxLevel="3" %}

---

## 1. Core Formatting, Tables & Footnotes

Full CommonMark + GFM support including headings (H1–H6 with automatic anchors and outline), blockquotes, nested lists, checkable task lists, column-aligned tables, and footnotes[^1]:

> Great documentation stays restrained and structured — use rich blocks only when they genuinely clarify the reader's mental model.

- Unordered item one
- Unordered item two
  - Multi-level nesting supported

1. Ordered step one
2. Ordered step two

- [x] Byte-exact round-tripping with zero diff noise
- [x] Multi-language `LANGS.md` documentation sites
- [ ] Try these blocks in your own book

| Capability | Visual Editor | Public Site / Print |
| :--- | :---: | ---: |
| Byte-exact round-trip | Preserved | Clean Git diffs |
| Light / dark & 8 themes | Auto-synced | Auto-synced |
| Graceful no-JS fallback | — | Fully readable |

[^1]: Footnotes automatically generate return links at the bottom of the page.

---

## 2. Inline Styles & Inline Math

Select any text in the editor to apply these inline styles from the floating toolbar or top format bar:

- **Core emphasis**: **bold**, *italic*, <u>underline</u>, ~~strikethrough~~, `inline code`, [internal or external links](notes.md)
- **7-color highlights**:
  <mark>Amber (default)</mark>,
  <mark data-bg="orange">Orange</mark>,
  <mark data-bg="red">Red</mark>,
  <mark data-bg="green">Green</mark>,
  <mark data-bg="blue">Blue</mark>,
  <mark data-bg="purple">Purple</mark>,
  <mark data-bg="gray">Gray</mark>
- **7-color text**:
  <span data-color="red">Red</span>,
  <span data-color="orange">Orange</span>,
  <span data-color="yellow">Amber</span>,
  <span data-color="green">Green</span>,
  <span data-color="blue">Blue</span>,
  <span data-color="purple">Purple</span>,
  <span data-color="gray">Gray</span>
- **Keyboard shortcuts**: Press <kbd>⌘</kbd> + <kbd>K</kbd> to search, or type <kbd>/</kbd> to open the slash command menu.
- **Status badges**:
  <span data-badge="neutral">Neutral</span>
  <span data-badge="info">Beta</span>
  <span data-badge="success">Live</span>
  <span data-badge="warning">Experimental</span>
  <span data-badge="danger">Deprecated</span>
- **Click-to-reveal inline mosaic**: Click the masked text here → <span data-spoiler>Hidden answer revealed only on click (never on hover)</span>.
- **Inline LaTeX math**: Mass-energy equivalence $E = mc^2$ and quadratic roots $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$ (type `$...$` in the editor for live WYSIWYG rendering).

<details>
<summary>View inline syntax source</summary>

```markdown
<u>Underline</u>, <mark data-bg="green">Green highlight</mark>, <span data-color="blue">Blue text</span>
<kbd>⌘</kbd> + <kbd>K</kbd>
<span data-badge="success">Live</span>
<span data-spoiler>Hidden text revealed only on click</span>
Inline math $E = mc^2$
```

</details>

---

## 3. Click-to-Reveal Mosaic Spoilers

Protect sensitive screenshots, private notes, quiz answers, or spoilers at three levels: **block container**, **single image**, and **inline text**. Content stays heavily blurred behind a pixel mosaic veil until explicitly clicked, with a one-click re-mask button afterward.

### Rich Block Mosaic (`{% spoiler %}`)

Wrap any combination of images, paragraphs, lists, or code blocks (clicking a masked image never bypasses the veil into the lightbox):

{% spoiler label="Click to reveal hidden images & text" %}
![Hidden illustration](../../.gitbook/assets/syntax-secret-card.png)

You just revealed the mosaic container:

- Supports arbitrary images, paragraphs, lists, and code inside
- Click the top-right toggle anytime to mask it again
{% endspoiler %}

### Single-Image Mosaic (`<figure><img data-spoiler="true">`)

Hover any standalone image in the editor and click the mosaic icon in the floating toolbar to toggle:

<figure><img src="../../.gitbook/assets/syntax-private-photo.png" alt="Twilight mountain lake photo (mosaicked by default)" data-spoiler="true"><figcaption>Single-image mosaic — click the veil to reveal the full photo</figcaption></figure>

---

## 4. Semantic Callouts & Expandable Details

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
<summary>Expandable details: click to view source</summary>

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

## 5. Metrics KPI Cards, Card Grids & Columns

### Metrics / KPI Dashboard (`<table data-view="metrics">`)

Ideal for weekly/monthly reviews, finance summaries, and benchmarks. Column 3 automatically colors `+`/`↑`/`▲` green and `-`/`↓`/`▼` red, and gracefully degrades to a standard table in plain Markdown:

<table data-view="metrics"><thead><tr><th>Metric</th><th>Value</th><th>Trend</th></tr></thead><tbody><tr><td>Monthly Spend</td><td>$620</td><td>↓ 12%</td></tr><tr><td>Workout Days</td><td>18 days</td><td>+20%</td></tr><tr><td>Weight Delta</td><td>64.2 kg</td><td>-0.8 kg</td></tr><tr><td>Notes Published</td><td>12 pages</td><td>↑ 4 pages</td></tr></tbody></table>

### Card Grid (`<table data-view="cards">`)

<table data-view="cards"><thead><tr><th>Title</th><th>Description</th></tr></thead><tbody><tr><td>Git-Native</td><td>Plain Markdown stored in your own Git repo with zero lock-in.</td></tr><tr><td>Multi-Language</td><td>Mirror pages with LANGS.md and automatic hreflang switcher.</td></tr><tr><td>Unified MCP + Skills</td><td>Connect Claude, Cursor, or Antigravity through one endpoint.</td></tr></tbody></table>

### Multi-Column Layout (`{% columns %}`)

{% columns %}
{% column %}
**Left Column · Strengths**

- Clean side-by-side comparisons
- Supports lists, code, and callouts inside
{% endcolumn %}
{% column %}
**Right Column · Guidelines**

- Supports 2–4 columns; fits 2 side-by-side on mobile and wraps cleanly when narrow
- Prefer tabs or tables for longer content
{% endcolumn %}
{% endcolumns %}

---

## 6. Synced Tabs (`{% tabs sync="pkg" %}`)

Tab blocks sharing the same `sync` group stay synchronized across the entire page and remember the reader's choice — switch the package manager below to see both blocks update together:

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

## 7. Stepper Guides & Rich Timeline (`{% updates %}`)

### Stepper (`{% stepper %}`)

{% stepper %}
{% step %}
### Connect a Git Repo
Authorize GitHub, GitLab, Gitea, or Gitee — or start in a cloud workspace.
{% endstep %}
{% step %}
### Write with Slash Blocks
Type `/` to insert any block; all edits save safely to drafts first.
{% endstep %}
{% step %}
### Commit & Publish
Review diffs, commit atomically, and publish a fast SSR docs site.
{% endstep %}
{% endstepper %}

### Rich Timeline / Changelog (`{% updates %}`)

Put dates or version labels on the left and arbitrary rich Markdown blocks on the right:

{% updates %}
{% update date="2026-12-03" %}
**Rich Style Blocks Expansion**

- Added `{% updates %}` timeline, `{% toc %}` in-page index, `{% gallery %}` grid, and `{% compare %}` slider
- Added `<table data-view="metrics">` KPI cards and `{% spoiler %}` click-to-reveal mosaic blocks
{% endupdate %}

{% update date="2026-11-28" %}
**Localization & Editor Polish**

- Added dual-mode `LANGS.md` multi-language support and one-click page translation
- Added columns, card grids, multi-color highlights, and text colors
{% endupdate %}
{% endupdates %}

---

## 8. Code Blocks, Filenames & Line Highlighting

Fenced code blocks support `{2,4-5}` or `highlight="2,4-5"` line highlighting right in the info string:

```ts title="greet.ts" {2,4-5}
export function greet(name: string): string {
  const clean = name.trim() || 'Yoji'
  const hour = new Date().getHours()
  const prefix = hour < 12 ? 'Good morning' : 'Hello'
  return `${prefix}, ${clean}!`
}
```

Titled code wrappers support `title`, `lineNumbers="true"`, `overflow="wrap"`, and `highlight="2,5-6"`:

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

## 9. Galleries, Before/After Compare & Rich Media

### Resizable Figure (`<figure>`)

<figure><img src="../../.gitbook/assets/syntax-compare-after.png" alt="Editorial layout illustration" width="75%" data-align="center"><figcaption>Supports drag-resize, alignment, captions, and one-click mosaic masking</figcaption></figure>

### Image Gallery (`{% gallery columns="3" %}`)

Uniform 2–4 column image grid with click-to-zoom lightbox:

{% gallery columns="3" %}
<figure><img src="../../.gitbook/assets/syntax-gallery-1.png" alt="Sage paper"><figcaption>Sage Paper</figcaption></figure>

<figure><img src="../../.gitbook/assets/syntax-gallery-2.png" alt="Warm sunset"><figcaption>Warm Sunset</figcaption></figure>

<figure><img src="../../.gitbook/assets/syntax-gallery-3.png" alt="Clear sky"><figcaption>Clear Sky</figcaption></figure>
{% endgallery %}

### Before / After Image Compare (`{% compare %}`)

Drag the divider left and right to compare before vs. after (gracefully falls back to side-by-side panes in print or no-JS):

{% compare before="../../.gitbook/assets/syntax-compare-before.png" after="../../.gitbook/assets/syntax-compare-after.png" beforeLabel="Plain Text" afterLabel="Rich Blocks" %}

### Rich Bookmark & Video Embeds (`{% embed %}`)

YouTube, Bilibili, and Vimeo URLs render as 16:9 players; regular links with optional `title` and `description` render as rich bookmark cards:

{% embed url="https://github.com/K3333M/yoji-docs" title="yoji-docs · Official Yoji Documentation Repo" description="The live Git repository behind this documentation site, maintained in GitBook Markdown & LANGS.md." %}

### Inline Audio / Video Playback & File Attachments (`{% file %}`)

Audio (`.mp3`, `.m4a`, `.wav`, `.ogg`) and video (`.mp4`, `.webm`, `.mov`) files automatically mount native players inline; other files render as download cards:

{% file src="../../.gitbook/assets/syntax-demo-chime.wav" %}
Sample audio chime (click play above to listen inline)
{% endfile %}

### Page Reference Cards & CTA Buttons

{% content-ref url="notes.md" %}
[Back to: Git Knowledge Base & Docs Site](notes.md)
{% endcontent-ref %}

<a href="../quickstart.md" class="button primary">3-Minute Quick Start</a>

<a href="../guides/ai-mcp.md" class="button secondary">Connect AI & Unified MCP</a>

---

## 10. Math Equations & Mermaid Diagrams

Block LaTeX equation (`$$...$$`):

$$
\int_{-\infty}^{+\infty} e^{-x^2} \, dx = \sqrt{\pi}
$$

Mermaid diagrams (10 built-in templates, auto-adapting to light/dark themes):

{% tabs %}
{% tab title="Flowchart" %}
```mermaid
flowchart LR
  A[Write Markdown] --> B{Preview & Diff}
  B -->|Approved| C[Commit to Git]
  C --> D[Live SSR Refresh]
```
{% endtab %}
{% tab title="Timeline" %}
```mermaid
timeline
  title Documentation Roadmap
  2026 Q1 : Lossless Editor & Git Sync
  2026 Q2 : LANGS.md & Unified MCP
  2026 Q3 : Metrics, Gallery, Compare & Mosaic Spoilers
```
{% endtab %}
{% tab title="XY Chart" %}
```mermaid
xychart-beta
  title "Monthly Published Pages"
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
