---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/07_Efficiency]]"
authors:
venue:
date:
tags: [survey, VLA, efficiency, edge-deployment, model-compression]
updated: 2026-08-03
---

## TL;DR

Volume 7 of the topic-by-topic survey suite (English original), covering only 2 surveys on "efficient VLA". The main thread is a very concrete engineering conflict: the inference frequency of foundation VLAs ([[OpenVLA]] 7B ≈ 5 Hz, [[RT-2]] 55B ≈ 3 Hz) is **one to two orders of magnitude away** from the 50+ Hz required for real-time control and from edge compute budgets. The two papers use a "model - training - data" three-pillar taxonomy and a four-dimensional "architecture / perception / action generation / training and inference" taxonomy, respectively, to place existing acceleration methods; this volume then performs one further cross-paper merge.

## Key Contributions / Claims

- **Quantified gap table** (the most useful one in this volume): RT-2 55B / ~3 Hz and OpenVLA 7B / ~5 Hz are for research use; TinyVLA ~1B / ~25 Hz and SmolVLA 0.24B / ~30+ Hz are for edge deployment; the target for production-grade real-time control is 50+ Hz.
- **Cross-paper consensus on five classes of solutions**: architecture level (small backbones, [[Mamba]] linear complexity, [[Mixture of Experts (MoE)|MoE]]); perception level (token pruning, [[KV Cache|KV-cache]] reuse, temporal sharing based on patch similarity); action level ([[Action Chunking]], FAST frequency-domain compression, about 15× speedup); training level ([[LoRA]] with only about 20M trainable parameters on a 7B backbone, [[Model Distillation|knowledge distillation]], [[Quantization|quantization]]); system level (dual-system, cloud-edge partitioning).
- **Positioning of specific methods**: DEER-VLA dynamic early exit, MoLE-VLA sparse experts, FlashVLA SVD-based token selection, VLA-cache / TTF-VLA temporal reuse, ECoT (linguistic reasoning) and UniPi, SuSIE, DreamVLA (visual reasoning), RoboMamba (linear-complexity reasoning backbone).
- **The dual-system architecture is named by both papers as the most promising direction**: a System 1 intuitive fast path + a System 2 deliberate slow path, with the motivation explicitly borrowed from cognitive science.
- **Shared criticisms**: token pruning relies on hand-set thresholds and fixed ratios and lacks dynamic adaptation; pruning strategies do not transfer across settings; representations are mostly limited to 2D RGB; static compression directly cuts model capacity; action chunking lowers per-step inference cost but introduces discontinuities at chunk boundaries; cloud-edge partitioning needs explicit design rather than after-the-fact assembly.
- **Acknowledged gaps**: VLA-specific scaling laws (the size × generalization × speed trade-off) have not yet been studied; how to add 3D perception without adding latency; how to preserve generalization under aggressive compression; on-device deployment on real robot hardware ([[NVIDIA]] Jetson-class compute/power budgets).
- **The data side is also counted as part of "efficiency"**: real datasets (OXE, BridgeData, DROID, EgoDex) and simulation datasets (RoboGen, RoboCasa, SynGrasp-1B, RoboTwin) are listed as one of the three pillars: insufficient data and excessive compute are treated as two sides of the same problem.

## Involves

- Entities: [[OpenVLA]] · [[RT-2]] · [[π₀ (pi-0)|π0]] · [[Mamba]] · [[NVIDIA]] · [[Open X-Embodiment]]
- Concepts: [[Vision-Language-Action Model (VLA)|VLA]] · [[Inference Efficiency]] · [[Mixture of Experts (MoE)|MoE]] · [[LoRA]] · [[Quantization]] · [[KV Cache]] · [[Action Chunking]] · [[Model Distillation]] · [[Action Tokenization]]
- [[DROID]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Layer Skipping]]
- [[RoboTwin]]
- [[Token Pruning]]

## Related sources

- Same suite: [[Survey 01 - General Overview]] · [[Topic-by-Topic Survey Suite]]
- [[VLA Model Survey - An Action Tokenization Perspective]] (its classification of action tokens connects directly with FAST / action chunking in this volume)
- [[OpenVLA - An Open-Source Vision-Language-Action Model]] · [[π0 - A Vision-Language-Action Flow Model for General Robot Control]]

> For details see the original: `source_path` (`*_CN.md` is the equivalent Chinese copy; per Wiki §5.0, no separate card is created for it).
