---
type: concept
aliases: [Arithmetic Intensity, Computational Intensity, Roofline]
domains: [LLM & Deep Learning]
tags: [concept, systems, gpu, performance, roofline]
updated: 2026-08-03
sources: 3
---
**Arithmetic Intensity** is the number of floating-point operations an algorithm can perform for every 1 byte of data moved from GPU memory (FLOP/byte). Compare it with the hardware constant **accelerator intensity** (H100 = 990 TFLOP/s ÷ 3.35 TB/s ≈ **295 FLOP/byte**), and you can determine whether a piece of code is compute-bound or memory-bound. That is the entire content of the roofline model.

## Why It Matters

The CS336 systems unit treats it as the **sole criterion**: `MFU = min(1, algorithm intensity / hardware intensity)`. Once you compute it, many "optimization intuitions" are disproven on the spot:

- ReLU has an intensity of 1/4, GeLU ≈ 5, dot ≈ 1/2, and matrix-vector ≈ 1, all far below 295; only matmul's `n/3` crosses the critical line when n ≳ 900. **Corollary: GeLU and ReLU are equally fast on a GPU**, so "switching to a cheaper activation function" is an ineffective optimization.
- Each decode step is a matrix × vector operation (intensity ≈ 1), so **inference is inherently memory-bound**, and buying a more powerful card will not help. This is the motivation for the whole line of [[Grouped-Query Attention (GQA)]] / [[Multi-head Latent Attention (MLA)]] / [[KV Cache]] compression.

**What happens without it**: all you know how to do is count [[FLOPs]], and you then spend your effort cutting multiply-add counts. Yet [[Layer Normalization]] accounts for only 0.17% of a transformer's total FLOPs but can consume 25% of wall-clock time, and three mathematically equivalent GeLU implementations can differ by 10x (the difference lies entirely in the number of HBM round trips). Without this yardstick, the fact that "FLOPs ≠ runtime" cannot be expressed, and the motivation for [[Kernel Fusion]], tiling, and [[Flash Attention]] cannot be explained either. In Percy's own words: *before you can optimize efficiency, you need to be able to describe efficiency*.


## Prerequisites

- [[FLOPs]] → [[HBM]] → (this concept)

Each of the two prerequisites supplies one side of the ratio: the numerator is the amount of computation, and the denominator is the amount of memory traffic. Without either one, the ratio cannot even be discussed. **This is also why it must come after both of them and before all optimization techniques**: every subsequent optimization ([[Kernel Fusion]] / [[Flash Attention]] / [[Quantization]]) raises this ratio.

## Variants / Lineage

- **Drift on the hardware side**: H100 ~295 → B200 ~600. Peak compute grows faster than [[HBM]] bandwidth, so the critical line keeps shifting to the right. The newer the card, the more algorithms that were originally compute-bound fall back into the memory-bound region.
- **Lowering precision directly raises intensity**: for the same ReLU, bf16 has twice the intensity of fp32 (see [[Mixed Precision Training]] / [[Quantization]]).
- **The three-step jump of tiling** (L06): naive matmul O(1) → the ideal O(N) with everything loaded into shared memory (does not fit) → the practical tiled **O(tile_size)**, a trade-off between capacity and reuse, typically 64×64×16.
- The same accounting recurs at the multi-GPU level: a single card avoids HBM↔SM traffic, while multiple cards avoid NVLink/InfiniBand traffic (see [[Collective Operations]]).

## vs.

- **vs. [[FLOPs]]**: FLOPs counts "how much work has to be done", while intensity counts "how much work each byte moved can be spread over". The former cannot predict runtime; only the latter can.
- **vs. MFU**: MFU is the effect, intensity is the cause. To push MFU from 0.5 to 0.7, what you can do is not to switch cards (switching cards only shifts the critical line to the right) but to reduce the share of element-wise operators.
- **vs. occupancy**: occupancy is a division of the register budget. It is a scheduling metric within a kernel, and **higher is not necessarily better** (thread coarsening may actually be faster); intensity is an algorithm-level, hardware-independent quantity.

## Related

- [[FLOPs]] · [[HBM]] · [[GEMM]]: the three line items of the ledger
- [[Kernel Fusion]] · [[Triton]] · [[Flash Attention]]: three means of raising intensity
- [[Inference Efficiency]] · [[KV Cache]]: where the memory-bound conclusion plays out on the inference side
- [[Tensor Cores]] · [[TPU]]: the silicon that makes matmul a "privileged operation"
- [[Mixed Precision Training]] · [[Quantization]] · [[Activation Checkpointing]]

## Appears in

- [[CS336 L02 - PyTorch and Resource Accounting]]
- [[CS336 L05 - GPU and TPU Architecture]]
- [[CS336 L06 - GPU Kernels and Triton]]

## Next

- [[Flash Attention]]: the most famous example of raising intensity, pulling attention from memory-bound back to compute-bound.
- [[KV Cache]]: the direct payoff of the memory-bound conclusion on the inference side: each decode step is matrix × vector (intensity ≈ 1), so switching to a more powerful card will not help, and the only option is to compress the KV.
- [[Kernel Fusion]]: the most general technique: merge multiple element-wise operators into one kernel, eliminating the HBM round trips for intermediate results.
