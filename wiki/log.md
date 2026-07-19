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

## [2026-07-18] ingest | LLM101n (Karpathy)

- Saved the LLM101n README to `raw/llm101n-readme.md` and wrote
  `wiki/sources/llm101n.md` — flagged that the course itself doesn't exist
  yet (archived repo, syllabus outline only, no lesson content).
- Added `wiki/paths/` as a new page type: ordered learning paths distinct
  from the flat, tag-grouped `learning-roadmap.md`. Created
  `wiki/paths/llm101n.md` sequencing all 17 chapters.
- Created 17 `wiki/concepts/` stub pages (one per chapter), all
  `status: not-started`, tagged ml/genai/data-engineering as appropriate.
- Updated `CLAUDE.md` with a "Follow a learning path" operation covering the
  conversational-teaching flow (no raw source per step — the human learns
  live with the agent instead of via ingested documents).
- Regenerated `wiki/learning-roadmap.md` and `wiki/index.md` to include the
  new pages.
