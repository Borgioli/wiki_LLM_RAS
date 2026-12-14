---
type: concept
aliases:
  - ZeRO
domains: [LLM & Deep Learning, Blog]
tags: []
updated: 2026-08-03
sources: 6
---

**ZeRO Optimization (Zero Redundancy Optimizer)** is a memory optimization framework for distributed training proposed by Microsoft DeepSpeed. By partitioning optimizer states (Stage 1), gradients (Stage 2), and model parameters (Stage 3) across different devices, it eliminates the redundant copies in data-parallel training and substantially reduces peak per-GPU memory without sacrificing compute efficiency.

## Why It Matters

When training a [[Large Language Model]] with hundreds of billions of parameters, the memory of a single GPU (even an [[NVIDIA]] A100 80GB) is far from enough to hold the full model state (parameters + gradients + Adam optimizer states come to about 16× the number of parameters in bytes). ZeRO allows data parallelism to scale to very large models, and combining it with [[Mixed Precision Training]] compresses memory further. The ZeRO-Infinity variant can also offload partitions to CPU memory or NVMe, breaking past the physical limit of GPU memory.


## Prerequisites

- [[Data Parallelism]] → [[Mixed Precision Training]] → (this concept)

You must first be able to work out that "parameters + gradients + Adam states ≈ 16 bytes/parameter" before the three stages of ZeRO make sense: they are exactly **a level-by-level split along the three items of this tally**. [[Mixed Precision Training]] supplies precisely the number of bytes for each item in the tally.

## Variants/Lineage

- **ZeRO Stage 1**: partitions only the optimizer states (Adam first and second moments); 4× memory reduction, low communication overhead.
- **ZeRO Stage 2**: partitions optimizer states + gradients; 8× memory reduction, the most commonly used balance point.
- **ZeRO Stage 3**: partitions all states (including parameters); memory decreases linearly with the number of devices, but communication overhead is the highest.
- **ZeRO-Offload**: uses CPU memory to offload optimizer states/gradients, making it possible to train large models on a single GPU.
- **ZeRO-Infinity**: extends the offload target to NVMe, with theoretically no memory ceiling.
- **FSDP (PyTorch)**: PyTorch's native equivalent implementation of ZeRO Stage 3 (Fully Sharded Data Parallel), currently the mainstream alternative in the PyTorch ecosystem.

## vs.

- **vs. Tensor Parallelism**: ZeRO partitions states along the data-parallel dimension, whereas tensor parallelism splits weight matrices inside the model; very large-scale training usually combines the two (3D parallelism).
- **vs. Pipeline Parallelism**: pipeline parallelism assigns model layers to different devices, whereas ZeRO partitions optimizer states/gradients/parameters; the two can likewise be stacked.
- **vs. [[Mixed Precision Training]]**: ZeRO reduces redundant copies, while mixed precision lowers the number of bytes per parameter; the two are orthogonal and complementary.

## Related

- [[Mixed Precision Training]]
- [[Large Language Model]]
- [[Scaling Laws]]
- [[FLOPs]]
- [[NVIDIA]]
- [[Flash Attention]]
- [[GRPO]]
- [[Post-Training]]
- [[Numerical Stability]]
- [[Activation Checkpointing]]
- [[Collective Operations]]
- [[DeepSeek-V3]]
- [[GPU Interconnect]]
- [[Hugging Face]]
- [[Sequence Parallelism]]
- [[Tensor Parallelism]]
- [[Data Parallelism]]
- [[Pipeline Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[Transformer Math 101 (Source Card)]]

## Next

- [[Fully Sharded Data Parallel (FSDP)]] -- PyTorch's native implementation of the same idea; use ZeRO when discussing principles, FSDP when writing code.
- [[Collective Operations]] -- ZeRO replaces DP's all-reduce with reduce-scatter + all-gather, and you need this to calculate how the communication volume changes.
- [[Activation Checkpointing]] -- ZeRO cannot partition activations; this is the next card to play when memory is still insufficient.
