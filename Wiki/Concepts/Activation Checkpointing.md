---
type: concept
aliases: [Activation Recomputation, Activation Checkpointing, Gradient Checkpointing]
domains: [LLM & Deep Learning]
tags: [concept, memory-optimization, systems, training, pytorch]
updated: 2026-08-03
sources: 1
---
**Activation Checkpointing (also known as gradient checkpointing / activation recomputation)** means **trading compute for GPU memory**: the forward pass saves only the activations of a few "checkpoint layers" and throws away all the rest; when the backward pass reaches a given layer, its activations are recomputed by running forward again from the nearest checkpoint. In essence it is a store vs. recompute trade-off. In PyTorch it is a single line: `torch.utils.checkpoint.checkpoint(layer, x)`.

## Why it matters

Standard training has to keep the activations of **every layer** until the backward pass uses them, so activation memory ≈ `B · D · L`. At the 70B scale, activations consume even more GPU memory than parameters do: the true peak of training memory lies not in the parameter column but in the activations at the end of the forward pass and the start of the backward pass.

**What happens without it**: it is not that the model "trains slowly"; it **simply does not fit**. Once you reach the scale where the GPU cannot hold the whole training job, you have only two trump cards, gradient accumulation and activation checkpointing, and almost any 1B+ training run has both switches on at the same time. Paying 33% time overhead to turn "a model into a trainable one" is absolutely a worthwhile deal. **A counterintuitive corollary**: under multi-dimensional parallelism, doing more recomputation (increasing the amount of computation) actually **improves overall throughput**, because the saved memory is exchanged for a larger batch, and the larger batch in turn lowers the pipeline bubble fraction; the selective recomputation of [[Flash Attention]] is even nearly free, since the attention forward pass is memory-bound to begin with.


## Prerequisites

- [[Backpropagation]] → [[ZeRO Optimization]] → (this concept)

[[Backpropagation]] is a hard prerequisite: without knowing that the backward pass needs the activations of every forward layer, there is no way to understand the bargain of "don't store, recompute when needed". [[ZeRO Optimization]] marks out the boundary: **ZeRO partitions parameters/gradients/optimizer states, but does not partition activations**, and the reason this page exists is precisely that piece of GPU memory it cannot reach.

## Where `K = √L` comes from

Suppose there are L layers and one is saved every K layers:

| Strategy | Activation memory | Recomputation overhead |
|---|---|---|
| Save every layer (K=1) | O(L) | 0 |
| Save none (K=L) | O(1) | O(L²) |
| **Save one every √L layers** | **O(√L)** | **O(L)** |

This is the classic square-root trade-off: the lowest total cost is found where two cost curves running in opposite directions intersect. ⚠️ An easy mistake: the spoken phrasing in class, "compute overhead is also √L", refers to **having to recompute √L layers within a single segment of the backward pass**; over the whole step, the total amount of recomputation is still on the order of O(L) (each layer is recomputed once during the backward pass), i.e. about **+1× forward, ~33% time**.

## vs.

- **vs. [[Gradient Accumulation]]**: both are among the "two life-saving tricks" of CS336 L02, but they exchange different resources: accumulation trades **time** for batch size (accumulating micro-batch gradients without zeroing them), while checkpointing trades **compute** for activation memory. The criteria for choosing also differ: use the former when the desired batch size does not fit in a single step; use the latter only when **the activations of a single step still do not fit even though the batch size is already very small**. In practice the two are often enabled together.
- **vs. [[Sequence Parallelism]] / [[Tensor Parallelism]]**: a parallelism strategy **splits activations off to other GPUs** (trading communication for memory), whereas checkpointing **does not store them on this GPU** (trading compute for memory). Memory / compute / communication are interchangeable among the three, and the hardware decides which edge is cheap.
- **vs. [[ZeRO Optimization]]**: what ZeRO partitions is static memory such as parameters / gradients / optimizer state, and it **does not partition activations**, which is exactly why checkpointing and SP exist.
- **vs. [[Flash Attention]]**: Flash Attention also does recomputation internally, but at the same time it avoids materializing the n×n matrix, making it a customized version specific to attention; this entry is the general layer-level mechanism.

> **An open pitfall**: in [[Mixture of Experts (MoE)]], each token activates only a subset of experts, so how do you reproduce **exactly the same** expert routing when recomputing the forward pass? Router randomness, dropless implementations and capacity limits all make the premise "recomputation = original forward" nontrivial. CS336 L02 leaves it as a question to think about.

## Related

- [[Gradient Accumulation]]: the other trick it is paired with
- [[Sequence Parallelism]] · [[Tensor Parallelism]] · [[3D Parallelism]]: the other edges on the same memory/compute/communication triangle
- [[ZeRO Optimization]]: it cannot manage activations; [[Flash Attention]]: a special case of selective recomputation
- [[FLOPs]] · [[Arithmetic Intensity]]: the units in which the 33% overhead is priced
- [[Data Parallelism]]
- [[Pipeline Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[CS336 L02 - PyTorch and Resource Accounting]]

## Next

- [[Gradient Accumulation]]: the other life-saving switch, almost always on at the same time in 1B+ training; but it exchanges a different resource (time vs. compute).
- [[Sequence Parallelism]]: a third route, splitting activations off to other GPUs (communication for memory), alongside this page's "don't store on this GPU" (compute for memory).
- [[Flash Attention]]: a customized version of recomputation specific to attention, and nearly free (the attention forward pass is memory-bound to begin with).
