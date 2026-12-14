---
type: source
aliases:
  - Modern GPU Programming for MLSys
  - MLC GPU Programming
  - Modern GPU Programming
domains: [LLM & Deep Learning]
source_path: "https://mlc.ai/modern-gpu-programming-for-mlsys/"
authors: MLC Community (derived from the [[Carnegie Mellon University]] MLSys course series)
venue: mlc.ai open online textbook (Web book)
date: 2026
tags: [gpu, cuda, kernel, gemm, flash-attention, tensor-core, tma, blackwell, mlsys]
updated: 2026-06-26
---

## TL;DR
An open online textbook maintained by the [[MLC Community]] that turns the belief that "in ML systems, performance ultimately depends on the quality of a small number of GPU kernels" into a **runnable** course on GPU kernel optimization. It takes the [[NVIDIA]] **Blackwell** generation as its primary target architecture, writes its examples in the in-house **TIRx** Python DSL, and progresses step by step from tiled [[GEMM]] all the way to SOTA, and then to a complete 4-kernel implementation of [[Flash Attention]]. It is an engineering-oriented main-line read that strings together scattered concepts such as [[CUDA]] / [[HBM]] / [[Tensor Cores]] into "how to actually write fast kernels".

## Key contributions / claims
- **Core thesis**: the performance bottleneck of modern AI workloads often lies in a few critical kernels ([[GEMM]], attention), so kernel quality = system performance.
- **Part I Understanding the GPU**: the GPU execution model, "what makes a kernel fast", data layouts and their notation, [[Tensor Cores]] operand layouts across GPU generations, asynchronous data movement with **TMA**, [[Tensor Cores]], the special memory **TMEM**, asynchronous coordination with **mbarriers**, and Cluster Launch Control.
- **Part II TIRx overview**: an introduction to the TIRx DSL + the Layout API (the vehicle for the runnable examples used throughout the book).
- **Part III GEMM: from tiling to SOTA**: build a tiled [[GEMM]] in 9 progressive steps → pipeline it with TMA → scale it with warp specialization + clusters.
- **Part IV Flash Attention 4**: a complete attention kernel implementation (the engineering realization of the latest generation of [[Flash Attention]]).
- **Reference**: debugging, compiler internals, and language reference documentation.

## Involves
- Entities: [[MLC Community]] · [[Carnegie Mellon University]] · [[NVIDIA]]
- Concepts: [[GEMM]] · [[Tensor Cores]] · [[Flash Attention]] · [[CUDA]] · [[HBM]] · [[Mixed Precision Training]] · [[Inference Efficiency]]

## Related sources
- [[Transformer Math 101 (Source Card)]] - breaks FLOPs / VRAM down into first-principles formulas; this book picks up with "so how do those FLOPs actually get fully utilized on the hardware"
- [[Lecture 10 - Reproducing GPT-2 124M]] - Karpathy's lecture introduces [[Flash Attention]] as a black box; this book is the internal implementation of that black box

## Links
- Online textbook: https://mlc.ai/modern-gpu-programming-for-mlsys/

> For details, see the original (an online textbook, not a raw file in the vault): https://mlc.ai/modern-gpu-programming-for-mlsys/ . This card only provides synthesis and cross-references and does not reproduce the full text.
