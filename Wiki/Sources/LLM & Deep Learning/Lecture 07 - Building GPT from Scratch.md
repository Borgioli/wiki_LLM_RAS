---
type: source
domains: [LLM & Deep Learning]
source_path: "[[07_Let's build GPT from scratch, in code, spelled out.]]"
authors: Andrej Karpathy
venue: YouTube / Neural Networks Zero to Hero
date: 2023-01-17
tags: []
updated: 2026-06-04
---
## TL;DR
Implements a decoder-only [[Transformer]] (GPT style) from scratch on the Tiny Shakespeare dataset, covering the complete build-up from bigram baseline → self-attention → multi-head attention → feedforward → residual connections → LayerNorm → Dropout, ending with a runnable character-level GPT, and discusses its relationship to ChatGPT / RLHF.

## Key Contributions / Claims
- Self-attention = masked weighted aggregation; the Q/K/V decomposition lets each token query and be queried independently
- Key trick: a `tril` mask implements causal attention (future tokens are invisible)
- Scaled dot product: dividing by `sqrt(head_size)` keeps softmax from entering the saturation region
- Residual connections + pre-norm (LayerNorm) are the key to making deep Transformers trainable
- Pretraining ≠ ChatGPT; the latter also requires SFT + RLHF alignment

## Related
- Entities: [[Andrej Karpathy]] · [[nanoGPT]] · [[OpenAI]]
- Concepts: [[Transformer]] · [[Self-Attention]] · [[Multi-Head Attention]] · [[Residual Connection]] · [[Layer Normalization]] · [[Dropout]] · [[Causal Language Model]]

## Related sources
- [[Lecture 06 - makemore WaveNet Hierarchy]]
- [[Lecture 08 - GPT Training Pipeline and RLHF]]
- [[Lecture 10 - Reproducing GPT-2 124M]]

> See the original text for details.
