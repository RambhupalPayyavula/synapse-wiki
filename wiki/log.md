# Log

Append-only chronological record of ingests, queries, lints, and blog drafts.
Most recent entry last. `grep "^## \[" wiki/log.md | tail -5` for recent history.

## [2026-07-18] setup

- Initialized the LLM wiki: `raw/`, `wiki/` (concepts, tools, sources, syntheses),
  `blog-drafts/`, and the `CLAUDE.md` schema.
- Unified wiki, tagged by subdomain (data-engineering, data-science, ml, genai,
  agentic-ai) rather than split into per-subdomain folders.
- No sources ingested yet.

## [2026-07-18] setup | learning tracker

- Added a learning-progress layer: `status: not-started | learning | learned`
  frontmatter field on `wiki/concepts/` and `wiki/tools/` pages, a personal
  `wiki/learning-log.md` journal, and a regenerable `wiki/learning-roadmap.md`
  grouping concepts/tools by status and subdomain, with a Gaps section for
  things referenced but not yet given a page.
- Updated `CLAUDE.md` with the new operation ("Track learning progress") and
  updated `wiki/index.md` with a Learning Tracker section.
