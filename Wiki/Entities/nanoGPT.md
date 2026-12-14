---
type: entity
category: system
aliases:
  - nanoGPT
domains:
  - LLM & Deep Learning
tags:
  - library
  - gpt
  - education
updated: 2026-06-04
sources: 4
---

[[Andrej Karpathy]]'s minimalist GPT training repository, the companion code for Zero to Hero Lecture 07 (building a Transformer from scratch) and Lecture 10 (training a small GPT-2 on [[FineWeb-EDU]]), capable of reproducing [[GPT-2]] 124M on a single GPU.

## Key facts

- The core file `model.py` is about 300 lines and cleanly implements multi-head self-attention, [[Layer Normalization]], and FFN.
- Supports mixed precision training ([[Mixed Precision Training]]), gradient accumulation, and DDP multi-GPU scaling.
- Lecture 07 builds all components by hand; Lecture 10 connects to the [[FineWeb-EDU]] dataset and demonstrates [[Scaling Laws]] experiments.
- Uses [[tiktoken]] for BPE tokenization (consistent with [[GPT-2]] / GPT-4).
- GitHub repository: `karpathy/nanoGPT`, one of the most frequently cited pieces of teaching code for learning how to implement the [[Transformer]] architecture.

## Related

- [[Andrej Karpathy]] — Author
- [[GPT-2]] — Reproduction target
- [[FineWeb-EDU]] — Lecture 10 training dataset
- [[tiktoken]] — Tokenization tool
- [[Transformer]] — Core architecture
- [[Layer Normalization]] — Implementation component
- [[Flash Attention]] — Efficiency optimization option
- [[Mixed Precision Training]] — Training acceleration technique
- [[Scaling Laws]] — Lecture 10 experiment topic
- [[Causal Language Model]] — Model paradigm
- [[Muon]]

## Appears in

- [[Lecture 07 - Building GPT from Scratch]]
- [[Lecture 10 - Reproducing GPT-2 124M]]
