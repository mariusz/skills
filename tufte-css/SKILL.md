---
name: tufte-css
description: >
  Build or restyle a web page, article, essay, handout, or docs site in Edward Tufte's typographic style.
  Use when the user mentions Tufte CSS, tufte-css, sidenotes, margin notes, ET Book, or a Tufte-like essay layout
  with a generous right margin. Covers official tufte.css (v1.9.0) markup and tokens, plus how to adopt the
  style in Next.js, Astro, MDX, or Tailwind without restyling app chrome.
---

# Tufte CSS

Style long-form HTML the way [Tufte CSS](https://edwardtufte.github.io/tufte-css/) does: a narrow main column, a generous right margin for sidenotes and figures, ET Book typography, and almost no chrome.

Source of truth: [`edwardtufte/tufte-css`](https://github.com/edwardtufte/tufte-css) on the `gh-pages` branch, written against release **v1.9.0**; if the project pins a newer release, check its `tufte.css` before relying on the values below. Tokens and class names below are taken from `tufte.css` and the demo `index.html`, not from memory. The official stylesheet has **no CSS custom properties**. Values are hardcoded.

Tufte CSS is a starting point, not a design goal. The project itself says the web is not print: use the techniques when they help, and adapt them when they don't.

## When to use

- New or restyled essays, articles, handouts, documentation, or reading-focused pages.
- The user wants sidenotes, margin notes, or a Tufte-like layout.
- Do **not** drop unscoped `tufte.css` onto a product app shell (nav, dashboard, design system). Scope it, or reimplement the tokens under a wrapper. See [Modern stacks](#modern-stacks).

## Principles

- Think in sentences and sections, not deep heading trees. Official styles cover `h1`–`h3` only. If you reach for `h4`, flatten the outline instead.
- Keep one consistent section opener: either `h2`/`h3`, or a `span.newthought` lead-in. Do not mix them from section to section.
- High ink-to-data ratio: no boxed cards, no drop shadows, no colored link chrome. Color is for figures and images; body text stays greyscale.
- Related asides live in the margin, next to the sentence they annotate, not in a footnote list at the bottom.
- Graphics stay in the flow (`figure`, margin figure, or `figure.fullwidth`). Don't park them on a separate page or behind a click.
- Prefer prose over bullet-point "grunts" unless a list is genuinely the right shape for the data.

## Getting started

Official install: copy `tufte.css` **and** the `et-book/` font directory into the project (font URLs are relative: `et-book/et-book-roman-line-figures/...`). Then:

```html
<link rel="stylesheet" href="tufte.css"/>
```

Or install the npm package, which ships `tufte.css`, `tufte.min.css`, and `et-book/`:

```bash
npm install tufte-css@1.9.0
```

Always include a viewport tag; the 760px sidenote toggle depends on it:

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Font files matter. ET Book ships separate roman, italic, and bold faces plus `et-book-roman-old-style` (used for sidenote numbers and `.numeral`). Without those files, the stack falls back to Palatino, then Georgia.

## Document structure

The demo puts the title and subtitle on `article` itself, then wraps each logical grouping in `section`. Main-column widths apply only to **direct** children of `section` (`section > p`, `section > footer`, `section > table`, `section > ul/ol/dl`). Skip the `section` wrapper and those elements stretch with the article.

```html
<body>
  <article>
    <h1>Document title</h1>
    <p class="subtitle">Optional subtitle</p>
    <section>
      <h2>Section heading</h2>
      <p>Body copy lives here.</p>
    </section>
  </article>
</body>
```

Heading roles:

| Element | Role | Official type |
|---|---|---|
| `h1` | Document title only | 3.2rem, weight 400, line-height 1, top margin 4rem |
| `p.subtitle` | Subtitle, not a heading | 1.8rem italic, line-height 1 |
| `h2` | Section heading | 2.2rem italic, weight 400, line-height 1 |
| `h3` | Low-level heading | 1.7rem italic, weight 400, line-height 1 |
| `h4`+ | Not supported | Unstyled; redesign the outline |

Section lead-in without a heading:

```html
<p><span class="newthought">In his later books</span>, Tufte starts each section with small caps.</p>
```

`.newthought` is `font-variant: small-caps` at `1.2em`. Vertical rhythm still comes from the surrounding `section` padding (`1rem` top and bottom). `article` itself has `padding: 5rem 0`.

## Tokens (from `tufte.css` v1.9.0)

Root: `html { font-size: 15px; }`. All `rem` values below are relative to that 15px root, not the browser default of 16px. Do not override `html` font-size if you want the official scale.

| Token | Value |
|---|---|
| Body text | `#111` (`#111111` in the docs; same color) on `#fffff8` |
| Dark mode, `prefers-color-scheme: dark` | body `#ddd` on `#151515` only. `hr` stays `#ccc`. `.danger` stays `red`. No other dark-mode overrides exist |
| Body font | `et-book, Palatino, "Palatino Linotype", "Palatino LT STD", "Book Antiqua", Georgia, serif` |
| Sans (`.sans`) | `"Gill Sans", "Gill Sans MT", Calibri, sans-serif` with `letter-spacing: .03em` |
| Mono (`code`, `pre > code`) | `Consolas, "Liberation Mono", Menlo, Courier, monospace` |
| Table wrapper font | `"Trebuchet MS", "Gill Sans", "Gill Sans MT", sans-serif` |
| Old-style numerals (`.numeral`, sidenote numbers) | `et-book-roman-old-style` |
| Body size / line-height | `1.4rem` / `2rem` on `p, dl, ol, ul` |
| Paragraph margins | `1.4rem` top and bottom |
| Sidenote / margin note / figcaption | `1.1rem`; sidenotes use line-height `1.3`, captions `1.6` |
| Inline code | `1.0rem`, line-height `1.42` |
| Block code (`pre > code`) | `0.9rem`, width `52.5%`, `margin-left: 2.5%`, `overflow-x: auto` |
| Links | `color: inherit`, underlined, `text-underline-offset: 0.1em`, `text-decoration-thickness: 0.05em`. No hover or visited color change |
| `.danger` | `color: red` (utility in the CSS; unused in the demo) |
| `hr` | `width: 55%`, `1px solid #ccc` |
| Body layout | `width: 87.5%`, `padding-left: 12.5%`, `margin-left/right: auto`, `max-width: 1400px` |
| Main column | `55%` of the body content box (`section > p/footer/table`). Lists are `50%` plus `-webkit-padding-start: 5%` so they share that 55% edge |
| Sidenote column | `width: 50%`, `margin-right: -60%`, `float: right`, `clear: right` |
| Figure default | `max-width: 55%`, `margin: 0 0 3em 0` |
| `.fullwidth` | `max-width: 90%; clear: both`. `div.fullwidth` and `table.fullwidth` also set `width: 100%` |
| Breakpoint | `@media (max-width: 760px)` |

Body also sets `counter-reset: sidenote-counter`. If you scope the stylesheet under a wrapper, reset that counter on the wrapper or sidenote numbers will not start at 1.

## Markup patterns

### Block quotes and epigraphs

Ordinary quotes are a `blockquote` with an optional `footer`. Epigraphs wrap one or more of those in `div.epigraph`. Quoted text is italic; the footer is roman, right-aligned, `1.1rem`. A source title goes in `cite` (italic).

```html
<blockquote cite="https://example.com">
  <p>Quoted paragraph.</p>
  <footer>Edward Tufte, forum post</footer>
</blockquote>

<div class="epigraph">
  <blockquote>
    <p>The English language . . . becomes ugly and inaccurate because our thoughts are foolish.</p>
    <footer>George Orwell, “Politics and the English Language”</footer>
  </blockquote>
  <blockquote>I do not paint things, I paint only the differences between things.<footer>Henri Matisse, <cite>Henri Matisse Dessins: thèmes et variations</cite> (Paris, 1943), 37</footer></blockquote>
</div>
```

### Numbered sidenotes

Sidenotes are three **adjacent siblings** inserted in the middle of the sentence: an empty label, a hidden checkbox, then a `span.sidenote`. Numbers come from a CSS counter, not from text inside the label. Keep the label close to the span. Prefix ids with `sn-`.

```html
<p>Sidenotes live in the margin.<label for="sn-demo" class="margin-toggle sidenote-number"></label><input type="checkbox" id="sn-demo" class="margin-toggle"/><span class="sidenote">This is a sidenote.</span> The sentence then continues.</p>
```

The mobile toggle is the adjacent-sibling rule `.margin-toggle:checked + .sidenote`. Order is mandatory: `label`, then `input`, then `span`. Swap them and small-screen toggles break.

Ids must be unique on the page. The `for` value and the input `id` must match.

### Unnumbered margin notes

Same sibling pattern, but the label has only `margin-toggle` (no `sidenote-number`), contains the toggle glyph `&#8853;` (⊕), and the content span uses `.marginnote`. Prefix ids with `mn-`. On large screens the glyph is hidden (`label.margin-toggle:not(.sidenote-number) { display: none; }`); on small screens it becomes the toggle.

```html
<p>A margin note has no number.
  <label for="mn-demo" class="margin-toggle">&#8853;</label>
  <input type="checkbox" id="mn-demo" class="margin-toggle"/>
  <span class="marginnote">This is a margin note. Notice there isn’t a number preceding the note.</span>
  The sentence continues.
</p>
```

### Figures

Do not wrap a `figure` in a `p`. Put any caption or citation in a margin note **inside** the figure.

```html
<figure>
  <label for="mn-exports-imports" class="margin-toggle">&#8853;</label>
  <input type="checkbox" id="mn-exports-imports" class="margin-toggle"/>
  <span class="marginnote">From Edward Tufte, <em>Visual Display of Quantitative Information</em>, page 92.</span>
  <img src="exports-imports.png" alt="Exports and Imports to and from Denmark and Norway from 1700 to 1780"/>
</figure>
```

Margin figure: wrap the image (and its credit) in a margin note inside a `p`.

```html
<p>
  <label for="mn-rhino" class="margin-toggle">&#8853;</label>
  <input type="checkbox" id="mn-rhino" class="margin-toggle"/>
  <span class="marginnote">
    <img src="rhino.png" alt="Dürer's Rhinoceros"/>
    Citation goes here.
  </span>
  The paragraph discusses the image sitting in the margin.
</p>
```

Full-width figure: `figure.fullwidth` inside an `article`. It takes almost the full width (`max-width: 90%`).

```html
<figure class="fullwidth">
  <img src="napoleons-march.png" alt="Minard's map of Napoleon's Russian campaign, 1812–1813"/>
</figure>
```

Iframes (YouTube and similar) need `.iframe-wrapper` for a 16:9 box (`padding-bottom: 56.25%`). The class works on `figure` or `div`.

```html
<figure class="iframe-wrapper">
  <iframe width="853" height="480" src="https://www.youtube.com/embed/YslQ2625TR4" frameborder="0" allowfullscreen></iframe>
</figure>
```

Images are `max-width: 100%; height: auto`. Below 760px, `img { width: 100%; }`, which can upscale small margin images.

### Code, tables, lists

Inline code is the `code` element. There is **no** `.code` class in `tufte.css`. Extended examples use `pre > code` (or `pre.fullwidth > code` for a wider block).

```html
<p>Use the <code>section</code> element.</p>
<pre><code>npm install tufte-css@1.9.0</code></pre>
```

Current `tufte.css` has no booktabs/table-cell typography. What exists: `section > table` is 55% wide, `table.fullwidth` / `div.fullwidth` are 100% wide, and `div.table-wrapper` adds `overflow-x: auto` plus the Trebuchet/Gill Sans stack. Wrap wide tables:

```html
<div class="table-wrapper">
  <table>
    <thead><tr><th>Year</th><th>Value</th></tr></thead>
    <tbody><tr><td>1780</td><td>54</td></tr></tbody>
  </table>
</div>
```

Lists (`section > ul/ol/dl`) share the 55% edge via `width: 50%` plus 5% start padding. Consecutive `li`/`dt` items get `margin-top: 0.25rem`.

### Utility classes

| Class | Effect |
|---|---|
| `.sans` | Gill Sans stack on that element |
| `.numeral` | ET Book old-style figures |
| `.danger` | `color: red` |
| `.fullwidth` | Widen the element toward the right margin |
| `.iframe-wrapper` | Responsive 16:9 frame |
| `.table-wrapper` | Horizontal scroll + tabular sans font |

## Responsive behavior and accessibility

At `max-width: 760px`:

- Body becomes `width: 84%` with `8%` left and right padding (the 12.5% left offset goes away).
- Main-column elements, block quotes, and `hr` go to `100%` width (lists `90%`, figures `max-width: 90%`).
- `.sidenote` and `.marginnote` are `display: none` until the preceding checkbox is checked, then they open as a block under the line (`width: 95%`).
- The ⊕ label for margin notes is shown; sidenote numbers already act as the tap target.
- `label { cursor: pointer; }`.

Accessibility limits of the official pattern, and how to improve them without breaking the CSS:

- The checkbox is `display: none`, so it is not a visible control. The `label` is the control; keep `for`/`id` paired and unique.
- Numbered sidenote labels are empty. The visible number is CSS `content` on `::after`, which some screen readers skip. Put a visually hidden phrase such as "Sidenote" inside the label if you need a spoken name, and do not type a manual number into the label (the counter would then look doubled).
- Prefer `button` or `aria-describedby` only if you are reimplementing the interaction; a real `button` will not hook the official checkbox CSS.
- In React/JSX use `htmlFor`, not `for`.
- Always include `alt` on images.

## Modern stacks

`tufte.css` styles `html`, `body`, `article`, `section`, `h1`–`h3`, `p`, lists, `a`, `img`, and `blockquote` globally. Loading it on a site that already has a shell will restyle navigation, forms, and application typography.

**Use the official file as-is** when the page *is* the article: a dedicated route or layout with no app chrome, ET Book files next to the CSS, and the exact class names above.

**Reimplement under a wrapper** when the article sits inside a product UI. Do not import unscoped `tufte.css` in the root layout. Move the `html`/`body` rules onto a `.tufte` (or `<article class="tufte">`) wrapper: off-white background, ET Book (or the Palatino/Georgia fallback), `font-size` context, `counter-reset: sidenote-counter`, and the 55% / negative-margin sidenote layout. Leave the site header, sidebar, and components on the product typography. If you introduce custom properties, they are yours; they are not part of official Tufte CSS. Map them 1:1 to the tokens table.

Concrete guidance:

- **Next.js / App Router.** Import `tufte-css/tufte.css` from an article-only layout, not `app/layout.tsx`. Copy or serve `et-book/` as static files and fix the `url(...)` paths if the CSS and fonts are not siblings. Generate unique `sn-` / `mn-` ids (a slug plus index is enough). Use `htmlFor`.
- **Astro.** A content layout that loads `tufte.css` and renders the post inside `<article>` / `<section>` is the straightforward path. Scoped Astro CSS will not replace the official global sheet unless you opt into a wrapper reimplementation.
- **MDX.** Most MDX pipelines wrap raw text in `<p>` and cannot parse a sidenote split across Markdown. Emit the label / input / span pattern as raw HTML, or use a remark/rehype plugin only after you have verified it produces those exact adjacent siblings. Do not nest `<div>` or `<p>` inside a paragraph in order to attach a sidenote.
- **Tailwind.** Tailwind Preflight resets heading sizes, margins, and often underlines, and fights `html { font-size: 15px }`. Do not load Preflight and unscoped `tufte.css` on the same document. For a hybrid UI, keep Tailwind on the shell and write the Tufte typography as ordinary CSS (or a scoped `@layer`) under `.tufte`. Utility-only approximations (`prose`, `w-7/12`, `float-right`) usually miss the `-60%` sidenote offset, the 760px checkbox toggle, and the counter.
- **CSS Modules / Shadow DOM.** The toggle depends on the adjacent-sibling selector and the counter on a common ancestor. Isolation that hides those relationships breaks sidenotes; keep the label, checkbox, and span in the same DOM scope as the counter reset.

When reimplementing, keep the typography and the margin geometry even if you replace the checkbox with a disclosure widget. Changing the 55% / 50% / `-60%` relationship is what makes a page "almost Tufte" instead of actually usable.

## Pitfalls

- Forgetting `<section>` wrappers, so `p` / lists / tables never get the 55% column.
- Duplicate or mismatched sidenote `id` / `for` pairs; copy-pasting `sn-demo` is the usual cause.
- Putting the checkbox before the label, or a non-adjacent node between the input and the `.sidenote` / `.marginnote` span.
- Nesting a `figure`, `div`, or second `p` inside a `p` to attach a note. Invalid HTML; the browser will close the paragraph early and the layout will collapse.
- Wrapping `figure` in a `p`. The docs call this out explicitly.
- Overriding `html { font-size: 15px }`, which silently rescales every `rem` token.
- Loading unscoped `tufte.css` in a global layout and watching the app nav inherit ET Book and underline-on-every-link.
- Shipping the CSS without the `et-book/` directory (broken `@font-face`, silent fallback).
- Horizontal overflow from `pre > code`, wide tables, or full-width images. Use the official `overflow-x: auto` on `pre > code`, wrap tables in `.table-wrapper`, and test at a width under 760px.
- Inventing a `.code` class, CSS variables, or booktabs cell styles and attributing them to official `tufte.css`. They are not in v1.9.0.
- Styling `h4` or coloring links blue to "make them look like links."
- Mixing `.newthought` openers with `h2` headings at random.
- Assuming dark mode is a complete theme. Only the body foreground and background change.

## Attribution and license

[Tufte CSS](https://github.com/edwardtufte/tufte-css) is MIT-licensed, Copyright (c) 2014 Dave Liepmann, and is now an Edward Tufte project. [ET Book](https://github.com/edwardtufte/et-book) is also MIT. If you copy `tufte.css` or the font files into a repo, keep the copyright and license notice with them.

This skill teaches the official patterns; it does not vendor the CSS or the fonts. Live demo: https://edwardtufte.github.io/tufte-css/. A complete article skeleton is in [EXAMPLES.md](EXAMPLES.md).
