---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_02_pytorch_einops_claude]]"
authors: Percy Liang
venue: Stanford CS336 (LLM from Scratch)
date: 2026
tags: [course, systems, resource-accounting, pytorch, precision]
updated: 2026-08-03
---

## TL;DR

The title says PyTorch / einops, but in substance this is the required primer for the whole systems unit of the course: **"there is no ML magic today, only counting"** - counting bytes, counting FLOPs, counting money. The main line of argument is *before you can optimize efficiency, you need to be able to describe efficiency*: every later optimization (fusion, FlashAttention, ZeRO/FSDP, GQA) rests on being able to break each step down into three accounts, compute / memory / bandwidth; and this mindset can be learned at small scale and **transferred losslessly** to $100M-class training. The lecture opens and closes with two pieces of napkin math (how long it takes to train 70B × 15T on 1024×H100, and how large a model 8×H100 can train), and in between fills in where every number comes from.

## Key contributions / claims

- **Where the 6ND formula is born**: forward is `2·B·N`; in backward, each layer has to compute two terms, `∂L/∂h_in` and `∂L/∂W`, at `2·B·D·D` each, so backward = 2× forward, for a total of **`6·B·N`**. Writing the two backward expressions with einsum shows directly that they have the same FLOP count. Clear boundary: it holds strictly only for MLP/linear layers; at long context, the `O(L²)` term of attention makes it inaccurate.
- **Adam costs 12 bytes per parameter** (2 for bf16 parameters + 2 for bf16 gradients + 4+4 for fp32 first/second moments) → for a 70B model these three items alone come to 840GB. The lecture notes also add an easily overlooked premise: the opening estimate that "8×80GB can train 53B" **already assumes ZeRO-3/FSDP sharding by default**; with plain DDP, the upper bound is only `80e9/12 ≈ 6.7B`.
- **The unified view of the precision family is "how to split the sign/exponent/mantissa budget"**: fp16 has only 5 exponent bits, so `1e-8` underflows straight to 0 and loss scaling is needed to rescue it; bf16 keeps fp32's 8 exponent bits and cuts the mantissa to 7 bits - **what deep learning needs is dynamic range, not resolution**. fp4/NVFP4 can represent only 16 values and relies on block scaling (a shared scale for every 16-32 values) to move the dynamic range from per-value to per-block.
- **The reason optimizer state must be fp32 is "accumulation", not "precision fastidiousness"**: with `v_t = β₂v_{t-1} + (1-β₂)g_t²` run for tens of thousands of steps, bf16's 7-bit mantissa lets rounding errors pile up into significant drift. This explains why mixed precision has to be a mix rather than one-size-fits-all.
- **Arithmetic intensity is the criterion for the whole lecture**: the H100 critical point is `990 TFLOP/s ÷ 3.35 TB/s ≈ 295 FLOP/byte`. ReLU ≈ 1/4, GeLU ≈ 5, dot ≈ 1/2, matrix-vector ≈ 1, all memory-bound; only matmul's `n/3` crosses 295, when n ≳ 900. Corollary 1: **GeLU and ReLU are equally fast on a GPU**, so switching to a cheaper activation function is an ineffective optimization; corollary 2: each decode step is matrix × vector, so inference is inherently memory-bound.
- **`MFU = min(1, algorithm intensity / hardware intensity)`** - this is the roofline. So pushing MFU from 0.5 to 0.7 is not done by moving to a more powerful card (that only shifts the critical line to the right: H100 ~295 → B200 ~600), but by reducing the share of element-wise operators.
- **Two memory tricks, each trading a different resource**: gradient accumulation trades time for batch size; activation checkpointing trades compute for GPU memory, with `K=√L` as the sweet spot (activations `O(√L)`, total recomputation still `O(L)`, about +33% time). The lecture notes correct a common misconception: **DDP by default triggers an all-reduce on every `backward()`, so accumulation does not automatically lower the communication frequency**; you have to wrap it explicitly in `model.no_sync()`.
- Einops (einsum / reduce / rearrange) is positioned as a bug-prevention measure that **lets dimension semantics act as a type system**, with performance equivalent to native PyTorch (pure syntactic sugar). There is also the NVIDIA spec sheet trap: the nominal FLOP/s is the with-sparsity figure and has to be divided by 2 to get dense (H100 = 1979/2 = 990 TFLOP/s).

## Involves

- Entities: [[Stanford University]] · [[PyTorch]] · [[NVIDIA]] · [[HBM]] · [[Tensor Cores]] · [[NumPy]]
- Concepts: [[FLOPs]] · [[Mixed Precision Training]] · [[Gradient Accumulation]] · [[ZeRO Optimization]] · [[Numerical Stability]] · [[Autograd]] · [[Scaling Laws]] · [[Tensor Broadcasting]] · [[GEMM]]
- [[Activation Checkpointing]]
- [[Arithmetic Intensity]]
- [[Percy Liang]]
- [[Data Parallelism]]

## Related sources

- The memory-bound conclusion planted in this lecture pays off on the inference side: [[CS336 L10 - Inference Optimization and KV Cache]]
- The GPU memory accounting of this lecture, made distributed: [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]] (ZeRO / FSDP / 5D parallelism)
- Previous lecture in the same course: [[CS336 L01 - Course Overview and Tokenization]]
- Distributed expansion of this lecture's GPU memory accounting: [[CS336 L07 - Intro to Parallelism and Collective Communication]] · [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]]
- The scaling law fitting used at the opening of this lecture as methodological evidence: [[CS336 L09 - Scaling Laws Basics]]

> For all derivations, trace code and 20+ thought questions, see the original at `source_path`.
