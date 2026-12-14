---
type: concept
aliases: [FSDP, Fully Sharded Data Parallel]
domains: [LLM & Deep Learning, Interview Prep]
tags: [concept, parallelism, memory, pytorch, training]
updated: 2026-08-03
sources: 1
---
**FSDP (Fully Sharded Data Parallel)** is PyTorch's native sharded data parallelism: parameters, gradients and optimizer state are all split by rank; during the forward/backward pass the full weights are all-gathered layer by layer and discarded immediately after use.

## Why It Matters

It is the PyTorch production implementation of the third stage of [[ZeRO Optimization]], and it downgrades "does not fit in GPU memory" from an architecture problem to a configuration problem.

**Counterfactual**: without sharding, [[Data Parallelism]] requires every GPU to hold a complete copy of parameters + gradients + Adam state -- about 16 bytes/parameter under mixed precision, so a 7B model needs 112 GB, which does not fit on a single GPU, forcing you to adopt [[Tensor Parallelism]] or [[Pipeline Parallelism]], both of which require changing the model code and are tightly constrained by [[GPU Interconnect]] bandwidth. FSDP lets you train at scales far beyond single-GPU memory **without splitting the model**, at the cost of only one extra round of communication.


## Prerequisites

- [[Data Parallelism]] → [[ZeRO Optimization]] → (this concept)

[[ZeRO Optimization]] is a prerequisite that cannot be skipped: the three values of FSDP's `sharding_strategy` correspond one-to-one to the three ZeRO stages (`FULL_SHARD` = ZeRO-3, `SHARD_GRAD_OP` = ZeRO-2, `NO_SHARD` = DDP). Understand the method first and then look at the implementation; only then do these API names become self-explanatory.

## Variants / Lineage

`DDP` (full replication) → `ZeRO-1` (shard optimizer state) → `ZeRO-2` (+ shard gradients) → **`ZeRO-3` / FSDP** (+ shard parameters). The more you shard, the more memory you save and the more you communicate. FSDP's `sharding_strategy` exposes exactly this lineage: `FULL_SHARD` = ZeRO-3, `SHARD_GRAD_OP` = ZeRO-2, `NO_SHARD` = DDP.

Companion switches: `HYBRID_SHARD` (shard within a node, replicate across nodes, used to avoid slow inter-node links) · stack with [[Activation Checkpointing]] to save even more memory · `CPUOffload` moves state to host memory.

## vs.

- **vs. [[ZeRO Optimization]]**: two implementations of the same set of ideas. ZeRO is the **method** proposed by DeepSpeed; FSDP is PyTorch's **built-in implementation**. Use the former when discussing principles and the latter when discussing code.
- **vs. [[Tensor Parallelism]]**: TP splits a single matrix multiplication, must stay within an NVLink domain, and requires changing the model definition; FSDP splits **storage** rather than the computation graph, leaves the model code essentially untouched, and can span nodes. The two are often stacked in [[3D Parallelism]].
- **vs. [[Data Parallelism]]**: FSDP is a form of DP, just without full replication. The global batch semantics are exactly the same, so the [[Critical Batch Size]] constraint still applies.

## Related

- [[ZeRO Optimization]] · [[Data Parallelism]] · [[Tensor Parallelism]] · [[Pipeline Parallelism]] · [[3D Parallelism]]
- [[Collective Operations]] -- all-gather / reduce-scatter are its communication primitives
- [[Activation Checkpointing]] · [[Mixed Precision Training]] · [[PyTorch]]

## Appears in

- [[NeMo AutoModel × Diffusers]]

## Next

- [[Activation Checkpointing]] -- FSDP cannot shard activations; this is the next card to play when GPU memory is still insufficient.
- [[3D Parallelism]] -- FSDP only solves "does not fit", not "computes too slowly"; scaling across nodes relies on combining the three dimensions.
- [[Collective Operations]] -- the communication volume of all-gather / reduce-scatter determines FSDP's actual overhead relative to DDP.
