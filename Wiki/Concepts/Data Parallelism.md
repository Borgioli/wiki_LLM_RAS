---
type: concept
aliases: [Data Parallelism, DP, DDP, Distributed Data Parallel]
domains: [LLM & Deep Learning]
tags: [concept, systems, distributed-training, parallelism, collective]
updated: 2026-08-03
sources: 4
---
**Data Parallelism (DP)** splits the batch across W ranks; each rank holds a **full replica of the parameters** and computes its own gradients, and then a single all-reduce averages the gradients. Its invariant is just one sentence: **data/loss differ across ranks, gradients are identical after all-reduce, and parameters are always identical** — so the whole system is mathematically equivalent to training on a single GPU with a batch of `W × local_batch`.

## Why it matters

- **It is the only parallelism that works by "changing one line"**: run `all_reduce(op=AVG)` on every `param.grad` after `loss.backward()` and you have DDP. All other forms of parallelism require changing the model structure or the scheduling; DP does not — which is why it has become the default starting point, and also "where the leftover GPUs end up" (the common trait that [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]] reverse-engineers from 8 frontier configurations).
- **What happens without it**: training throughput is capped by the compute of a single GPU, and scales such as `Llama 3 405B = TP8 × PP16 × DP128 = 16384 GPUs` are out of the question. But more crucially, **it alone is not enough either**, because DP runs into three hard limits: ① parameters + gradients + optimizer state are each redundantly stored W times (Adam 12 byte/param → `12NW` in total; [[CS336 L02 - PyTorch and Resource Accounting]] calculates that the upper bound on model size for plain DDP on an 80GB GPU is only `80e9/12 ≈ 6.7B`); ② once the global batch exceeds the [[Critical Batch Size]], adding workers is no longer effective; ③ **ZeRO does not split activation memory**. These three are the entire reason people are pushed toward [[Tensor Parallelism]] / [[Pipeline Parallelism]] / [[Sequence Parallelism]].
- **The communication bill is good news**: the effective all-reduce bandwidth `≈ 2 × size / duration` is **independent** of world size (the full formula contains `(W−1)/W`, meaning that the larger W is, the closer utilization gets to 100%). This is an achievement of NCCL ring/tree, and also the physical basis for why large clusters can still do DP efficiently.


## Prerequisites

- [[Backpropagation]] → [[Critical Batch Size]] → (this concept)

[[Critical Batch Size]] is the most crucial prerequisite, yet one that is often skipped: DP scales by making the global batch larger, and beyond a certain batch size the returns diminish sharply. **Without understanding this upper limit, you will assume that "more GPUs = more speed" holds without bound.**

## Variants / Lineage

The whole lineage is obtained by **splitting apart** one and the same identity: `all_reduce ≡ reduce_scatter + all_gather`. The identity itself saves no communication at all, but splitting it exposes an intermediate state in which "each rank holds only 1/W of the data", and [[ZeRO Optimization]] exploits exactly this gap.

DDP (fully redundant) → ZeRO-1 (split optimizer states: RS gradients → step → AG parameters) → ZeRO-2 (additionally discard the gradient shards that are not needed) → ZeRO-3 / FSDP (split even the parameters, all-gather layer by layer, free immediately after computing + prefetch the next layer, so that at any moment there are at most two complete layers of parameters in GPU memory). **The total number of communication bytes in stages 1/2 is exactly the same as in DDP**, and the extra ~0.5× in stage 3 is almost completely hidden by overlapping it with computation. A clearly counterintuitive recommendation: **if ZeRO-1 fits, do not use ZeRO-3** — the memory you save has to be paid for with more communication. A real-world fingerprint: Olmo 7B gets by with pure FSDP alone.

## vs.

- **vs. [[Tensor Parallelism]]**: DP splits the batch, with full parameters on each GPU; TP splits the weight matrices, with partial parameters on each GPU. TP has to all-gather activations in every layer of the forward pass, and this **sits on the critical path and cannot be hidden** (with B=128/D=1024/L=32, about 16 MB per step: ~9 µs over NVLink is tolerable, ~320 µs over InfiniBand, and ~80 ms over Ethernet makes it outright unusable), so TP is almost always ≤8 and lives within the NVLink domain; DP's single all-reduce can overlap with backward, so it tolerates slow networks.
- **vs. [[Pipeline Parallelism]]**: PP splits layers, communication is point-to-point `send/recv` rather than a collective, the topology only needs a one-dimensional chain, and it **tolerates slow links best** (the first choice for decentralized training); the cost is a bubble of `(n_stages−1)/n_micro`. DP has no bubble but has W-fold memory redundancy — the two are exactly duals: "trading memory for communication / trading communication for memory".
- **vs. [[Gradient Accumulation]]**: both enlarge the effective batch, but accumulation trades **time** for batch size (multiple serial steps on a single GPU), whereas DP trades **devices** for batch size. There is also a common misconception to correct: by default DDP **triggers an all-reduce on every `backward()`**, so accumulation does not automatically reduce the communication frequency; you have to explicitly wrap it in `model.no_sync()`.
- **vs. Expert Parallel ([[Mixture of Experts (MoE)]])**: "5D orthogonality" has an exception here: EP splits only the experts and does not touch attention, and to avoid redundant attention computation **you still have to shard data along the EP dimension** — that is, EP and DP are not completely orthogonal.

## Related

- [[ZeRO Optimization]] · [[3D Parallelism]] · [[Collective Operations]] · [[GPU Interconnect]]
- [[Critical Batch Size]] · [[Activation Checkpointing]] · [[Mixed Precision Training]]
- [[Tensor Parallelism]] · [[Pipeline Parallelism]] · [[Sequence Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[CS336 L07 - Intro to Parallelism and Collective Communication]] — the DDP invariant, the identity, effective all-reduce bandwidth
- [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]] — DP's two hard limits and the recipe for composing parallelisms
- [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]] — what each of the three ZeRO stages splits
- [[CS336 L02 - PyTorch and Resource Accounting]] — 12 byte/param and the upper bound on model size for DDP

## Next

- [[Collective Operations]] — all of DP's communication overhead falls on all-reduce, and only by understanding it can you estimate scaling efficiency.
- [[ZeRO Optimization]] → [[Fully Sharded Data Parallel (FSDP)]] — the direct evolution of DP: having found that "storing a complete copy of the state on every GPU" is pure redundancy, they split it apart stage by stage.
