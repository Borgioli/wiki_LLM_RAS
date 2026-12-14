---
type: concept
aliases:
  - Extreme Co-Design
  - Full-Stack Co-Design
domains:
  - LLM & Deep Learning
  - Podcasts
tags: []
updated: 2026-06-08
sources: 1
---

**Extreme Co-Design** is the [[NVIDIA]] methodology that [[Jensen Huang]] laid out in [[Lex Fridman 494 - Jensen Huang NVIDIA]]: optimize the whole stack of **architecture → chips → system software → algorithms → applications** simultaneously, rather than accelerating only a single layer. This is because single-layer optimization runs into **Amdahl's law** (bottlenecked by the unoptimized parts), and only synchronized evolution of the full stack can break through.

## Why It Matters

Huang argues that it is precisely extreme co-design that enabled [[NVIDIA]] to achieve a **million-fold** increase in compute in roughly ten years, far beyond what Moore's law alone could deliver. It unifies [[CUDA]] (system software/algorithm layer), [[HBM]] and interconnect (system layer), and chips and architecture (such as Vera Rubin / NVLink-72, designed specifically for Agent scenarios) into one co-evolution. This framework is key to understanding [[NVIDIA]]'s moat and why the [[AI Scaling Laws]] continue to deliver: all four scaling tracks point toward more compute, and extreme co-design is the methodology that actually delivers that compute.

## Key Variants/Lineage

- **Cross-layer joint optimization**: architecture/chips/software/algorithms/applications are changed together, rather than serially layer by layer.
- **Breaking through Amdahl's law**: when only one layer is optimized, the remaining serial portion becomes the ceiling; full-stack co-design eliminates single-point bottlenecks.
- **Designing ahead for future workloads**: Vera Rubin was designed for Agent scenarios before GPT-5 / Codex and the like appeared: "lay the bricks first, so that the future becomes inarguable".

## vs.

- **vs. Moore's law**: Moore's law relies on transistor scaling (a single layer), and its pace has slowed; extreme co-design compounds gains across multiple layers, giving superlinear improvement.
- **vs. single-layer acceleration (just swapping in faster chips)**: limited by Amdahl's law; co-design changes software/algorithms/systems at the same time, avoiding bottlenecks.

## Related

- [[NVIDIA]]
- [[Jensen Huang]]
- [[CUDA]]
- [[HBM]]
- [[AI Scaling Laws]]
- [[Test-Time Compute]]
- [[FLOPs]]

## Appears in

- [[Lex Fridman 494 - Jensen Huang NVIDIA]]
