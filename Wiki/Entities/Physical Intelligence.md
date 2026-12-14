---
type: entity
category: org
aliases:
  - Physical Intelligence
  - PI
domains:
  - Interview Prep
  - Robotics
tags: []
updated: 2026-06-26
sources: 8
---

Physical Intelligence (π, PI for short) is a frontier robot foundation model company co-founded by [[Sergey Levine]], Chelsea Finn and others. It focuses on [[Full-Stack Robotics]] research into general-purpose [[Vision-Language-Action Model (VLA)]] and [[Diffusion Policy]], and the [[π₀ (pi-0)]] / π₀-FAST / π0.7 series are its signature results.

## Key facts

- Founded in 2023 and headquartered in San Francisco; the founding team includes [[Sergey Levine]] (robot learning at UC Berkeley), Chelsea Finn (Meta-Learning / MAML), Brian Ichter, Karol Hausman and others.
- **[[π₀ (pi-0)]]**: the first VLA released, built on a [[Flow Matching]]-based diffusion action head + PaliGemma vision-language backbone, demonstrating [[Cross-Embodiment Generalization]] in multi-task dexterous manipulation.
- **π₀-FAST**: introduces a tokenized action representation ([[Action Tokenization]]), which speeds up inference and suits token-budget-constrained scenarios.
- **π0.7**: a larger-scale version driven by a data flywheel, with breakthroughs in [[Deformable Object Dynamics]] scenarios such as folding clothes and kitchen tasks.
- Approach: large-scale pretraining (across [[Cross-Embodiment Generalization]]) + a small amount of fine-tuning to adapt to a specific embodiment, analogous to [[Post-Training]] for LLMs.
- Funding: Series B of about \$400M (2025), at a valuation of about \$2.4B.
- Competes with [[Figure AI]] and [[Skild AI]] in the general-purpose robot foundation model market; PI is more academic and more open.
- Interview topics: VLA architecture choices, the [[Imitation Learning]] data flywheel, [[Sim-to-Real Transfer]].

## Related

- [[Sergey Levine]]
- [[Chelsea Finn]]
- [[π₀ (pi-0)]]
- [[Vision-Language-Action Model (VLA)]]
- [[Diffusion Policy]]
- [[Flow Matching]]
- [[Cross-Embodiment Generalization]]
- [[Action Tokenization]]
- [[Imitation Learning]]
- [[Full-Stack Robotics]]
- [[Figure AI]]
- [[Skild AI]]
- [[Post-Training]]
- [[Deformable Object Dynamics]]
- [[RL Post-Training (for VLA)]]
- [[Real-Time Chunking (RTC)]]

## Appears in

- [[AI for Robotics 7 Companies Research]]
- [[Flow Matching for Generative Modeling]]
- [[Humanity's Last Machine]] — As a representative of the "[[Tactile Sensing|touch]] may not be necessary" camp: PI's VLA research uses no tactile data, and seemingly force-feedback-dependent tasks such as spreading peanut butter, operating keys and turning socks inside out were solved with pure vision + a simple two-finger gripper
