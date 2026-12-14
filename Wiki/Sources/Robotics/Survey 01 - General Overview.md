---
type: source
domains: [Robotics]
source_path: "[[Robotics/Survey/01_Overview]]"
authors:
venue:
date:
tags: [survey, embodied-AI, sim-to-real, foundation-model, overview]
updated: 2026-08-03
---

## TL;DR

The first volume (English original) of the topic-by-topic survey suite in `Robotics/Survey/`. Rather than presenting a particular method, it breaks down **7 "field panorama" surveys** and compares them side by side: each gets four sections (contributions / taxonomy / main findings / limitations), and a closing topic coverage matrix plus five convergent conclusions answer the question "what has the map of embodied intelligence and robot learning looked like in recent years, how does each survey carve it up, and which one should you open to look up a given topic".

## Key contributions / claims

- **The 7 surveys included**: real-world successes of DRL (UT Austin / Sony AI, 2408.03539), a comprehensive survey of Embodied AI (Sun Yat-sen University et al., TPAMI 2407.06886), a Sim-to-Real survey (ASU / DARPA, 2502.13187), morphological synergy in Embodied Intelligence (Tsinghua / Manchester, ACM CSUR 57(7)), robot learning in the foundation model era (Tongji et al.), Embodied AI: From LLMs to World Models (Tsinghua / Fudan, IEEE CAS Magazine), and large models empowering embodied decision-making (UESTC, 2508.10399).
- **The topic coverage matrix** (7 surveys × 7 topics, marked Primary / Strong / Moderate / Minimal) is the most practical product of this volume: it turns "which one to open for what" into a table lookup. For world models, see LLM→WM and LM Decision; morphology has only one Primary survey; real-world deployment has only two, DRL and Sim2Real.
- **Five convergent conclusions**: (1) the sim-to-real gap remains the central obstacle (quantified by the L0–L5 maturity scale of the DRL survey, and formalized by the Sim2Real survey via the performance gap $G(\pi)$); (2) foundation models are transforming the field but are not sufficient (hallucination, lack of physical grounding, compute); (3) hierarchical vs. end-to-end is the core architectural tension, neither pure form is enough, and a hybrid is needed; (4) data scarcity is a universal bottleneck; (5) [[Locomotion]] is significantly more mature than [[Robot Manipulation|manipulation]] (quadrupeds at L4–L5 are already commercialized, while manipulation is mostly at L1–L3).
- **Taxonomic innovation of the Sim2Real survey**: it partitions by the four MDP elements (Observation / Action / Transition / Reward) rather than by technique family, placing [[Domain Randomization]], domain adaptation, sensor fusion, and LLM-based reward design in a single coordinate system.
- **The 8-directed-edge framework of the morphology survey** (pairwise connections among Morphology / Action / Perception / Learning) argues that morphological computation offloads computation from the "brain" to the "body"; soft robots are the most direct vehicle, but the vast majority of morphology optimization still remains in simulation.
- **The LLM→WM survey gives a clear verdict**: LLMs/MLLMs are strong at semantic reasoning but ignore physical constraints, World Models are strong at physical simulation but lack semantics, and a **joint MLLM-WM architecture is the most promising**; however, this is only a conceptual proposal without empirical validation.
- **Timeline**: before 2023, DRL dominated and sim-to-real was central; in 2023–24, foundation models entered and VLAs appeared ([[RT-2]] / Octo / [[OpenVLA]]); in 2025, world models and joint architectures, efficiency-oriented VLAs (TinyVLA / [[π₀ (pi-0)|π0]]), and diffusion policies.

## Involves

- Entities: [[ANYmal]] · [[RT-2]] · [[OpenVLA]] · [[π₀ (pi-0)|π0]] · [[Tsinghua University]] · [[Peking University]]
- Concepts: [[Sim-to-Real Transfer]] · [[Embodied Intelligence]] · [[Domain Randomization]] · [[World Model]] · [[Foundation Model]] · [[Vision-Language-Action Model (VLA)|VLA]] · [[Locomotion]] · [[Robot Manipulation]] · [[Reinforcement Learning]]

## Related sources

- Same suite: [[Topic-by-Topic Survey Suite]] (summary card for the Chinese version of the whole set) · [[Survey 07 - Efficient VLA]]
- In-depth reading cards for individual surveys in this volume: [[Survey of Real-World DRL Robotics Successes]] · [[Embodied Intelligence - Synergy of Morphology, Action, Perception, and Learning]] · [[Comprehensive Survey of World Models for Embodied AI]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]] (a more detailed panorama of the manipulation direction)

> For details, see the original: `source_path` (`*_CN.md` is the equivalent Chinese copy; per Wiki §5.0, no separate card is created for it).
