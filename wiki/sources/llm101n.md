---
title: "LLM101n (Karpathy)"
type: source
tags: [genai, ml]
created: 2026-07-18
updated: 2026-07-18
sources: []
raw: raw/llm101n-readme.md
url: https://github.com/karpathy/LLM101n
---

# LLM101n (Karpathy)

A syllabus by Andrej Karpathy for a course that would build a "Storyteller" LLM
end-to-end — from a bigram language model up through a deployed, multimodal,
ChatGPT-like web app — in Python, C, and CUDA, with minimal CS prerequisites.

**Status: the course itself was never built.** The repo's README states it "does
not yet exist" and was archived in favor of [Eureka Labs](https://eurekalabs.ai).
What exists is the syllabus outline only — 17 chapter titles plus an appendix of
prerequisite topics — no lessons, code, or written content per chapter.

We're using the syllabus as a **structural backbone for self-study**: see
[[llm101n]] in `wiki/paths/` for the ordered learning path. Since there's no
official content to ingest per chapter, each chapter will instead be worked
through as live teaching conversation (see `learning-log.md` for the record of
that), occasionally supplemented by other Karpathy material (nanoGPT, makemore,
micrograd, his YouTube series) or outside sources as needed.

## Syllabus (as published)

1. Bigram Language Model — language modeling
2. Micrograd — machine learning, backpropagation
3. N-gram model — multi-layer perceptron, matmul, gelu
4. Attention — attention, softmax, positional encoder
5. Transformer — transformer, residual, layernorm, GPT-2
6. Tokenization — minBPE, byte pair encoding
7. Optimization — initialization, optimization, AdamW
8. Need for Speed I: Device — device, CPU, GPU
9. Need for Speed II: Precision — mixed precision training, fp16, bf16, fp8
10. Need for Speed III: Distributed — distributed optimization, DDP, ZeRO
11. Datasets — data loading, synthetic data generation
12. Inference I: kv-cache
13. Inference II: Quantization
14. Finetuning I: SFT — supervised finetuning, PEFT, LoRA, chat
15. Finetuning II: RL — RLHF, PPO, DPO
16. Deployment — API, web app
17. Multimodal — VQVAE, diffusion transformer

**Appendix** (topics meant to be woven into the chapters above, not separate
chapters): assembly/C/Python; integer/float/string representations; tensor
shapes/views/strides; PyTorch/JAX; GPT/Llama/MoE architectures; multimodal
formats (image/audio/video, VQVAE, VQGAN, diffusion). These will get their own
concept pages if/when a chapter actually needs them, rather than being
scaffolded up front.
