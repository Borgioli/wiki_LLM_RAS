---
type: concept
aliases:
  - Mixed Precision Training
domains:
  - LLM & Deep Learning
  - Blog
tags: []
updated: 2026-10-25
sources: 12
---

**Mixed Precision Training** is a technique that uses both low-precision (bf16 or FP16) and high-precision (FP32) numerical formats in deep learning training: the forward and backward passes run in low precision to save GPU memory and speed up computation, while the master weights and gradient accumulation are maintained in FP32 to ensure numerical stability.

## Why It Matters

When training a [[Large Language Model]], GPU memory is the primary bottleneck. Compared with pure FP32, mixed precision training can cut peak memory by nearly half, and Tensor Cores deliver far higher throughput on bf16/FP16 than on FP32, making it the standard baseline for speed and memory efficiency in modern large-model training. [[NVIDIA]]'s Ampere architecture (A100) natively supports bf16, further cementing the status of this paradigm. Combined with [[ZeRO Optimization]], it enables extreme memory optimization.


## Prerequisites

- [[FLOPs]] → [[Numerical Stability]] → (this concept)

[[Numerical Stability]] is a true prerequisite rather than a side branch: every trick in mixed precision (keeping FP32 master weights, loss scaling, replacing FP16 with bf16) deals with overflow and rounding at low precision. Without understanding the numerical issues, these practices look like unjustified engineering superstition.

## Variants / Lineage

- **FP16 mixed precision** (NVIDIA V100 era): requires loss scaling to prevent gradient underflow and is more complex to implement.
- **bf16 mixed precision** (mainstream approach): bf16 has the same dynamic range as FP32 (same number of exponent bits), needs no loss scaling, is simpler to implement, and has better [[Numerical Stability]]; it is currently the first choice for large-model training.
- **FP8 training** (frontier exploration): compresses precision further and places higher demands on [[Numerical Stability]]; supported by the H100.

## vs.

- **vs. pure FP32 training**: FP32 is numerically stable but uses a lot of memory and computes slowly; mixed precision keeps FP32 master weights while running the compute-intensive path in low precision.
- **vs. Quantization**: quantization mainly targets the inference stage, compressing weights to INT8/INT4; mixed precision is a precision management strategy for the training stage. The two have different goals but can be stacked.
- **vs. [[ZeRO Optimization]]**: ZeRO reduces per-GPU memory usage through sharding, while mixed precision reduces data size by lowering numerical precision; in practice the two are usually used together.

## Related

- [[ZeRO Optimization]]
- [[Numerical Stability]]
- [[Large Language Model]]
- [[NVIDIA]]
- [[Vanishing Gradient]]
- [[Kaiming Initialization]]
- [[Flash Attention]]
- [[FLOPs]]
- [[Post-Training]]
- [[Arithmetic Intensity]]
- [[Hugging Face]]
- [[Quantization]]
- [[TPU]]
- [[Data Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[Lecture 10 - Reproducing GPT-2 124M]]
- [[Transformer Math 101 (Source Card)]]
- [[A Fix for Softmax and Cross-Entropy]] — under bf16, the cliff in the loss section sits only at margin ≈ 5.5 ($q_t\approx0.996$); in Table 1, the final margin of bf16 standard CE is stuck at 5–6; conclusion: promote the loss section to fp32 or use the fixed formulation; the rounding residuals of bf16 distillation get amplified by Adam into parameter drift

## Next

- [[Quantization]] — the same idea pushed to the inference side and made more aggressive (INT8/INT4); reading the two side by side makes it clear how "training needs gradients, inference does not" determines the lower limit of compressibility.
- [[ZeRO Optimization]] — another orthogonal dimension of memory optimization: mixed precision reduces the **number of bytes per parameter**, ZeRO eliminates **replica redundancy**, and in practice the two are always used together.
