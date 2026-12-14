---
type: concept
aliases:
  - FLOPs
domains: [LLM & Deep Learning, Blog]
tags: []
updated: 2026-08-03
sources: 10
---

**FLOPs (Floating-Point Operations)** is the abbreviation for the number of floating-point operations, the basic unit for measuring the computational cost of neural network training and inference. The total compute for training a [[Large Language Model]] with P parameters on D tokens is approximately C ≈ 6PD FLOPs (the Chinchilla estimate by Hoffmann et al.; the factor 6 comes from 2PD forward + 4PD backward).

## Why It Matters

FLOPs are the core variable in [[Scaling Laws]] research: they unify "number of parameters" and "amount of data" into a single comparable computational currency, giving performance comparisons across models and institutions a common coordinate. The peak FLOPs of [[NVIDIA]] GPUs (e.g., 312 TFLOPS BF16 for the A100) are a core metric for AI infrastructure investment, and [[Jensen Huang]] frequently uses FLOPs in interviews to quantify the growth in demand for AI compute. In engineering practice, FLOPs are also used to estimate the efficiency gains of [[Mixed Precision Training]] and [[Flash Attention]] (MFU, Model FLOPs Utilization).


## Prerequisites

- [[Transformer]] → [[Large Language Model]] → (this concept)

As long as you know that a model has two knobs, "parameters × data", you can understand $C \approx 6PD$. **It is the entry point to this systems thread and requires almost no prerequisites** -- but it is also only the entry point: FLOPs alone cannot predict runtime; for that you have to wait for [[Arithmetic Intensity]].

## Variants / Lineage

- **Training FLOPs (C ≈ 6PD)**: includes the forward pass (≈2PD) and the backward pass (≈4PD); this is the total compute budget in [[Scaling Laws]].
- **Inference FLOPs (≈2PD_tokens)**: the compute for a single forward inference pass, directly related to the cost of [[Test-Time Compute]].
- **FLOP/s vs FLOPs**: FLOP/s is a rate (floating-point operations per second), while FLOPs is a total amount; GPU spec sheets state FLOP/s, and training budgets state FLOPs.
- **MFU (Model FLOPs Utilization)**: the ratio of actual useful FLOPs to peak FLOP/s, a composite metric of training system efficiency; [[Flash Attention]] significantly improved MFU.
- **PetaFLOP/s-day**: a commonly used unit of training scale (1 PF·day ≈ 8.64×10^{19} FLOPs), convenient for comparing different cluster configurations.

## vs.

- **vs. Parameters**: the parameter count reflects model storage cost, while FLOPs reflect computational cost; the two are related but not equivalent (MoE models have many parameters but few activated FLOPs).
- **vs. Memory**: the memory limit is determined by the parameter count and data type, while the FLOPs limit is determined by computation; [[ZeRO Optimization]] addresses the memory problem, and high MFU addresses the FLOPs utilization problem.
- **vs. Latency**: FLOPs are a static measure of the amount of computation, whereas latency is also affected by factors such as memory bandwidth, degree of parallelism, and scheduling.

## Related

- [[Inference Efficiency]]
- [[Scaling Laws]]
- [[Large Language Model]]
- [[Mixed Precision Training]]
- [[ZeRO Optimization]]
- [[Flash Attention]]
- [[Test-Time Compute]]
- [[NVIDIA]]
- [[Jensen Huang]]
- [[Process Reward Model]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[nanoGPT]]
- [[GPT-2]]
- [[Activation Checkpointing]]
- [[Arithmetic Intensity]]
- [[Critical Batch Size]]
- [[Data Deduplication]]
- [[Gated Linear Unit (GLU)]]
- [[Kernel Fusion]]
- [[TPU]]
- [[The Bitter Lesson]]
- [[Tokenization]]
- [[Pipeline Parallelism]]

## Appears in

- [[Transformer Math 101 (Source Card)]]

## Next

- [[Arithmetic Intensity]] -- **read it immediately after this one, otherwise FLOPs will mislead you**. FLOPs count "how much work has to be done", while intensity counts "how much work can be amortized over each byte moved"; [[Layer Normalization]] accounts for only 0.17% of FLOPs yet eats up 25% of wall-clock time, a contradiction that only intensity can explain.
- [[Scaling Laws]] -- the biggest use of FLOPs as a "computational currency": converting a compute budget into the optimal ratio of parameter count to data volume.
