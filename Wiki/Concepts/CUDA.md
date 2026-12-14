---
type: concept
aliases:
  - CUDA
  - Compute Unified Device Architecture
domains:
  - LLM & Deep Learning
  - Podcasts
tags: []
updated: 2026-08-03
sources: 8
---

**CUDA (Compute Unified Device Architecture)** is [[NVIDIA]]'s parallel computing platform and programming model. It lets developers write general-purpose computation (GPGPU) on GPUs in a C/C++-like language, turning the graphics card into a programmable massively parallel processor. It is the foundation of the modern deep learning compute stack: the GPU backends of frameworks such as [[PyTorch]] ultimately come down to CUDA kernels.

## Why It Matters

In [[Lex Fridman 494 - Jensen Huang NVIDIA]], [[Jensen Huang]] calls CUDA a "huge bet": adding CUDA to GeForce back then squeezed gross margin by about 50% and at one point drove the market cap down to $1.5 billion, but persisting with it built an **installed base** - "the installed base decides everything", just as x86 beat RISC through sheer volume. This moat is the root of [[NVIDIA]]'s dominance in the AI era, and it is also the concrete vehicle for the "system software/algorithms" layer in its [[Extreme Co-Design]] full-stack optimization.


## Prerequisites

- [[HBM]] → [[Arithmetic Intensity]] → (this concept)

The CUDA this vault cares about is not the API manual but **why writing kernels is worth doing at all** - and the answer lies entirely in the memory hierarchy. Only once you have the tension that "compute is always far from the data" and a computable intensity criterion do `__shared__`, tiling, and fusion become purposeful actions rather than syntax features.

## Key Variants/Lineage

- **CUDA ecosystem libraries**: cuDNN, cuBLAS, CUTLASS, NCCL, etc. provide highly optimized common operators/communication that frameworks call directly.
- **Kernel programming**: [[Flash Attention]], custom operators, etc. are implemented in CUDA (or with Triton generating CUDA/PTX) to stay close to the hardware.
- **Synergy with [[HBM]]**: the performance ceiling of a CUDA kernel is often set by [[HBM]] bandwidth, which has given rise to operator fusion/IO-aware design.

## vs.

- **vs. general-purpose GPU programming (OpenCL, etc.)**: CUDA is tied to [[NVIDIA]] hardware, but its toolchain is mature and its ecosystem the deepest, making it the de facto standard.
- **vs. higher-level frameworks ([[PyTorch]])**: frameworks provide the Python API; CUDA is the execution layer beneath that puts it onto the GPU. The two divide the labor.

## Related

- [[NVIDIA]]
- [[Jensen Huang]]
- [[HBM]]
- [[Extreme Co-Design]]
- [[Flash Attention]]
- [[PyTorch]]
- [[FLOPs]]
- [[Mixed Precision Training]]
- [[Dan Fu]]
- [[Kernel Fusion]]
- [[TPU]]
- [[Triton]]

## Appears in

- [[Lex Fridman 494 - Jensen Huang NVIDIA]]
- [[Modern GPU Programming for MLSys]]

## Next

- [[Kernel Fusion]] - the most general and most valuable move: `Reduce HBM round-trips. Always.`
- [[Triton]] - the path to getting most of the gains without writing CUDA.
- [[Tensor Cores]] - the real source of compute power, and also the hardest part of kernel writing (the operand layout changes from generation to generation).
