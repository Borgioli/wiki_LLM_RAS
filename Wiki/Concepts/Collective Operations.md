---
type: concept
aliases: [Collective Communication, Collective Communication Primitives, Collectives]
domains: [LLM & Deep Learning]
tags: [concept, distributed-training, communication, nccl, parallelism]
updated: 2026-08-03
sources: 2
---
**Collective Operations** are a set of coordinated communication primitives across `world_size` ranks: the eight-piece set of broadcast / scatter / gather / reduce / all-gather / reduce-scatter / all-reduce / all-to-all. Their design philosophy is **not to manage point-to-point, only to describe global communication patterns**; this machinery was not invented for LLMs, it has existed since the MPI era (1980s).

## Why It Matters

In multi-GPU training, every parallelism strategy is a question of "which collectives are used, and how many bytes are moved". On 1024 H100s, choosing the wrong form of parallelism can drag MFU from 50% down to 5%, which is **equivalent to ten times the electricity, money and time**. So "knowing how to account for communication costs" must come before any technique.

**What happens without it**: the most critical loss is not the missing API, but the missing identity:

```
all-reduce(x) ≡ reduce-scatter(x) → all-gather(·)
```

It does not by itself save a single byte, but splitting it apart exposes an intermediate state: **each rank holds only 1/W of the data**. [[ZeRO Optimization]] / FSDP slip into exactly this gap and cut the optimizer step into 1/W as well. In Percy's words, "if you only use a monolithic operation like all-reduce, you are locked in". Without this decomposition, the 12N·W bytes of redundancy in DDP cannot be eliminated, and today's large-model training would simply be infeasible in terms of GPU memory.

The naming rules are also knowledge rather than a memorization burden: `Reduce` = perform an associative+commutative operation; `Gather` = collect many into one (can be viewed as a reduce whose reduction operator is replaced by concatenate); the `All-` prefix = the destination is all ranks. With these rules, you can guess the meaning of any unfamiliar collective name.


## Prerequisites

- [[Data Parallelism]] → [[GPU Interconnect]] → (this concept)

[[GPU Interconnect]] must come first: the cost of the same all-reduce differs by three orders of magnitude between NVLink and Ethernet, and discussing collectives apart from the hardware hierarchy is merely memorizing APIs. [[Data Parallelism]] provides the first real use case: first see what all-reduce does in gradient synchronization, then see that it can be split apart.

## Key Quantitative Facts

- **The effective bandwidth of all-reduce ≈ `2 × size / duration`, independent of world size** (full formula `size×2×(W−1)/(W×duration)`). This is an achievement of NCCL's ring/tree algorithms, and also the physical basis for why large clusters can still train efficiently.
- `(W−1)/W` also means that **the larger W is, the closer communication utilization gets to 100%**: 2 GPUs waste 50%, 64 GPUs waste only 1.5%.
- reduce-scatter and all-gather are each "half an all-reduce" (without the ×2), and the effective bandwidth of the three is approximately the same. So **splitting all-reduce apart is not slower**; it merely provides an opportunity to insert computation.
- In the lecture, the measured per-rank effective bandwidth on an NVLink cluster was about **400 GB/s**, far below the nominal 1.8 TB/s; napkin math should use measured values (see [[GPU Interconnect]]). Benchmarks must use double synchronization with `torch.cuda.synchronize()` + `dist.barrier()`.

## vs.

- **vs. point-to-point (send/recv)**: pipeline parallel uses p2p, and its topology only needs a one-dimensional chain, so it tolerates slow links best (the first choice for decentralized training); collectives require the whole group to participate, and **overall latency is determined by the slowest rank**. This is exactly why a single hot expert in MoE can drag down an entire training step (the real motivation, at the communication level, for the load-balancing loss in [[Mixture of Experts (MoE)]]).
- **vs. single-GPU [[Kernel Fusion]] / tiling**: the same tension of "compute is always far from data", with a different layer of pipe: on a single GPU you avoid HBM↔SM, on multiple GPUs you avoid NVLink/InfiniBand. A fused kernel can be thought of as "a collective inside one GPU" (see [[Arithmetic Intensity]]).
- **vs. all-to-all**: the only one of the eight that is essentially a **matrix transpose**, used exclusively by MoE (once each for dispatch + combine); none of the other seven changes the semantic layout of the data.

## Related

- [[ZeRO Optimization]]: the only user of the "intermediate gap" in the identity
- [[3D Parallelism]] · [[Tensor Parallelism]] · [[Sequence Parallelism]]: the respective communication patterns of the three ways of splitting
- [[GPU Interconnect]]: the bandwidth hierarchy determines which kind of parallelism can be used at which level
- [[Mixture of Experts (MoE)]] · [[Critical Batch Size]]: all-to-all and the scaling ceiling of DP
- [[PyTorch]] · [[NVIDIA]] · [[HBM]]
- [[Data Parallelism]]
- [[Pipeline Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[CS336 L07 - Intro to Parallelism and Collective Communication]]

## Next

- [[ZeRO Optimization]]: the direct payoff of the identity `all-reduce ≡ reduce-scatter → all-gather`: splitting it apart exposes the intermediate state in which "each rank holds only 1/W", and ZeRO/FSDP slip into exactly this gap.
- [[Mixture of Experts (MoE)]]: the only user of all-to-all, and also where the property that "overall latency is determined by the slowest rank" hurts most (a single hot expert drags down the entire step).
- [[Arithmetic Intensity]]: the same tension of "compute is always far from data", with a different layer of pipe: on a single GPU you avoid HBM↔SM, on multiple GPUs you avoid NVLink/InfiniBand.
