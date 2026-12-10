---
name: tufte-css
description: >
  Build or restyle a web page, article, essay, handout, or docs site in Edward Tufte's typographic style.
  Use when the user mentions Tufte CSS, tufte-css, sidenotes, margin notes, ET Book, or a Tufte-like essay layout
  with a generous right margin. Covers official tufte.css (v1.9.0) markup and tokens, plus how to adopt the
  style in Next.js, Astro, MDX, or Tailwind without restyling app chrome.
---

# Tufte CSS

Style long-form HTML the way [Tufte CSS](https://edwardtufte.github.io/tufte-css/) does: a narrow main column, a generous right margin for sidenotes and figures, ET Book typography, and minimal chrome.

Source of truth: [`edwardtufte/tufte-css`](https://github.com/edwardtufte/tufte-css) on the `gh-pages` branch, written against release **v1.9.0**; if the project pins a newer release, check its `tufte.css` before relying on the values below. Official `tufte.css` has **no CSS custom properties**, **no `.code` class**, and **no booktabs table-cell styles** — never attribute those to official `tufte.css`.

Tufte CSS is a starting point, not a rigid dogma: use its techniques when they serve reading, and adapt when the web calls for it.

## Principles

- Keep the heading outline flat: official styles cover `h1`–`h3` only (`h4`+ is unstyled; flatten the outline instead).
- Pick one section opener and stay consistent: either `h2`/`h3` headings or a `span.newthought` small-caps lead-in — don't mix them across sections.
- High ink-to-data ratio: no boxed cards, drop shadows, or blue link chrome. Color belongs in figures and images; body prose stays greyscale.
- Put asides in the margin beside the sentence they annotate, not in bottom footnotes. Keep graphics in the flow (`figure`, margin figure, or `figure.fullwidth`).
- Prefer prose over bullet lists unless the data is genuinely tabular or list-shaped.

## Getting started

Official install: copy `tufte.css` **and** the sibling `et-book/` font directory (font URLs are relative: `et-book/et-book-roman-line-figures/...`), or install via npm (ships `tufte.css`, `tufte.min.css`, and `et-book/`):

```bash
npm install tufte-css@1.9.0
```

Always include `<meta name="viewport" content="width=device-width, initial-scale=1">` — the `760px` sidenote toggle depends on it.

Shipping `tufte.css` without `et-book/` causes broken `@font-face` loads and silent fallback to Palatino/Georgia. ET Book ships separate roman, italic, and bold faces plus `et-book-roman-old-style` (used for sidenote numbers and `.numeral`).

## Document structure

Put `h1` and optional `p.subtitle` directly inside `article`, and wrap every logical section in `<section>`. Main-column widths only target **direct** children of `section` (`section > p`, `section > footer`, `section > table`, `section > ul/ol/dl`) — omitting `<section>` makes prose stretch across the full article width.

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

| Element | Role | Official type |
|---|---|---|
| `h1` | Document title only | `3.2rem`, weight `400`, line-height `1`, top margin `4rem` |
| `p.subtitle` | Subtitle (not a heading) | `1.8rem` italic, line-height `1` |
| `h2` | Section heading | `2.2rem` italic, weight `400`, line-height `1` |
| `h3` | Low-level heading | `1.7rem` italic, weight `400`, line-height `1` |
| `span.newthought` | Headingless section opener | `font-variant: small-caps`, `1.2em` (inside `<section><p>`) |

`article` uses `padding: 5rem 0`; each `section` adds `padding: 1rem 0`.

## Tokens (`tufte.css` v1.9.0)

Root: `html { font-size: 15px; }`. Every `rem` below is relative to `15px`, not the browser default `16px`. Do not override `html` font-size when loading official `tufte.css`.

| Token | Value |
|---|---|
| Body text / bg | `#111` on `#fffff8` |
| Dark mode (`prefers-color-scheme: dark`) | `body` `#ddd` on `#151515` only (`hr` stays `#ccc`, `.danger` stays `red`; no other dark overrides exist) |
| Body font | `et-book, Palatino, "Palatino Linotype", "Palatino LT STD", "Book Antiqua", Georgia, serif` |
| Sans (`.sans`) | `"Gill Sans", "Gill Sans MT", Calibri, sans-serif`; `letter-spacing: .03em` |
| Mono (`code`, `pre > code`) | `Consolas, "Liberation Mono", Menlo, Courier, monospace` |
| Table wrapper (`.table-wrapper`) | `overflow-x: auto`; `"Trebuchet MS", "Gill Sans", "Gill Sans MT", sans-serif` |
| Old-style numerals (`.numeral`, sidenote numbers) | `et-book-roman-old-style` |
| Body size / line-height | `1.4rem` / `2rem` on `p, dl, ol, ul`; `p` vertical margin `1.4rem` |
| Sidenote / margin note / figcaption | `1.1rem`; notes line-height `1.3`, `figcaption` line-height `1.6` |
| Inline `code` / block `pre > code` | Inline `1.0rem` (`1.42` leading); block `0.9rem`, `width: 52.5%`, `margin-left: 2.5%`, `overflow-x: auto` |
| Links | `color: inherit`, underlined (`text-underline-offset: 0.1em`, `text-decoration-thickness: 0.05em`), no hover/visited color change |
| `.danger` / `hr` | `.danger`: `color: red`; `hr`: `width: 55%`, `1px solid #ccc` |
| Body layout | `width: 87.5%`, `padding-left: 12.5%`, `margin: auto`, `max-width: 1400px`, `counter-reset: sidenote-counter` |
| Main column | `55%` (`section > p/footer/table`); lists `50%` + `-webkit-padding-start: 5%` |
| Sidenote / margin note column | `float: right; clear: right; width: 50%; margin-right: -60%` (inside `blockquote`: `margin-right: -82%; min-width: 59%; text-align: left`) |
| Figure / `.fullwidth` | `figure`: `max-width: 55%`, `margin: 0 0 3em 0`; `.fullwidth`: `max-width: 90%; clear: both` (`div.fullwidth`/`table.fullwidth` also `width: 100%`) |
| Breakpoint | `@media (max-width: 760px)` |

## Markup patterns

### Block quotes and epigraphs

Ordinary quotes use `blockquote` (roman text, `1.4rem`, `blockquote p` and `blockquote footer` at `55%` width; footer right-aligned at `1.1rem`). Epigraphs wrap one or more blockquotes in `div.epigraph` — **only epigraph blockquotes are italic**, with roman `footer` and italic `cite`.

```html
<blockquote cite="https://example.com">
  <p>Quoted paragraph.</p>
  <footer>Edward Tufte, forum post</footer>
</blockquote>

<div class="epigraph">
  <blockquote>
    <p>The English language . . . becomes ugly and inaccurate because our thoughts are foolish.</p>
    <footer>George Orwell, <cite>Politics and the English Language</cite></footer>
  </blockquote>
</div>
```

### Numbered sidenotes and unnumbered margin notes

Both patterns require three **adjacent siblings** in exact order — `label`, `input[type="checkbox"]`, `span` — inline inside the paragraph. The small-screen toggle relies on `.margin-toggle:checked + .sidenote` (or `.marginnote`), so swapping order or inserting any node between the checkbox and span breaks mobile toggles. Give every pair a unique `id`/`for` (prefix `sn-` for sidenotes, `mn-` for margin notes).

- **Sidenote (numbered):** empty `<label>` with `class="margin-toggle sidenote-number"`, then checkbox, then `<span class="sidenote">`. Numbers come from the CSS `sidenote-counter` — never type a manual number inside the label.
- **Margin note (unnumbered):** `<label class="margin-toggle">&#8853;</label>` (hidden on wide screens, tap target on `<760px`), then checkbox, then `<span class="marginnote">`.

```html
<p>Sidenotes live in the margin.<label for="sn-demo" class="margin-toggle sidenote-number"></label><input type="checkbox" id="sn-demo" class="margin-toggle"/><span class="sidenote">This is a sidenote.</span> Continues.</p>

<p>An unnumbered aside.
  <label for="mn-demo" class="margin-toggle">&#8853;</label>
  <input type="checkbox" id="mn-demo" class="margin-toggle"/>
  <span class="marginnote">Margin note with no number.</span>
  Continues.
</p>
```

Never nest `<figure>`, `<div>`, or another `<p>` inside a `<p>` to attach a note — invalid HTML closes the paragraph early and collapses the layout.

### Figures, media, code, and tables

- **Main figure (`<figure>`):** place directly in `<section>` (never inside `<p>`). Put captions/credits in a margin note inside `<figure>`, or use `<figcaption>`.
- **Margin figure:** put `<img ...>` inside a `<span class="marginnote">` within a `<p>`.
- **Full-width figure:** `<figure class="fullwidth">` inside `<section>` / `<article>`.
- **Video/iframe:** `<figure class="iframe-wrapper">` (or `div.iframe-wrapper`) for a responsive 16:9 frame.
- **Code:** inline `<code>`, block `<pre><code>` (or `<pre class="fullwidth"><code>` for `90%` width).
- **Tables:** wrap wide tables in `<div class="table-wrapper">` for horizontal scrolling and tabular sans font.

## Responsive behavior and accessibility

At `max-width: 760px`:
- `body` becomes `width: 84%`, `padding: 0 8%` (dropping the `12.5%` left offset).
- `section > p/footer`, `blockquote p/footer`, and `hr` expand to `100%`; `pre > code` to `97%`; lists and figures to `90%`; `div.table-wrapper` and `table` to `85%`.
- `img` becomes `width: 100%` (watch for small margin icons upscaling).
- `.sidenote` and `.marginnote` hide until their checkbox is checked, then open inline (`width: 95%`). Margin-note `⊕` labels appear and `label { cursor: pointer; }`.

Accessibility notes:
- The checkbox is `display: none`; the paired `<label>` is the interactive toggle. Keep `id`/`for` (JSX `htmlFor`) unique and matched.
- Empty numbered sidenote labels rely on `::after` CSS content, which some screen readers skip — add visually hidden text (e.g. `<span class="sr-only">Sidenote</span>`) if spoken labels are required, without adding a literal number.
- Replace the checkbox with a `<button>` + `aria-expanded` / `aria-describedby` only when reimplementing the CSS yourself (a `<button>` will not trigger official `.margin-toggle:checked` rules).
- Always provide meaningful `alt` text on images.

## Modern stacks

`tufte.css` styles `html`, `body`, `article`, `section`, `h1`–`h3`, `p`, lists, `a`, `img`, and `blockquote` globally.

- **Dedicated reading route (no app shell):** load official `tufte.css` as-is with sibling `et-book/` fonts.
- **Article inside an existing product UI:** never import unscoped `tufte.css` into the root layout. Reimplement the tokens and rules under a `.tufte` (or `<article class="tufte">`) wrapper with `counter-reset: sidenote-counter`. Because `html` stays at the app's root font size (typically `16px`), compute `.tufte` sizes from a `--tufte-root: 15px` base via `calc(...)` or `px` rather than raw `rem` (see [EXAMPLES.md](EXAMPLES.md)). Preserve the `55%` / `50%` / `-60%` geometry.

Framework specifics:
- **Next.js (App Router):** import `tufte-css/tufte.css` only in an article-specific layout, never `app/layout.tsx`. Serve `et-book/` from `public/` and adjust font `url(...)` paths if moved. Generate unique `sn-`/`mn-` IDs per post and use `htmlFor`.
- **Astro:** load `tufte.css` in a dedicated essay layout wrapping `<article>`/`<section>`, or scope under `.tufte` inside a shared layout.
- **MDX:** emit the adjacent `label` / `input` / `span` pattern via a JSX component (returning a Fragment `<>...</>`) or verified remark/rehype plugin so MDX doesn't split the siblings across `<p>` tags.
- **Tailwind:** never mix Tailwind Preflight with unscoped `tufte.css` on the same document (Preflight resets headings, margins, and underlines and fights `html { font-size: 15px }`). Keep Tailwind on the shell and write scoped CSS under `.tufte` rather than approximating with `prose` or utility classes.
- **CSS Modules / Shadow DOM:** keep `label`, `input`, and `span` in the same DOM scope as `counter-reset: sidenote-counter` so adjacent-sibling selectors and CSS counters work.

## Done when

- Complete article structure (`article > section`), consistent section openers, and unique `sn-`/`mn-` `id`/`for` pairs are in place.
- Fonts (`et-book/` or deliberate fallback) resolve cleanly and scoped integrations leave app chrome untouched.
- Checked at both desktop (`>760px`) and mobile (`<=760px`): sidenotes/margin notes align in the right margin on desktop, toggle inline on mobile, and code blocks/tables/figures do not cause horizontal page overflow.

See [EXAMPLES.md](EXAMPLES.md) for a full HTML skeleton, JSX `<Sidenote>` component, and scoped `.tufte` CSS tokens. Live demo and MIT-licensed upstream source: [`edwardtufte/tufte-css`](https://github.com/edwardtufte/tufte-css) (preserve copyright/license notices if vendoring `tufte.css` or `et-book/`).
