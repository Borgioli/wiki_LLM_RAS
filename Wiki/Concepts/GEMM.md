---
type: concept
aliases:
  - GEMM
  - General Matrix Multiply
  - Matrix Multiplication
domains:
  - LLM & Deep Learning
tags: []
updated: 2026-08-03
sources: 6
---

**GEMM (General Matrix Multiply)** refers to dense matrix multiplication operations of the form $C \leftarrow \alpha AB + \beta C$. It accounts for the overwhelming bulk of deep learning compute: the linear projections, FFN, and attention QK/PV multiplications in a [[Transformer]] are all essentially GEMMs, and the vast majority of [[FLOPs]] in training and inference are spent here.

## Why It Matters

A model's actual throughput is almost entirely determined by the efficiency of the GEMM kernel: for the same math, a naive implementation may reach only a single-digit percentage of peak compute, whereas a SOTA kernel that gets tiling, data layout, [[Tensor Cores]], asynchronous data movement (TMA), and pipelining right can approach the hardware peak. **Without a high-quality GEMM kernel, no amount of [[HBM]] bandwidth and [[Tensor Cores]] compute can be fully fed**, which is exactly why [[Modern GPU Programming for MLSys]] devotes all of Part III (9 steps from tiling to SOTA) to it.


## Prerequisites

- [[FLOPs]] → [[Arithmetic Intensity]] → (this concept)

[[Arithmetic Intensity]] is the key to understanding why this page matters so much: the intensity of matmul is $n/3$, and **only it can cross the hardware critical line, when $n \gtrsim 900$**, while ReLU (1/4), GeLU (≈5), and matrix-vector (≈1) all sit far below that line. So "matrix multiplication is a privileged operation" is not a historical accident but a conclusion that can be calculated.

## Key Variants/Lineage

- **Tiled GEMM**: cuts large matrices into small blocks that fit shared memory / registers, reusing data and hiding [[HBM]] memory access latency.
- **Tensor Core GEMM**: uses the MMA instructions of [[Tensor Cores]] to perform intra-block multiply-accumulate, which requires matching specific operand layouts.
- **Pipelining + warp specialization**: uses TMA to asynchronously prefetch the next block and mbarriers to coordinate, so that data movement overlaps with computation; warp specialization + clusters extend this further ([[NVIDIA]] Hopper/Blackwell).
- **Library implementations**: cuBLAS / CUTLASS provide highly tuned GEMMs, which frameworks ([[PyTorch]]) call by default.

## vs.

- **vs. [[Flash Attention]]**: Flash Attention fuses the two GEMMs in attention with the softmax and tiles them in an IO-aware manner to save [[HBM]] round trips; GEMM is a lower-level, more general primitive.
- **vs. naive triple loop**: mathematically equivalent, but the memory access pattern and degree of parallelism are worlds apart, and performance can differ by one or two orders of magnitude.

## Related
- [[Tensor Cores]] · [[CUDA]] · [[HBM]] · [[Flash Attention]] · [[FLOPs]] · [[Mixed Precision Training]]
- [[Arithmetic Intensity]]
- [[Kernel Fusion]]
- [[Mixture of Experts (MoE)]]
- [[TPU]]
- [[Triton]]

## Appears in
- [[Modern GPU Programming for MLSys]]

## Next
- [[Tensor Cores]] - Understanding "which hardware unit actually performs that intra-block multiply-accumulate, and what operand layout it requires" is the next hurdle on the way from tiled GEMM to SOTA.
