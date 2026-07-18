# LLM Wiki — Data & AI Learning Base

This directory is a personal knowledge base for learning and writing blogs about
**Data Engineering, Data Science, Machine Learning, Generative AI, and Agentic AI**.

You (the agent) are the wiki's maintainer. The human curates sources, directs
analysis, and asks questions. You do the reading, summarizing, cross-referencing,
and bookkeeping. The wiki is a persistent, compounding artifact — every ingest
should leave it richer, not just longer.

## Layout

```
raw/                  Immutable source material. Never edit these — only read.
  assets/             Downloaded images referenced by raw sources (e.g. via Obsidian Web Clipper).

wiki/                 Everything here is LLM-owned and LLM-written.
  index.md            Catalog of every wiki page: link + one-line summary + tags. Read this first when answering a query.
  log.md              Append-only chronological record of ingests, queries, lints.
  concepts/           One page per idea/technique (e.g. RAG, feature stores, transformer attention).
  tools/              One page per named tool/technology/framework (e.g. Airflow, dbt, LangChain, PyTorch).
  sources/            One page per ingested raw source: summary + key takeaways + links to concepts/tools it touches.
  syntheses/          Evolving thesis pages, one per subdomain: data-engineering.md, data-science.md, ml.md, genai.md, agentic-ai.md.
                       These are the "state of my understanding" pages — update them, don't just append to them.

blog-drafts/          Blog posts drafted from the wiki. Not immutable — iterate freely.
```

There is no folder-per-subdomain split. A page belongs wherever its *type* puts it
(concept, tool, source, synthesis), and which subdomain(s) it relates to is carried
in frontmatter tags instead. This is deliberate: agentic AI, ML, and data engineering
concepts constantly reference each other (e.g. a RAG concept page touches genai,
data-engineering, and agentic-ai) and tag-based cross-linking keeps that natural.

## Frontmatter convention

Every wiki page (concepts, tools, sources, syntheses, blog-drafts) starts with:

```yaml
---
title: <human-readable title>
type: concept | tool | source | synthesis | blog-draft
tags: [data-engineering, data-science, ml, genai, agentic-ai]   # subset that applies, at least one
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: ["[[some-source-page]]", ...]     # wiki-links to source pages this page draws on, if any
---
```

Use Obsidian-style `[[page-name]]` links (filename without `.md`, no path) for all
internal cross-references, in both frontmatter and body. Link liberally — a link to
a page that doesn't exist yet is fine, it flags a page worth creating.

## Operations

### Ingest a source

Triggered when the human drops something into `raw/` and asks you to process it, or
pastes/links content directly.

1. Read the source in full (view referenced images separately if the source is
   clipped markdown with inline images — you can't read text + images in one pass).
2. Discuss key takeaways with the human before writing anything, unless they've
   said to just go ahead.
3. Write or update a page in `wiki/sources/` summarizing it: what it says, why it
   matters, key claims, and links to the concepts/tools it touches.
4. Update every `wiki/concepts/` and `wiki/tools/` page this source touches — new
   pages for new concepts/tools, edits to existing ones. If the source contradicts
   or supersedes an existing claim, don't silently overwrite: note the contradiction
   in the page (e.g. "as of <source>, this claim is disputed / superseded — see...")
   and flag it to the human.
5. Update the relevant `wiki/syntheses/*.md` page(s) — revise the running thesis,
   don't just tack on a bullet.
6. Add the new/updated pages to `wiki/index.md`.
7. Append an entry to `wiki/log.md`.

Default to ingesting one source at a time and staying in the loop with the human
(share what you found, let them steer emphasis) unless they explicitly ask for a
batch/unsupervised pass over multiple sources.

### Query

1. Read `wiki/index.md` first to find candidate pages — don't re-derive from raw
   sources if the wiki already has a synthesized answer.
2. Read the relevant pages (concepts, tools, syntheses, sources) and synthesize an
   answer with citations to the specific wiki pages (and, where useful, the
   underlying raw source).
3. Pick the output form that fits the question: inline answer, a markdown
   comparison table, a new synthesis page, a Marp slide deck, a chart.
4. If the answer is substantial and reusable — a comparison, an analysis, a
   connection between subdomains — offer to file it back into the wiki as a new
   page (usually `wiki/concepts/` or `wiki/syntheses/`) rather than letting it
   die in chat history.

### Draft a blog post

1. Ask which wiki pages / subdomain the post should draw from if not already clear.
2. Pull from `wiki/syntheses/`, `wiki/concepts/`, and `wiki/sources/` — don't
   re-research from raw sources when the wiki already has the synthesis.
3. Write the draft into `blog-drafts/<slug>.md` with frontmatter `type: blog-draft`,
   `sources:` linking every wiki page it drew on, and a `status:` field
   (`draft | revising | final`).
4. Once the human considers a draft final, ask whether to file a lightweight
   `wiki/sources/` page for it too — a published post is itself a source future
   ingests/queries can reference.

### Lint

Run when the human asks for a health check, or proactively suggest one after
several ingests pile up. Check for:

- Contradictions between pages that were never reconciled.
- Stale claims a newer source has superseded (cross-check `sources:` dates).
- Orphan pages in `wiki/` with no inbound `[[links]]` from elsewhere.
- Concepts/tools mentioned repeatedly across pages but with no dedicated page yet.
- Missing cross-references between pages that clearly relate.
- Data gaps worth closing with a web search or a new source suggestion.

Report findings, don't silently fix everything — let the human decide what's worth
the edit.

## index.md format

Organize by section (Concepts / Tools / Sources / Syntheses / Blog Drafts). Each
entry: link, one-line summary, tags. Update on every ingest and every time a page
is added or materially changed.

## log.md format

Append-only, most recent entry last. Each entry starts with a consistent prefix so
it stays greppable:

```
## [YYYY-MM-DD] ingest | <source title>
## [YYYY-MM-DD] query | <short question>
## [YYYY-MM-DD] lint
## [YYYY-MM-DD] blog-draft | <post title>
```

Followed by 1-3 bullets on what happened / what changed. `grep "^## \[" wiki/log.md
| tail -5` should give a readable recent history.

## Ground rules

- Never edit anything in `raw/` — it's the immutable source of truth.
- Everything in `wiki/` is yours to create and edit freely; keep it internally
  consistent rather than just appending.
- Prefer updating an existing page over creating a near-duplicate. Check
  `wiki/index.md` before creating a new concept/tool page.
- This is a local git repo — commits are fine for checkpointing wiki state, but
  only commit when the human asks (per standard git-safety practice).
