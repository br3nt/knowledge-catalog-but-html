# Open Knowledge Format (OKF) — aka HTML

### 📖 [Read the specification → SPEC.md](SPEC.md)

> **This directory is the format.** OKF represents knowledge as a directory of
> files that humans and agents can both read. The original spec made those files
> *markdown with YAML frontmatter*. This fork makes them **HTML** — and shows
> that once you do, the format stops being a specification you have to invent and
> becomes a thing the web already standardised decades ago.

> *Yes — this README and [`SPEC.md`](SPEC.md) are themselves still markdown,
> not HTML.* The lightest-touch transformation stops at the format it
> *describes*: the **bundles** are HTML, while the prose *about* the format
> stays in the medium git hosts render inline. Converting the docs too would
> prove the point twice over — and arguably should — but for now consider it
> the one honest exception to "everything is HTML."

OKF set out to be a **universal, vendor-neutral** way to represent knowledge: not
tied to any agent, framework, model provider, or serving system. The goal was
that anyone could produce it (people by hand, agents, export pipelines, scripts)
and anyone could consume it (a static file server, a knowledge-management UI, an
LLM loading files into context, a search index, a graph viewer).

Every one of those properties is something **HTML already has**, because HTML is
the format the entire web was built to produce, serve, and consume.

## Why HTML *is* OKF

The original "Why OKF?" pitch listed the properties that make plain files a good
knowledge format. Read it again with HTML in mind — every line is already true,
and most are *more* true:

- **Human- and agent-readable.** No SDK or query language stands between a reader
  and the content. A person opens the file in the browser they already have; an
  LLM ingests the markup verbatim.
- **Version-controllable out of the box.** HTML is text. It lives in git, with
  pull requests, line-by-line diffs, blame, and review — exactly like markdown.
- **Portable and lock-in free.** A bundle is a directory. Ship it as a tarball,
  host it in any repo, mount it from any filesystem, serve it from any static
  server. No proprietary API stands between you and your knowledge.
- **Mixes structured and unstructured data deliberately.** `<head>` carries the
  few fields you want to query, filter, or index on (`<meta>`, `<link rel>`,
  JSON-LD); `<body>` carries the prose, schemas, and examples humans and LLMs
  actually read.
- **Minimally opinionated, freely extensible.** A small set of conventions
  ensures interoperability, but a page can carry arbitrary extra `<meta>` and
  arbitrary body markup without breaking any consumer.
- **Composes with existing tooling.** *Every* browser, crawler, screen reader,
  and search engine on earth already speaks HTML. There is nothing larger to
  compose with.
- **Progressive disclosure built in.** A `sitemap.html` lets an agent or human
  navigate the hierarchy one level at a time instead of loading everything at
  once — the same job `index.md` did, under the name the web already uses.
- **Graph-shaped, not just tree-shaped.** Pages link to each other with ordinary
  `<a href>`. The hyperlink graph expresses relationships far richer than the
  parent/child implied by the directory layout — and it is the original,
  literal knowledge graph.

The net effect is unchanged from the original pitch: producers, consumers, and
humans collaborate on the same artifacts the same way they collaborate on source
code. The only difference is that we stopped specifying a new format and used the
one that already won.

## Bundles

Three ready-to-browse example bundles live in [`bundles/`](bundles/). Each is a
directory of HTML files — open any one in a browser, or open its `sitemap.html`
to start at the top:

- [`bundles/ga4/`](bundles/ga4/) — GA4 e-commerce dataset
- [`bundles/stackoverflow/`](bundles/stackoverflow/) — Stack Overflow public dataset
- [`bundles/crypto_bitcoin/`](bundles/crypto_bitcoin/) — Bitcoin blocks / transactions

There is no visualizer to install and no agent to run. The viewer is the browser
you already have; the producer is anything that can write a file.

## Tooling

The original repo shipped a Gemini/BigQuery enrichment agent and a visualizer to
make the format tangible at both ends. With HTML, both ends are already solved —
so instead of a framework there are two small skills:

- **author** — give it anything (notes, a table, a dataset) and it emits a
  **local-first HTML page** that opens straight from disk, no build step.
  [Alpine.js](https://alpinejs.dev/) via CDN when the page needs interactivity.
- **serve** — when a page needs a real origin (fetch, modules, service workers),
  it starts a lightweight static server, with OS-aware setup if you have none.
