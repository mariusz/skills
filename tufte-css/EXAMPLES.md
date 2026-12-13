# Tufte CSS examples

Companion to [SKILL.md](SKILL.md). Tokens and markup follow `edwardtufte/tufte-css` v1.9.0.

## Minimal article skeleton

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8"/>
    <title>Document title</title>
    <link rel="stylesheet" href="tufte.css"/>
    <style>
      .sr-only {
        position: absolute;
        width: 1px;
        height: 1px;
        overflow: hidden;
        clip-path: inset(50%);
        white-space: nowrap;
      }
      @media (max-width: 760px) {
        input.margin-toggle {
          display: inline;
          position: absolute;
          width: 1px;
          height: 1px;
          clip-path: inset(50%);
        }
        label.margin-toggle:has(+ input.margin-toggle:focus-visible) {
          outline: 2px solid currentColor;
          outline-offset: 2px;
        }
      }
    </style>
    <meta name="viewport" content="width=device-width, initial-scale=1">
  </head>
  <body>
    <article>
      <h1>Document title</h1>
      <p class="subtitle">Subtitle or author</p>

      <section>
        <h2>First section</h2>
        <!-- Alternative headingless opener (pick one style across the whole document):
        <p><span class="newthought">This opening sentence</span> uses small caps instead of an h2.</p> -->
        <p>A claim that needs a citation.<label for="sn-citation" class="margin-toggle sidenote-number"><span class="sr-only">Show citation</span></label><input type="checkbox" id="sn-citation" class="margin-toggle"/><span class="sidenote">Edward Tufte, <em>Beautiful Evidence</em>.</span> The paragraph continues.</p>
      </section>

      <section>
        <h2>Second section</h2>
        <div class="epigraph">
          <blockquote>
            <p>For a successful technology, reality must take precedence over public relations, for Nature cannot be fooled.</p>
            <footer>Richard P. Feynman, <cite>“What Do You Care What Other People Think?”</cite></footer>
          </blockquote>
        </div>
        <p>Body copy with an unnumbered aside.
          <label for="mn-aside" class="margin-toggle"><span aria-hidden="true">&#8853;</span><span class="sr-only">Show margin note</span></label>
          <input type="checkbox" id="mn-aside" class="margin-toggle"/>
          <span class="marginnote">Margin notes have no number. The ⊕ glyph is the small-screen toggle.</span>
        </p>
        <figure>
          <label for="mn-figure-credit" class="margin-toggle"><span aria-hidden="true">&#8853;</span><span class="sr-only">Show figure credit</span></label>
          <input type="checkbox" id="mn-figure-credit" class="margin-toggle"/>
          <span class="marginnote">Figure credit and a short reading of the chart.</span>
          <img src="chart.png" alt="Describe the chart’s claim, not just “chart”"/>
        </figure>
        <pre><code>npm install tufte-css@1.9.0</code></pre>
      </section>
    </article>
  </body>
</html>
```

## React / JSX sidenote

Return a Fragment so `label`, `input`, and `span` remain direct adjacent siblings. Use `htmlFor`, a unique `id` and the accessibility styles above.

```jsx
export function Sidenote({ id, children }) {
  return (
    <>
      <label htmlFor={id} className="margin-toggle sidenote-number">
        <span className="sr-only">Show citation</span>
      </label>
      <input type="checkbox" id={id} className="margin-toggle" />
      <span className="sidenote">{children}</span>
    </>
  );
}

// <p>The claim.<Sidenote id="sn-claim">The citation.</Sidenote> Continues.</p>
```

## Scoped reimplementation tokens

Official `tufte.css` defines no custom properties and relies on `html { font-size: 15px }`. When reimplementing inside an app shell whose `html` stays at `16px`, compute sizes from `--tufte-root: 15px` via `calc(...)` instead of raw `rem` so the type scale matches `tufte.css` without rescaling the rest of the app:

```css
.tufte {
  --tufte-bg: #fffff8;
  --tufte-fg: #111;
  --tufte-bg-dark: #151515;
  --tufte-fg-dark: #ddd;
  --tufte-rule: #ccc;
  --tufte-root: 15px;
  --tufte-h1-size: calc(3.2 * var(--tufte-root));
  --tufte-h2-size: calc(2.2 * var(--tufte-root));
  --tufte-h3-size: calc(1.7 * var(--tufte-root));
  --tufte-subtitle-size: calc(1.8 * var(--tufte-root));
  --tufte-body-size: calc(1.4 * var(--tufte-root));
  --tufte-body-leading: calc(2 * var(--tufte-root));
  --tufte-note-size: calc(1.1 * var(--tufte-root));
  --tufte-main-width: 55%;
  --tufte-note-width: 50%;
  --tufte-note-offset: -60%;
  --tufte-fullwidth: 90%;
  --tufte-measure-max: 1400px;
  --tufte-breakpoint: 760px;
  --tufte-serif: et-book, Palatino, "Palatino Linotype", "Palatino LT STD", "Book Antiqua", Georgia, serif;
  --tufte-sans: "Gill Sans", "Gill Sans MT", Calibri, sans-serif;
  --tufte-mono: Consolas, "Liberation Mono", Menlo, Courier, monospace;
  counter-reset: sidenote-counter;
  font-family: var(--tufte-serif);
  background: var(--tufte-bg);
  color: var(--tufte-fg);
}

@media (prefers-color-scheme: dark) {
  .tufte {
    background: var(--tufte-bg-dark);
    color: var(--tufte-fg-dark);
  }
}
```

Reset `counter-reset: sidenote-counter` on `.tufte` so sidenote numbering restarts per article.

## Layout geometry (wide screens)

```
body (max-width 1400px, width 87.5%, padding-left 12.5%)
└─ article (padding 5rem 0)
   └─ section
      ├─ p / footer / table ………… 55% main column
      ├─ ul / ol / dl ……………… 50% + 5% start padding
      ├─ figure ……………………… max-width 55%
      ├─ sidenote / marginnote … float right, width 50%, margin-right -60%
      └─ .fullwidth ………………… max-width 90%
```

Below `760px`, the left offset drops (`width: 84%`, `padding: 0 8%`), main-column elements expand to `100%` (`pre > code` `97%`, lists/figures `90%`, tables `85%`), and notes hide until their checkbox is checked.
