---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_05_gpus_tpus_claude]]"
authors: Tatsu Hashimoto
venue: Stanford CS336 (LLM from Scratch)
date: 2026
tags: [course, systems, gpu, hardware, kernel-optimization]
updated: 2026-08-03
---

## TL;DR

This lecture flips the abstract "resource ledger" of L02 over to its hardware side: it first derives "GPUs are inevitable" from the death of Dennard scaling, then lays out SM / SP / [[Tensor Cores]] and the register→L1→L2→[[HBM]] memory hierarchy as a physical picture, and finally argues that all performance optimization converges on one sentence: **memory is the bottleneck, and the other six techniques are all moves to get around it**. The finale uses [[Flash Attention]] to demonstrate the explanatory power of this framework: it does not change the mathematical semantics of attention, but simply combines tiling + online softmax + recomputation to rewrite the physical implementation.

## Key contributions / claims

- **The two kinds of "fast" are different kinds of fast**: CPUs optimize for latency (large control units, large caches, few ALUs), while GPUs optimize for throughput (small control units, small caches, about 18000 CUDA cores on the H100). The GPU's "small control + massive compute" design works entirely because of the SIMT constraint: **the 32 threads within a warp must execute the same instruction** (different warps may diverge).
- **Tensor cores make matmul a "privileged operation"**: V100 (2017) was the first to ship dedicated MMA circuitry, more than 10 times faster than any other floating-point operation on the GPU. The corollary is Tatsu's prediction that "any future ML architecture that can scale with compute must contain matmul": it is not mathematical elegance that lets matmul win, it is silicon that lets it win, and the success of the [[Transformer]] has a physical basis.
- **The memory wall keeps widening**: compute more than doubles every two years, while memory bandwidth takes three to four years to double. The H100's roofline crossover is at **~295 FLOP/byte** (990 TFLOP/s ÷ 3.35 TB/s), whereas the intensity of ReLU is only 1/4. The extreme consequences have already appeared in industry: prefill (compute-bound) and decode (memory-bound) are deployed on **different hardware** (StepFun 3 even splits further by attention / MLP layers).
- **The unifying theme of the six techniques is "access HBM less"**: low precision (fewer bytes), fusion (fewer accesses), recomputation (trading compute for data movement), coalescing (more efficient per access), tiling (keeping data in shared memory); control divergence is the only one unrelated to memory, and the fix is "don't write an if when you can write a mask/multiply".
- **The engineering reality of [[Mixed Precision Training]]**: the actual wall-clock speedup of fp8 vs fp16 is only **20–30%** (not 2×, since quantization/dequantization eats part of it); the first layer (embedding) and the last layer (lm_head) are first-order terms and hard to quantize. MXFP8 recovers dynamic range by having 32 elements share one E8M0 scale, at a surprising cost: **transpose is no longer free**, and industrial implementations directly store two quantized results, one for the original matrix and one for its transpose.
- **Wave quantization is the real culprit behind "matrix size mysteriously affects throughput"**: with 256×128 tiles, N=1792 produces 98 tiles (the A100's 108 SMs finish them in one wave), while N=1793 produces 120 tiles → two waves are needed, and only 12 SMs do work in the second wave. This explains why [[Andrej Karpathy]] got a 25% speedup in [[nanoGPT]] by padding the vocab from 50257 to 50304.
- **GPUs and TPUs are a case of convergent evolution**: at the single-chip level they are almost isomorphic (both "spread out the matrix multiplication"), and the real difference lies in multi-card networking. Terminology trap: **"tensor core" refers to the matmul circuitry on a GPU, but on a TPU it refers to the processor equivalent to an SM**. The TPU's MXU is a small number of huge systolic arrays, forcing you to do large matmuls (in Tatsu's own paper, the batch size could only be swept up to 64); a GPU is many small units and more flexible.
- **The key mathematical insight of [[Flash Attention]] is online softmax**: [[Softmax]] is a global operator that naturally conflicts with the locality of tiling; this is solved by maintaining only two scalars, a running max `m` and a running normalizer `l`, and accumulating chunk by chunk. HBM I/O drops from $O(L^2)$ to $O(L^2/M)$; the backward pass simply discards the attention matrix and recomputes it tile by tile. Online softmax itself is an old technique from 2018 grafted onto a new setting: **the typical path of systems innovation**.

## Involves

- Entities: [[NVIDIA]] · [[Stanford University]] · [[Tensor Cores]] · [[HBM]] · [[CUDA]] · [[nanoGPT]] · [[Andrej Karpathy]]
- Concepts: [[Flash Attention]] · [[Mixed Precision Training]] · [[FLOPs]] · [[GEMM]] · [[Softmax]] · [[Inference Efficiency]] · [[Scaling Laws]]
- [[Arithmetic Intensity]]
- [[Kernel Fusion]]
- [[TPU]]

## Related sources

- Direct prerequisite: [[CS336 L02 - PyTorch and Resource Accounting]] (the roofline / arithmetic intensity / 12 bytes-per-param accounting lands on silicon here)
- Extending single-card intuition to multiple cards: [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]] (tiling is "fractal": the same idea recurs at the SM / GPU / node / cluster levels)
- [[Modern GPU Programming for MLSys]] (an independent perspective at the kernel and CUDA level, which can be read side by side with the six techniques in this lecture)
- [[Lecture 10 - Reproducing GPT-2 124M]] (Karpathy's 50257→50304 padding trick, for which this lecture gives the physical explanation)

> For all figures, pseudocode and the 7 discussion questions, see the original: `source_path`.
