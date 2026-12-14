---
type: concept
aliases:
  - Tensor Cores
  - Tensor Core
  - MMA
tags: []
domains:
  - LLM & Deep Learning
updated: 2026-08-03
sources: 6
---

**Tensor Cores** are hardware units in [[NVIDIA]] GPUs (from the Volta generation onward) dedicated to small-matrix **multiply-accumulate (MMA, matrix-multiply-accumulate)**: a single instruction computes a small block $D = A \times B + C$, delivering matrix throughput orders of magnitude higher than the scalar FMA of general-purpose CUDA cores. They are the physical source of modern deep learning compute.

## Why It Matters

Almost all the compute for [[GEMM]] and attention comes from Tensor Cores — [[Mixed Precision Training]] (bf16/fp16, and even fp8/fp4 on Blackwell) exists precisely to feed them. But Tensor Cores are hard to use: they impose strict requirements on the **layout** of operands in registers/[[HBM]]/shared memory, and these requirements **change from generation to generation**. With the wrong layout, you either get an error or move data around for nothing. [[Modern GPU Programming for MLSys]] devotes two chapters to this, on "Tensor Core operand layouts across GPU generations" plus the special memory TMEM — understanding layout is the core difficulty in writing fast kernels.


## Prerequisites

- [[GEMM]] → [[Mixed Precision Training]] → (this concept)

[[Mixed Precision Training]] is a hard prerequisite: Tensor Cores deliver that compute only at low precision, so bf16/fp8/fp4 are not about "saving some GPU memory while we're at it" but are **the ticket of admission to using this piece of silicon**. [[GEMM]], in turn, explains why it is designed to be good at only one thing — matrix multiplication is the only operation worth building dedicated circuitry for, which also explains why element-wise operators cannot tap into this compute no matter how much they are optimized.

## Key Variants/Lineage

- **Generational evolution**: Volta → Ampere → Hopper → **Blackwell**, with each generation extending the supported data types (fp16/bf16/tf32/int8/fp8/fp4) and instruction forms, and the operand layouts changing accordingly.
- **MMA instructions**: from warp level (mma.sync) to warpgroup level (wgmma), and on to asynchronous forms that cooperate with TMA/TMEM.
- **TMEM (Tensor Memory)**: a special on-chip memory introduced with Blackwell to serve Tensor Core accumulation.
- **Supporting mechanisms**: TMA (asynchronously moves operands into shared memory) and mbarriers (asynchronous coordination), which together support the Tensor Core pipeline.

## vs.

- **vs. CUDA core**: CUDA cores perform general-purpose scalar/vector FMA; Tensor Cores specialize in matrix block multiply-accumulate, with high throughput but restricted forms.
- **vs. [[HBM]] bandwidth**: Tensor Cores set the upper limit on compute, while [[HBM]]/data movement sets the upper limit on data supply; writing a fast kernel means balancing the two (compute-bound vs memory-bound).

## Related
- [[GEMM]] · [[CUDA]] · [[HBM]] · [[Mixed Precision Training]] · [[Flash Attention]] · [[NVIDIA]]
- [[Arithmetic Intensity]]
- [[Kernel Fusion]]
- [[Quantization]]
- [[TPU]]
- [[Tatsunori Hashimoto]]
- [[Triton]]

## Appears in
- [[Modern GPU Programming for MLSys]]

## Next
- [[Flash Attention]] — see how Tensor Core + tiling + IO awareness combine into a real-world, high-value fused kernel.
