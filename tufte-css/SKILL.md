---
name: tufte-css
description: Build or restyle articles, essays and docs with Tufte CSS (tufte-css), ET Book, sidenotes and margin notes. Use for standalone pages or scoped integration in Next.js, Astro, MDX or Tailwind.
---

# Tufte CSS

Use a narrow text column, generous right margin, grayscale prose, inherited underlined links and graphics in the reading flow. Keep decoration minimal.

## Choose the integration

- **Dedicated document** — Load [Tufte CSS](https://github.com/edwardtufte/tufte-css) via `tufte-css@1.9.0` or vendor `tufte.css` with its sibling `et-book/` directory and license notices. Preserve relative font paths, the 15px root and a device-width viewport meta tag. Check the installed stylesheet if versions differ.
- **Shared shell** — Official styles are global. In Next.js or Astro isolate them to dedicated reading layouts. For embedded articles or Tailwind Preflight, scope the rules under `.tufte`, reset `sidenote-counter` there and derive sizes from a local 15px base without changing the app root. Keep the 55% column and right-floating notes at 50% width with `-60%` right margin.

Consult [exact v1.9.0 values](references/values.md) when porting or checking styles. The official stylesheet provides no custom properties, `.code` class or booktabs cell styles.

## Markup that affects layout

Put `h1` and optional `p.subtitle` directly inside `article`. Wrap each section in `section`. Keep paragraphs, lists, tables and footers direct children for width selectors. Consistently open sections with italic h2/h3 headings or a small-caps `span.newthought`. Deeper headings lack official styles. Wrap epigraph quotes in `div.epigraph` for italics. Ordinary blockquotes stay roman.

Keep notes inline beside the annotated text. The mobile selector requires adjacent siblings in the same scope. Use unique matching IDs. In JSX or MDX return a fragment with `htmlFor` and `className`.

```html
<label for="sn-a" class="margin-toggle sidenote-number"><span class="sr-only">Show citation</span></label>
<input id="sn-a" type="checkbox" class="margin-toggle">
<span class="sidenote">A numbered citation.</span>
```

CSS supplies numbers. For unnumbered notes use an `mn-` ID, `<label class="margin-toggle" for="mn-a">⊕</label>` and `span.marginnote`. The latter can contain an image with alt text. Keep block elements outside paragraphs.

Add visually hidden label text (e.g. `sr-only`) without a literal number. Official `display: none` checkboxes cannot receive keyboard focus. At 760px and below, visually hide the input while keeping it focusable. Outline the preceding label with `label.margin-toggle:has(+ input.margin-toggle:focus-visible)`. Test Tab and Space. A custom button with `aria-expanded` needs its own behavior and styles to replace the checked selector.

Place figures in sections with a figcaption or margin credit. Use `figure.fullwidth` for wide graphics, `.iframe-wrapper` for 16:9 embeds, `pre > code` for blocks and `div.table-wrapper` for wide tables. See [HTML, JSX and scoped CSS examples](EXAMPLES.md) as needed.

Verify font loading, numbering and unchanged app chrome. Check notes in the right margin above 760px and toggling inline at 760px and below. Check figures, tables and code for page overflow.
