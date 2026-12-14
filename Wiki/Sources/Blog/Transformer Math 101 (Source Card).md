---
type: source
aliases:
  - Transformer Math 101
domains: [Blog, LLM & Deep Learning]
source_path: "[[Transformer Math 101]]"
authors: Quentin Anthony, Stella Biderman, Hailey Schoelkopf (EleutherAI)
venue: EleutherAI Blog (2023-04-17)
date: 2023-04-17
tags: [transformer-math, flops, vram, scaling-laws, distributed-training, mixed-precision]
updated: 2026-06-04
---
## TL;DR
An engineering-oriented blog post by [[EleutherAI]] ([[Quentin Anthony]] et al.) that uses first principles to break down the **compute (FLOPs) and GPU memory (VRAM) of Transformer training/inference** into a few formulas that can be calculated by hand: total training compute $C\approx 6PD$, training VRAM = model + optimizer + gradients + activations, and the VRAM savings under [[ZeRO Optimization]] / [[3D Parallelism]]. It is a practical foundation for planning training scale and debugging distributed OOMs.

## Key contributions / claims
- **Compute**: $C \approx \tau T = 6PD$ (forward $2PD$ + backward $4PD$); the common unit is the PetaFLOP-day. Measured A100 throughput is about 120–150 TFLOP/s, and [[Flash Attention]] can reach ~180.
- **Chinchilla** ([[Chinchilla Scaling]]): compute-optimal is $D=20P$; but in practice **≥ 200B tokens** is recommended, with model size derived backward from inference cost.
- **Inference VRAM** ≈ $1.2\times$ the model weights; fp16 = 2 bytes/param.
- **Training VRAM breakdown**: [[Mixed Precision Training|Mixed Precision]] requires two copies, fp16 + fp32; **AdamW optimizer state = 12 bytes/param** (fp32 parameters + momentum + variance), reduced to 6 with an 8-bit optimizer; gradients take 2–4 bytes/param; activations are determined by $sbhL(\cdot)$, and **activation recomputation** can be used to trade compute for VRAM.
- **Distributed** ([[ZeRO Optimization]]): ZeRO-1/2/3 successively shard the optimizer/gradients/parameters, reducing VRAM in proportion to #GPUs; combined with tensor + pipeline parallelism, this forms [[3D Parallelism]].

## Involves
- Entities: [[EleutherAI]] · [[Quentin Anthony]]
- Concepts: [[FLOPs]] · [[Scaling Laws]] · [[Chinchilla Scaling]] · [[Mixed Precision Training]] · [[Flash Attention]] · [[ZeRO Optimization]] · [[3D Parallelism]] · [[Transformer]] · [[Large Language Model]]
- [[Pipeline Parallelism]]

## Related sources
- [[Lecture 10 - Reproducing GPT-2 124M]] — Karpathy measures MFU / FLOPs / DDP while reproducing GPT-2; a hands-on counterpart to the formulas in this article
- [[ML Coding Interview Prep]] — estimating training compute/VRAM is a common interview question
- [[Why We Think (Source Card)]] — likewise a high-quality engineering/research blog post (test-time compute on the inference side)

> For details and figures (ZeRO sharding, activation memory, the 3D parallelism grid), see the original article. This card only provides synthesis and cross-references.
