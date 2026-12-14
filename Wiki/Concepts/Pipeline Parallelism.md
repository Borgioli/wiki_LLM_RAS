---
type: concept
aliases: [Pipeline Parallelism, PP]
domains: [LLM & Deep Learning]
tags: [concept, systems, distributed-training, parallelism, bubble]
updated: 2026-08-03
sources: 5
---
**Pipeline Parallelism (PP)** partitions along the model's **depth** dimension: each rank holds several consecutive layers, data flows through all ranks from front to back like an assembly line, and ranks communicate only through point-to-point `send/recv`. It is the only one of the three basic forms of parallelism that **uses no collectives**.

## Why It Matters

**It is the form of model parallelism most tolerant of slow interconnects**. PP only passes activations at layer boundaries, and its topology needs only a one-dimensional chain. Compare with [[Tensor Parallelism]]: TP must all-gather activations at every layer in the forward pass and, dually, reduce-scatter in the backward pass, and this sits on the critical path where it cannot be hidden. With B=128/D=1024/L=32, one step moves about 16 MB: roughly 9 µs on NVLink, which is tolerable; roughly 320 µs on InfiniBand; and roughly 80 ms on Ethernet, which rules it out entirely. TP is therefore almost always locked inside the NVLink domain (≤8 GPUs), and the cross-node hop can only be handed to PP or ZeRO-3.

**What happens without it**: for a model that does not fit, the only remaining path is [[ZeRO Optimization]] / FSDP, and the data-parallel side has two hard limits: DP cannot scale further once the global batch exceeds the critical batch size, and **ZeRO does not partition activation memory**. A 175B model needs 350 GB for its bf16 parameters alone, while a single H100 has only 80 GB. So in frontier configurations PP is almost indispensable: **Llama 3 405B = TP8 × PP16 × DP128 = 16384 GPUs**; DeepSeek V3 = PP16 + EP64 with TP=1 (Gemma 2 from the TPU camp is the only counterexample that follows a "no PP at all" philosophy).

The price is the **bubble**: a naive two-GPU pipeline is only 50% efficient. The bubble ratio = `(n_stages−1) / n_micro`, which is amortized with micro-batches (4 micro-batches / 2 ranks brings it down to 20%), but micro-batches that are too small make GEMM degrade to memory-bound. **PP therefore depends heavily on large batches**, which leads to a counterintuitive corollary: doing more [[Activation Checkpointing]] (adding computation) actually improves overall throughput, because the memory saved buys a larger batch, and a larger batch pushes down the bubble fraction. It even feeds back into architecture design: the **lower bound** behind an aspect ratio ≈ 100 is PP, since too much depth means a bubble nightmare. In Tatsu's own words: *Pipeline parallel is something most people really really do not want to deal with.*

## Variants / Lineage

GPipe (Huang+ 2018, the origin of using micro-batches to amortize the bubble) → PipeDream (Narayanan+ 2019, the **1F1B** schedule) → interleaved 1F1B → **Zero-Bubble Pipelining** (Qi+ 2024, which decouples ∂L/∂h from ∂L/∂W so that weight gradients can be deferred to fill the bubbles, almost eliminating them; however, its implementation complexity is widely acknowledged to be daunting). In engineering practice, PP has been packaged as a configuration option: NeMo AutoModel makes FSDP2 / TP / EP / CP / PP "declaratively switchable, one program at any scale".

## vs.

- **vs. [[Data Parallelism]]**: DP partitions along the **batch**, with a full model on each GPU (parameters + gradients + optimizer state, each redundant W times; Adam at 12 byte/param → 12NW), and communicates via a gradient all-reduce. PP partitions along **depth**, with only one segment on each GPU, and communicates via point-to-point activations. PP comes into play only when DP hits the critical batch size and the memory wall.
- **vs. [[Tensor Parallelism]]**: TP partitions along **width** (matrix rows/columns), with frequent collective communication on the critical path → it can only live inside the NVLink domain. PP partitions along **depth**, with sparse point-to-point communication → it is used specifically to cross nodes. The two are complementary and are precisely the two orthogonal axes of [[3D Parallelism]].
- **vs. [[Sequence Parallelism]]**: SP covers the `10·s·b·h` of activations that TP cannot partition (LayerNorm / Dropout / residual). PP does not deal with activations within a single layer at all; what it solves is "the whole model does not fit".
- **vs. [[Layer Skipping]]**: both operate on the depth dimension, but PP **computes every single layer** (just on a different device), whereas layer skipping actually skips layers at inference time.
- **vs. expert parallel ([[Mixture of Experts (MoE)]])**: EP scatters computation within the batch dimension, and its communication is all-to-all. PP keeps samples intact, and its communication is chained. DeepSeek V3's PP16 + EP64 shows that the two can coexist.

## Related

- [[Data Parallelism]] · [[Tensor Parallelism]] · [[Sequence Parallelism]] · [[3D Parallelism]]
- [[ZeRO Optimization]] · [[Gradient Accumulation]] · [[Activation Checkpointing]]
- [[Collective Operations]] · [[GPU Interconnect]] · [[Mixture of Experts (MoE)]] · [[FLOPs]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[CS336 L07 - Intro to Parallelism and Collective Communication]]
- [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]]
- [[CS336 L03 - Modern Transformer Architecture Consensus]]
- [[Transformer Math 101 (Source Card)]]
- [[NeMo AutoModel × Diffusers]]
