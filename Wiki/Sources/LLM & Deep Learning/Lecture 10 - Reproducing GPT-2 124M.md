---
type: source
domains: [LLM & Deep Learning]
source_path: "[[10_Let's reproduce GPT-2 (124M)]]"
authors: Andrej Karpathy
venue: YouTube / Neural Networks Zero to Hero
date: 2024-06-09
tags: []
updated: 2026-06-04
---
## TL;DR
End-to-end reproduction of [[GPT-2]] 124M: implement the model, load OpenAI's weights, optimize training speed step by step (1000ms → 90ms/step), train overnight on FineWeb-EDU, and ultimately surpass the original GPT-2 124M on HellaSwag. This is the practical culmination of the whole series, and the code evolved into the [[nanoGPT]] repository.

## Key contributions / claims
- GPT-2 architecture: pre-norm Transformer, weight sharing between `wte` and `lm_head`, residual layers initialized with `1/sqrt(N)` scaling
- Speed optimization chain: TF32 → bfloat16 → `torch.compile` → Flash Attention → padding the vocabulary to a nice number (50257→50304)
- Training details: cosine LR decay + warmup, gradient clipping, weight decay, gradient accumulation, DDP multi-GPU
- Key finding: at equal parameter count, the number of tokens determines capability; with ~10× fewer tokens, performance approaches that of the GPT-3 Small (125M) checkpoint of the same scale

## Involves
- Entities: [[Andrej Karpathy]] · [[nanoGPT]] · [[OpenAI]] · [[GPT-2]] · [[FineWeb-EDU]]
- Concepts: [[Transformer]] · [[Flash Attention]] · [[Mixed Precision Training]] · [[3D Parallelism]] · [[Learning Rate Schedule]] · [[Gradient Accumulation]]

## Related sources
- [[Lecture 07 - Building GPT from Scratch]]
- [[Lecture 08 - GPT Training Pipeline and RLHF]]

> See the original for details.
