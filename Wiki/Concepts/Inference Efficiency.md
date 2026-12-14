---
type: concept
aliases:
  - Inference Efficiency
  - Inference Optimization
domains:
  - LLM & Deep Learning
  - Robotics
tags: []
updated: 2026-10-25
sources: 14
---

**Inference Efficiency** refers to reducing the compute / GPU memory / latency cost of a single inference on an **already trained** model (within an acceptable quality loss). Its focus differs from that of *training efficiency*: training optimization targets throughput and convergence, whereas inference optimization targets the latency, throughput and peak memory of every call after deployment.

## Why It Matters

Inference cost determines whether a model can actually be used: [[Large Language Model]] serving is constrained by throughput / per-token latency, and robot policies are constrained by the **real-time control frequency** (an action must be computed within `1/f_ctrl`). An inference is either **compute-bound** (the [[FLOPs]] cannot be finished in time) or **memory-bound** ([[HBM]] bandwidth / KV memory cannot keep up), and the optimization techniques split along this line.

**Counterfactual**: without inference efficiency, large models would remain offline demos. A diffusion world model that pays the full denoising schedule at every step cannot enter a real-time control loop, and an LLM that recomputes its history for every token cannot be served online. This is the root of "**Dream Less, Act More**" in [[World Action Model (WAM)]]: rendering an entire pixel-level future is a latency killer, so the strong WAMs all "generate less and truncate early".

## Prerequisites

[[FLOPs]] · [[HBM]] → (Inference Efficiency)

— First be able to tell whether an inference is bottlenecked by compute ([[FLOPs]]) or by memory bandwidth ([[HBM]]) (i.e. the compute-bound vs memory-bound / roofline view); only then do you know which end to optimize. This is the triage starting point for all inference optimization techniques.

## Variants / Lineage

- **Kernel / operator level**: [[Flash Attention]] (IO-aware attention that saves GPU memory reads and writes).
- **Cache reuse**: [[KV Cache]] (caches historical K/V during autoregressive decoding to avoid recomputation) — the most important memory lever in LLM inference.
- **Quantization / distillation / sparsity**: low-bit weights, knowledge distillation, MoE sparse activation, speculative decoding (all trade quality for speed; no standalone pages in the vault yet).
- **Distributed deployment**: [[3D Parallelism]] splits a large model across multiple GPUs to make it fit / run faster.
- **Amortization on the robotics side**: [[Action Chunking]] (one forward pass outputs a segment of actions, amortizing the backbone cost), light substrate / early truncation (the chunked closed-loop deployment mechanism of [[World Action Model (WAM)]]).

## vs.

- **vs. training efficiency**: training optimizes convergence speed / compute utilization (e.g. mixed precision, [[3D Parallelism]]); inference efficiency optimizes the latency / GPU memory of every call after deployment, under harder constraints (real-time / SLA).
- **vs. model compression**: compression (quantization / pruning / distillation) is a *subset of the means* for achieving inference efficiency; inference efficiency also includes system-level optimizations such as caching, batching and deployment scheduling.
- **vs. "accuracy-at-budget" evaluation**: the latter is an *evaluation protocol* that reports success rate / latency / memory / sustainable horizon on a single axis (as called for by [[World Action Models - A Survey]]); inference efficiency is the *object* it measures.

## Related

- [[FLOPs]]
- [[HBM]]
- [[Flash Attention]]
- [[KV Cache]]
- [[3D Parallelism]]
- [[Action Chunking]]
- [[World Action Model (WAM)]]
- [[Diffusion Transformer (DiT)]]
- [[Latent Video Diffusion]]
- [[Arithmetic Intensity]]
- [[Dan Fu]]
- [[DeepSeek]]
- [[Grouped-Query Attention (GQA)]]
- [[Kernel Fusion]]
- [[Linear Attention]]
- [[Mamba]]
- [[Multi-head Latent Attention (MLA)]]
- [[PagedAttention]]
- [[Quantization]]
- [[Sliding Window Attention (SWA)]]
- [[Speculative Decoding]]
- [[State Space Model (SSM)]]
- [[TPU]]
- [[vLLM]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Layer Skipping]]
- [[Real-Time Chunking (RTC)]]
- [[Token Pruning]]

## Appears in

- [[World Action Models - A Survey]] ("Dream Less, Act More", i.e. the fidelity–latency trade-off; calls for accuracy-at-budget evaluation)
- [[Geometric Action Model (GAM)]] (6.9ms single-step feed-forward, high-frequency closed loop — empirical evidence that a light substrate buys real-time performance)
- [[VPP2]] — ⭐ a counterintuitive instance of "Dream Less, Act More": **it does not generate less of the future**, but instead compresses the multi-step sampling of an 8-second future into a single step ⟹ 0.22 s/chunk (≈4.5 Hz); together with the 6.9 ms / 145 Hz of [[Geometric Action Model (GAM)]], it forms the two ends of this trade-off
- [[CW-WAM]] — a third approach: **not chasing latency**; a slow query of 0.5–0.6 s only provides a 1.6 s motion–wrench reference, and in between, contact is maintained by 20 Hz admittance + C² bridging + 1 kHz impedance; contrast with the single-step distillation of [[VPP2]]

## Next

- [[KV Cache]] — the dominant memory lever in LLM inference, and the most concrete entry point for understanding "how to optimize memory-bound inference".
