---
title: "LLM101n Learning Path"
type: path
tags: [genai, ml]
created: 2026-07-18
updated: 2026-07-18
source: "[[llm101n]]"
---

# LLM101n Learning Path

Ordered self-study path following [[llm101n]] (Karpathy's archived syllabus for
"building a Storyteller LLM"). No official lesson content exists for it — each
step below is worked through as a live teaching conversation, with the linked
concept page updated and its `status` flipped as we go. See `learning-log.md`
for the dated record of what was actually covered.

Status shown here mirrors the `status:` field on each linked concept page —
update both together, don't let them drift.

| # | Chapter | Concept page | Status |
|---|---------|--------------|--------|
| 1 | Bigram Language Model | [[bigram-language-model]] | not-started |
| 2 | Micrograd | [[micrograd]] | not-started |
| 3 | N-gram model | [[n-gram-model]] | not-started |
| 4 | Attention | [[attention]] | not-started |
| 5 | Transformer | [[transformer]] | not-started |
| 6 | Tokenization | [[tokenization]] | not-started |
| 7 | Optimization | [[optimization]] | not-started |
| 8 | Need for Speed I: Device | [[device-speed]] | not-started |
| 9 | Need for Speed II: Precision | [[mixed-precision]] | not-started |
| 10 | Need for Speed III: Distributed | [[distributed-training]] | not-started |
| 11 | Datasets | [[llm-datasets]] | not-started |
| 12 | Inference I: KV-Cache | [[kv-cache]] | not-started |
| 13 | Inference II: Quantization | [[quantization]] | not-started |
| 14 | Finetuning I: SFT | [[supervised-finetuning]] | not-started |
| 15 | Finetuning II: RL | [[rlhf]] | not-started |
| 16 | Deployment | [[deployment]] | not-started |
| 17 | Multimodal | [[multimodal]] | not-started |

## Appendix threads

Prerequisite topics Karpathy calls out as things to weave into the chapters
above rather than standalone steps. No pages yet — create one the first time a
chapter actually needs it:

- Programming languages: Assembly, C, Python
- Data types: Integer, Float, String (ASCII, Unicode, UTF-8)
- Tensor: shapes, views, strides, contiguous
- Deep learning frameworks: PyTorch, JAX
- Neural net architectures: GPT (1-4), Llama (RoPE, RMSNorm, GQA), MoE
- Multimodal formats: image/audio/video, VQVAE, VQGAN, diffusion

## How to advance this path

1. Pick the next `not-started` step (top to bottom, unless you want to jump
   around — it's your call).
2. We work through it in conversation — I teach, you ask, we go as deep as you
   want.
3. Afterward I update that chapter's concept page with what was actually
   covered, flip its `status` (and the row above) to `learning` or `learned`,
   add a dated entry to `wiki/learning-log.md`, and regenerate
   `wiki/learning-roadmap.md`.
4. If real external material gets used for a chapter (a paper, a Karpathy
   video, someone else's writeup), that goes through the normal ingest flow in
   `CLAUDE.md` as its own source, cited on the concept page.
