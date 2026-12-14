---
type: concept
aliases: [Tensor Parallelism, TP, Model Parallelism]
domains: [LLM & Deep Learning]
tags: [concept, distributed-training, parallelism, systems, scaling]
updated: 2026-08-03
sources: 3
---

**Tensor Parallelism (TP)** is a form of parallelism that splits **a single weight matrix** across multiple GPUs, has all cards process **the same batch of data** with each computing one slice, and then uses one collective to combine them into a result fully equivalent to that of a single card. Core assumption: all GPUs must receive the same input $X$ and the same upstream gradient.

## Why It Matters

It answers a question that [[ZeRO Optimization]] cannot: once the global batch size has hit its ceiling (for example, you are already running data parallel on over a thousand cards), **adding more DP no longer speeds things up**, and the only way out is to **switch axes -- split the model instead**. TP divides all three budgets (parameters, gradients, and optimizer state) by the TP degree, and because all cards consume the same data, it **does not raise the global batch size**.

**Counterfactual**: without TP, a 1T-parameter model (bf16 parameters + fp32 gradients + fp32 Adam state ≈ 14 bytes/parameter ≈ 14 TB, nearly 200 times more than a single 80GB card holds) would have to rely on ZeRO-3/FSDP alone -- and although ZeRO-3 also splits parameters, it must AllGather the **complete layer** one layer at a time before computing, so a single layer still has to fit; moreover, it scales by increasing the degree of data parallelism, which pushes the global batch size ever higher until convergence suffers. TP is the only dimension that can keep reducing per-card memory **without touching the batch size**.


## Prerequisites

- [[Transformer]] → [[Collective Operations]] → [[GPU Interconnect]] → (this concept)

[[GPU Interconnect]] must come first: TP performs an all-reduce at every layer, so it **can practically only be used within an NVLink domain**. Without understanding the order-of-magnitude differences in interconnect bandwidth, one cannot understand the hard constraint of "why TP usually does not cross nodes" -- and this constraint determines how the whole of 3D parallelism is partitioned.

## The Correctness Criterion for TP (the Most Practical One)

To tell whether a split is right, do not rely on memory; ask an operational question: **"With this split, can each GPU compute exactly the same activations as without TP?"**

- Splitting along `head_dim` → when softmax computes $QK^\top$, it sees a reduced hidden_dim, **the normalization denominator is computed wrong**, not equivalent, incorrect;
- Splitting along `num_heads` → the heads are completely independent of one another, each card computes several complete heads, and the concatenated outputs are strictly identical to those of a single card, correct.

This criterion is general -- when introducing new architectures such as [[Multi-head Latent Attention (MLA)]] / [[Grouped-Query Attention (GQA)]], it can still be used to debug the TP implementation (the lecturer explicitly mentioned that TP under MLA is quite troublesome). The standard split on the MLP side is A split along columns (column-parallel) and B split along rows (row-parallel); GeLU falls inside the TP region and needs no extra communication, with one AllReduce each in forward and backward.

## Costs and Extensions

- **Communication is on the critical path**: one AllReduce for each attention block and each MLP block, which cannot be overlapped with computation. In practice it is therefore advised to confine TP to the NVLink domain, with TP degree ≤ 8 -- this is a **recommendation rather than a hard constraint** (within a TPU pod it can go up to 32).
- **Parameters outside the TP region drift**: LayerNorm and the like are not in the TP region; in theory they should be identical across cards, but floating-point errors accumulate, so an AllReduce on their gradients is needed.
- **[[Sequence Parallelism]] is a patch that is almost free gain**: replace the AllReduce at the TP exit with ReduceScatter and the one at the entry with AllGather (based on the identity `AllReduce = ReduceScatter + AllGather`, **the total number of bytes communicated is unchanged**), and the activations outside the TP region shrink from `[s,b,h]` to `[s/TP,b,h]`; and because the backward of AllGather is ReduceScatter, the LayerNorm gradient synchronization above is **done automatically**, with no manual patching.

## vs.

- **vs. Data Parallelism / [[ZeRO Optimization]]**: DP splits the data, TP splits the model. ZeRO is a memory optimization for DP (splitting optimizer state → gradients → parameters) that restores the complete layer at **every step**; TP never restores the complete layer, but has each card only ever hold a shard. The two are orthogonal and can be stacked.
- **vs. Pipeline Parallelism**: PP splits by **layer**, with little communication (only inter-layer activations are passed) but has bubbles and raises the global batch size; TP splits by **tensors within a layer**, with no bubbles but heavy communication. So PP can cross nodes, while TP usually cannot.
- **vs. Context Parallelism / Expert Parallelism of [[Mixture of Experts (MoE)]]**: these two are "only if you need it" -- CP if and only if there is long context, EP if and only if it is MoE. TP, by contrast, is the general-purpose second dimension. Note that there is one exception to 5D orthogonality: EP splits only the experts and does not touch attention, so it is not fully orthogonal to DP.
- **One invariant**: all forms of parallelism are mathematically equivalent to single-card training. **Once the loss curve deviates, the implementation has a bug**; it is not an inherent cost of parallelism.

## Related

- [[3D Parallelism]] · [[Sequence Parallelism]] · [[ZeRO Optimization]] -- the same 5D puzzle
- [[Collective Operations]] · [[GPU Interconnect]] -- the communication foundation of TP (AllReduce / NVLink)
- [[Multi-head Latent Attention (MLA)]] · [[Grouped-Query Attention (GQA)]] -- where the criterion proves its worth in practice
- [[Mixture of Experts (MoE)]] · [[TPU]] · [[Transformer]] · [[Layer Normalization]]
- [[Data Parallelism]]
- [[Pipeline Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]]

## Next

- [[Sequence Parallelism]] -- the complement to TP: the LayerNorm / dropout activations that TP cannot split are split by it along the sequence dimension.
- [[3D Parallelism]] -- TP is just one of the three dimensions; see how it combines with DP / PP into an actual cluster topology.
