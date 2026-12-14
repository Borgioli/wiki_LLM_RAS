---
type: synthesis
domains: [Robotics]
aliases: [Survey Suite, Robotics Survey Suite]
tags: [survey, VLA, world-model, manipulation, locomotion, navigation, efficiency]
updated: 2026-08-03
---

> **This page was converted from a source card into a synthesis on 2026-08-03.** The original `source_path` pointed to `Robotics/Survey/00_Index_CN`, but under §5.0 that file **matches two exclusion criteria** (pure bookkeeping index + multilingual copy), so it should not exist as the card of any single source. What it actually is, is a **combined view across 10 volumes**, which fits the §3 definition of a synthesis. Each volume now has its own source card, following the §5.0 rule "take the English original"; see the table below.

## What This Is

A systematically organized, topic-by-topic survey suite within the vault, covering **43 external survey papers (2022–2026)** in 10 volumes. Each volume contains per-paper summaries plus an in-volume synthesis. This page is the **cross-volume entry point and navigation hub**, and does not repeat the contents of the volumes.

The best single entry point to the overall landscape of the field is [[Survey 10 - Cross-Paper Synthesis]] (a timeline of architectural evolution in four stages: pre-2023 → 2024 → 2025 → 2026).

## Map of the Ten Volumes

| Volume | Card | Coverage |
|---|---|---|
| 01 | [[Survey 01 - General Overview]] | Overview of the field |
| 02 | [[Survey 02 - VLA Models]] | 6 VLA surveys, including the PKU action tokenization framework and 7 types of VLA architecture |
| 03 | [[Survey 03 - World Models]] | 5 papers, three-axis taxonomy (2D/2.5D/3D generation × action type × application role) |
| 04 | [[Survey 04 - Manipulation]] | 9 papers (182-page panorama + BFM for humanoids + the world-model perspective on manipulation) |
| 05 | [[Survey 05 - Locomotion]] | 3 papers (a 30-year retrospective on humanoids + an industrial RFM evaluation framework with 149 items) |
| 06 | [[Survey 06 - Navigation]] | 6 papers (TOFRA framework + VLN + safety + cross-embodiment [[NavFoM]]) |
| 07 | [[Survey 07 - Efficient VLA]] | 2 papers (model compression / [[Mamba]] / [[Mixture of Experts (MoE)|MoE]] / dual-system architecture) |
| 08 | [[Survey 08 - Evaluation and Perception]] | Evaluation protocols and the perception stack |
| 09 | [[Survey 09 - Collaborative Robots and Foundation Models]] | Collaborative robots and foundation models |
| 10 | [[Survey 10 - Cross-Paper Synthesis]] | Cross-paper timeline of architectural evolution in four stages |

## Three Threads Visible Across Volumes

- **Architectural convergence**: [[Vision-Language-Action Model (VLA)]] and [[Behavior Foundation Model (BFM)]] are repeatedly identified across the 10 volumes as the two major convergent paradigms (see 04 and 10).
- **Data is the bottleneck**: both 08 and 04 list "high-quality robot data remains the sticking point" as the primary constraint; the three countermeasures ([[Open X-Embodiment]] aggregation, [[DROID]] distributed teleoperation, [[EgoVerse]] egocentric human demonstrations) are scattered across different volumes.
- **Evaluation gap**: 08 and 09 independently point out the lack of unified benchmarks and of [[Uncertainty Quantification]]; the latter was called out by Firoozi 2023 and still had not been filled by 2026.

## Related

- Entities: [[RT-2]] · [[OpenVLA]] · [[π₀ (pi-0)|pi-0]] · [[GR00T N1]] · [[Dreamer]] · [[ANYmal]] · [[Open X-Embodiment]]
- Concepts: [[Vision-Language-Action Model (VLA)]] · [[World Model]] · [[Diffusion Policy]] · [[Locomotion]] · [[Visual Language Navigation]] · [[Sim-to-Real Transfer]] · [[Imitation Learning]]
- Adjacent survey cards: [[VLA Model Survey - An Action Tokenization Perspective]] · [[Comprehensive Survey of World Models for Embodied AI]] · [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]] · [[Survey of Real-World DRL Robotics Successes]]

## Involves

- [[Behavior Foundation Model (BFM)]]
