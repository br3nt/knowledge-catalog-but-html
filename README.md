# Knowledge Catalog but HTML

> **Premise:** Google's [Open Knowledge Format (OKF)](https://github.com/GoogleCloudPlatform/knowledge-catalog) and Andrej Karpathy's ["LLM wiki" idea](https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) are an elaborate reinvention of something we have already had for thirty years: **HTML**.

This is a fork of Google's [knowledge-catalog](https://github.com/GoogleCloudPlatform/knowledge-catalog) that makes the point by construction. We took OKF and applied the smallest change that proves it: we swapped *"a directory of markdown files with YAML frontmatter"* for **a directory of HTML files** — and almost nothing else had to change, because HTML already does, natively, all the work OKF was specifying from scratch.

It is, to be clear, **tongue-in-cheek** — a fork made to land a point, not a bid to replace anyone's catalog. The joke only works because it keeps turning out to be true.

📝 **The full story:** [OKF is just HTML with extra steps](https://br3nt.github.io/2026/06/18/okf-is-just-html-with-extra-steps.html) — the blog post that kicked this off.

## The argument

OKF wants a knowledge format that is readable by humans, parseable by agents, diffable in version control, and portable across tools and time. HTML is all of those already:

- **Links** — relative or absolute, within a bundle or across the open web. The hyperlink graph *is* the knowledge graph.
- **Structure + style** — that is precisely what HTML and CSS are for.
- **Machine-readable metadata** — `<meta>`, `<link rel>`, and schema.org / Microdata / RDFa / JSON-LD embed a queryable knowledge graph *inside the page*. Google's own crawlers have consumed this for over a decade.
- **A queryable data model** — the DOM. Extract and transform with one standard API, no bespoke SDK.
- **Its own languages** — JavaScript for behaviour, CSS for presentation.
- **Interactivity, accessibility, auth, caching, offline** — all standardised, all already shipping in every browser.
- **Agents read and write it** as easily as humans do, and **WYSIWYG editors** mean nobody has to hand-write it.
- **Universal & zero-install** — every device already ships a renderer; there is nothing to adopt.
- **Backwards-compatible forever** — HTML from 1995 still renders today. No schema registry, no central authority, no migrations.

A bundle is just a folder. Open it in a browser, zip it to share it, or point any static file server at it.

## What changed from OKF

The transformation is deliberately a light touch — the whole point is how *little* had to change:

| OKF | here |
| --- | --- |
| directory of `.md` files | directory of `.html` files |
| YAML frontmatter | `<meta>` tags in `<head>` |
| markdown body | `<body>` |
| `[x](relative/path.md)` links | `<a href="relative/path.html">` |
| `index.md` (progressive disclosure) | `sitemap.html` |
| `log.md` (update history) | `log.html` |
| concept id (path minus `.md`) | the document's own URI — `file://…/path` or `https://host:port/path` |
| bespoke `viz.html` graph viewer | …the browser |

See [`okf/SPEC.md`](okf/SPEC.md) for the full specification, and [`okf/bundles/`](okf/bundles/) for worked examples you can open straight from disk.

## Tooling

Google's repo shipped a Python enrichment agent and a TypeScript toolbox to *produce* and *consume* OKF. We deleted them. With HTML you mostly do not need tooling — but where you want it, it is a couple of small skills instead of a framework:

- **author** — hand it anything (notes, a table, a dataset) and it emits a **local-first HTML page** that opens straight from disk with no build step. [Alpine.js](https://alpinejs.dev/) via CDN if the page needs interactivity.
- **serve** — when a page genuinely needs an origin (fetch, modules, service workers), it spins up a lightweight static server, with OS-aware setup guidance if you do not already have one.

## License & disclaimer

Forked from Google's [knowledge-catalog](https://github.com/GoogleCloudPlatform/knowledge-catalog) and used under the [Apache 2.0](LICENSE.md) license.

This is an **unofficial, independent, tongue-in-cheek fork made to make a rhetorical point.** It is not affiliated with, endorsed by, or a product of Google.
