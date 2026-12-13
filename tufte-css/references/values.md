# Tufte CSS 1.9.0 reference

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

## Small screens

At `max-width: 760px`:
- `body` becomes `width: 84%`, `padding: 0 8%` (dropping the `12.5%` left offset).
- `section > p/footer`, `blockquote p/footer`, and `hr` expand to `100%`; `pre > code` to `97%`; lists and figures to `90%`; `div.table-wrapper` and `table` to `85%`.
- `img` becomes `width: 100%` (watch for small margin icons upscaling).
- `.sidenote` and `.marginnote` hide until their checkbox is checked, then open inline (`width: 95%`). Margin-note `⊕` labels appear and `label { cursor: pointer; }`.
