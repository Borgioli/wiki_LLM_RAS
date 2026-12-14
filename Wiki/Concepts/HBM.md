---
type: concept
aliases:
  - HBM
  - High Bandwidth Memory
domains:
  - LLM & Deep Learning
  - Podcasts
tags: []
updated: 2026-08-03
sources: 12
---

**HBM (High Bandwidth Memory)** is a type of 3D-stacked DRAM that sits right next to the GPU/accelerator via a silicon interposer with an extremely wide bus, providing far higher memory bandwidth than conventional GDDR/DDR. It is the standard video memory of data center AI accelerators ([[NVIDIA]] data center GPUs, etc.).

## Why It Matters

Large model training/inference is **memory-bandwidth bound**: every step has to move massive amounts of weights and activations between video memory and compute units, so no matter how high the [[FLOPs]] compute capacity is, it gets choked by bandwidth. HBM's high bandwidth directly determines effective throughput, and it is a key link in the [[Extreme Co-Design]] described by [[Jensen Huang]] in [[Lex Fridman 494 - Jensen Huang NVIDIA]] -- systems such as Vera Rubin / NVLink-72 are designed precisely around the memory and interconnect bandwidth needed to keep the compute fed. HBM capacity also determines how large a model and [[KV Cache]] a single card can hold.


## Prerequisites

- [[FLOPs]] → (this concept)

Only after accepting that "compute can be counted" does one go on to ask "why can't the compute we counted be fully utilized". The answer is data movement, and the physical carrier of that movement is HBM.

## Key Variants/Lineage

- **Generations**: HBM2 → HBM2e → HBM3 → HBM3e, with bandwidth and per-stack capacity increasing generation by generation.
- **And [[CUDA]] kernels**: IO-aware operators such as [[Flash Attention]] specifically reduce reads and writes to HBM and keep data in on-chip SRAM, to get around the bandwidth bottleneck.
- **Interconnect**: NVLink/NVSwitch pools the HBM of multiple GPUs into a larger effective memory pool (e.g., NVLink-72).

## vs.

- **vs. GDDR**: GDDR is low-cost and used in consumer graphics cards; HBM has higher bandwidth/energy efficiency but is more expensive, and is used for data center AI.
- **vs. on-chip SRAM**: SRAM is extremely fast but tiny; HBM has large capacity but is relatively slow -- operator design has to trade off between the two (the core motivation of Flash Attention).

## Related

- [[Inference Efficiency]]
- [[NVIDIA]]
- [[Jensen Huang]]
- [[CUDA]]
- [[Extreme Co-Design]]
- [[Flash Attention]]
- [[KV Cache]]
- [[FLOPs]]
- [[Mixed Precision Training]]
- [[Arithmetic Intensity]]
- [[Collective Operations]]
- [[Dan Fu]]
- [[GPU Interconnect]]
- [[Kernel Fusion]]
- [[Quantization]]
- [[TPU]]
- [[Triton]]

## Appears in

- [[Lex Fridman 494 - Jensen Huang NVIDIA]]
- [[Modern GPU Programming for MLSys]]

## Next

- [[Arithmetic Intensity]] -- turns "compute vs. bandwidth" from a qualitative intuition into a computable ratio and critical line (H100 ≈ 295). Only after reading it will you know which side a given operator actually falls on.
- [[Flash Attention]] -- the textbook solution to the HBM bottleneck: without changing the computed result, it only reorders reads and writes, keeping intermediate matrices in on-chip SRAM.
