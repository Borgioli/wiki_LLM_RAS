---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_07_parallelism_1_claude]]"
authors: Percy Liang
venue: Stanford CS336 (Language Modeling from Scratch)
date: 2026
tags: [course, systems, distributed-training, parallelism, collective]
updated: 2026-08-03
---

## TL;DR

This is the turning-point lecture where the CS336 systems unit moves from "making one GPU run fast" to "making a pile of GPUs run fast together". The core argument is that this is not a change of subject but a **change of scale**: within a single card, fusion/tiling tries to avoid HBM↔SM transfers; across multiple cards, what you try to avoid are NVLink/InfiniBand/Ethernet transfers. It is the same contradiction of "compute is always far from data", just with a different layer of pipes. This lecture only lays the foundation (the communication bandwidth ladder, the eight collectives, and the three ways of splitting: DP/TP/PP), but that foundation determines why the tricks in the next lecture, such as ZeRO/FSDP, work at all.

## Key Contributions / Claims

- **The bandwidth ladder is the physical premise of all parallelism strategies**: HBM ~8 TB/s (B200) → NVLink 5 ~1.8 TB/s → InfiniBand ~50 GB/s → old-style Ethernet ~200 MB/s. Within a node it is about 4× slower than HBM, and across nodes about 36× slower again. Each level is not a gentle slope but a **cliff**, and it determines "which kind of parallelism can be used at which level".
- **The order of magnitude of the cost**: on 1024 H100s, choosing the wrong form of parallelism can drag MFU from 50% down to 5%, equivalent to ten times the electricity, money and time. So "knowing how to do the communication accounting" must come before any technique.
- **The identity all-reduce ≡ reduce-scatter + all-gather** is the most important sentence of the whole lecture. It saves no communication by itself, but splitting it apart exposes an intermediate state (each rank holds only 1/W of the data), and **[[ZeRO Optimization]] / FSDP slip precisely into this gap** to cut the optimizer step down to 1/W as well. With a monolithic all-reduce you are locked out.
- **The effective bandwidth of all-reduce ≈ `2 × size / duration`, independent of world size** (the full formula is `size × 2 × (W-1) / (W × duration)`). This is the achievement of NCCL's ring/tree algorithms, and also the physical basis for large clusters still being able to train efficiently; `(W-1)/W` also means that **the larger W is, the closer communication utilization gets to 100%**. The class measured an effective per-rank bandwidth of about 400 GB/s on an NVLink cluster, far below the nominal 1.8 TB/s, so napkin math should use measured values.
- **The elegance of DDP is that it takes only one extra line**: after `loss.backward()`, do `all_reduce(op=AVG)` on every `param.grad`, and it is mathematically equivalent to "training on a single card with a large batch of W×local_batch". The invariant is: data/loss differ between ranks, gradients are identical after all-reduce, and parameters are always identical. The cost is that parameters + gradients + optimizer state are each stored W times redundantly (Adam 12 byte/param → 12NW in total).
- **That TP is confined within a node is something you calculate, not a mere convention**: column-split TP requires an all-gather of activations at every layer in the forward pass and, dually, a reduce-scatter in the backward pass, and these sit on the critical path where they cannot be hidden. With B=128/D=1024/L=32, one step is about 16 MB: about 9 µs on NVLink is tolerable, InfiniBand is about 320 µs, and Ethernet at about 80 ms is a complete write-off. NVL72 (8 cards/tray × 9 trays = 72 cards in the same NVLink domain) pushes this boundary out by 9×, a hardware enabler for the algorithm.
- **The communication in PP is point-to-point (send/recv) rather than collective**, and the topology only needs to be a one-dimensional chain, so it is the most tolerant of slow connections (the first choice for decentralized training); the price is the bubble. A naive two-card pipeline is only 50% efficient, and micro-batches thin out the bubble (4 micro-batches/2 ranks brings it down to 20%), but micro-batches that are too small make GEMM degrade into being memory-bound.
- **all-to-all is specific to MoE**: it is essentially a matrix transpose, done once each for dispatch (routing tokens to the rank where the expert lives) and combine; a hot expert causes a straggler, and the latency of a collective is determined by the slowest rank. This is the real motivation, at the communication level, for the MoE load-balancing loss. (Another iron rule of practice: benchmarks must use both `torch.cuda.synchronize()` + `dist.barrier()` for synchronization; if either one is missing, you will not measure the true elapsed time.)
- **It all converges into a triangle**: memory / compute / communication can be traded for one another. Activation checkpointing trades compute for memory, ZeRO/FSDP trades communication for memory, and DDP trades memory for communication. The hardware decides which edge is cheap. There is also a ceiling: once the global batch exceeds the critical batch size (McCandlish+ 2018), DP cannot scale any further, so TP/PP are therefore **unavoidable**.

## Involves

- Entities: [[Stanford University]] · [[NVIDIA]] · [[PyTorch]] · [[Meta AI]] · [[LLaMA]]
- Concepts: [[ZeRO Optimization]] · [[3D Parallelism]] · [[HBM]] · [[CUDA]] · [[GEMM]] · [[FLOPs]] · [[Mixed Precision Training]] · [[Transformer]]
- [[Collective Operations]]
- [[GPU Interconnect]]
- [[Mixture of Experts (MoE)]]
- [[Data Parallelism]]
- [[Pipeline Parallelism]]

## Related sources

- Direct sequel (the hook this lecture explicitly leaves): [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]] (ZeRO 1/2/3 + FSDP in practice, sequence / expert parallel, 3D–5D composition)
- Memory accounting prerequisite: [[CS336 L02 - PyTorch and Resource Accounting]] (Adam 12 byte/param, activation checkpointing)
- Single-card prerequisites: CS336 L05 (GPU/TPU), CS336 L06 (Triton kernel). This lecture repeatedly likens a fused kernel to a "collective inside a single card"
- Same topic in another course: [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]]
- Post-training unit of the same course: [[CS336 L15 - Mid-training and Post-training]]

> For details, see the original: `source_path`.
