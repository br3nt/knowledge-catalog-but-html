---
name: author
description: Turn anything the user gives you (notes, a table, a dataset, a markdown doc, a description) into a local-first HTML page that opens straight from disk with no server and no build step. Produces OKF-conformant HTML (see okf/SPEC.md) when authoring knowledge bundles. Use when the user wants to create, capture, or convert content into a browsable HTML page or an OKF bundle.
---

# author — anything → a local-first HTML page

The whole premise of this repo: you don't need a framework to produce a
knowledge format, because **HTML is the knowledge format**. This skill takes
whatever the user hands you and writes a single self-contained `.html` file that
opens by double-clicking it — `file://`, no server, no build.

## Output rules

1. **One self-contained file.** Inline the CSS in a `<style>` block. Do not
   reference local assets the page can't reach over `file://` (no root-relative
   `/style.css`, no bare ES module imports). Everything the page needs is either
   inline or loaded from a CDN.
2. **Valid, minimal HTML5.** `<!doctype html>`, `<meta charset="utf-8">`,
   `<meta name="viewport" …>`, a `<title>`, then content. Favor structural
   markup — headings, lists, tables, `<pre><code>` — over walls of prose.
3. **Local-first.** Assume the user opens the file from their filesystem. If a
   feature genuinely needs an origin (fetch of a sibling file, ES modules,
   service workers), say so and hand off to the **serve** skill rather than
   silently producing a page that only works on a server.

## Interactivity → Alpine.js via CDN

If (and only if) the page needs interactivity — filtering, toggles, tabs, a
live search box — use [Alpine.js](https://alpinejs.dev/) from a CDN. It needs no
build step and works from `file://`:

```html
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3/dist/cdn.min.js"></script>
```

```html
<div x-data="{ q: '' }">
  <input x-model="q" placeholder="filter…">
  <ul>
    <template x-for="row in rows.filter(r => r.includes(q))" :key="row">
      <li x-text="row"></li>
    </template>
  </ul>
</div>
```

Static content needs no JS at all — don't add Alpine to a page that doesn't
interact.

## Authoring an OKF bundle

When the user is capturing *knowledge* (a catalog, a dataset, a wiki), produce
HTML that conforms to [`okf/SPEC.md`](../../okf/SPEC.md):

- Each concept is one `.html` file. Metadata goes in `<head>`:
  `<meta name="type">` (required), `<title>`, `<meta name="description">`,
  `<link rel="describes" href="…">` for the underlying resource,
  `<meta name="keywords">` for tags, `<meta name="last-modified">`.
- Cross-link concepts with ordinary `<a href="…/other.html">` — prefer relative
  links so the bundle works from `file://` and when served.
- Add a `sitemap.html` per directory listing its contents (progressive
  disclosure). A bundle is just the folder; zip it to share it.

Look at the bundles under [`okf/bundles/`](../../okf/bundles/) for worked
examples to match.

## Don't

- Don't introduce a bundler, framework, or `package.json`. The point is that
  none of that is needed.
- Don't emit markdown and call it done — emit the HTML.
