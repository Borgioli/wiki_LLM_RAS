---
type: concept
aliases:
  - Humanoid Robot
  - Humanoid
domains:
  - Robotics
tags:
  - concept
  - robotics
  - humanoid
  - whole-body-control
  - foundation-model
updated: 2026-10-26
sources: 8
---

# Humanoid Robotics

Humanoid robotics: the study of whole-body control (WBC) and general-purpose skill learning for bipedal/human-like robots. The technology stack has two layers: the lower layer uses WBC + DRL to maintain dynamic balance and [[Locomotion]], and the upper layer uses robot foundation models (robot foundation model / [[Vision-Language-Action Model]]) for end-to-end inference from semantic instructions to actions.

## Why it matters

- The humanoid is a "general-purpose form factor" naturally compatible with human environments/tools. It is seen as the hardware bet on the path to general embodied intelligence, and was the most capital-intensive robotics track of 2024–2026.
- It forces two main threads together: [[Locomotion]] (bipedal dynamic balance, harder than quadrupedal) and manipulation/foundation models, requiring a single system to solve whole-body control and general-purpose skills at the same time.
- The success or failure of data collection hardware ([[UMI]] / Skill Capture Glove / teleoperation) directly determines whether humanoids can obtain "internet-scale" demonstration data.


## Prerequisites

- [[Locomotion]] → [[Embodiment Gap]] → (this concept)

The [[Embodiment Gap]] is the real core of this page's argument, not background: Danfei Xu's claim that each is the other's reason for existing: **without human data, the humanoid is just an inefficient form** (two legs and five fingers are both harder to control than wheels and grippers); **without humanoids, human data has no transfer target**. Read without this argument in mind, the humanoid is merely a form-factor preference or a capital narrative.

## Variants/Lineage

- **Whole-body control (WBC)**: model-based force control/MPC to maintain balance, forming the lower layer; DRL bipedal locomotion is replacing some hand-designed controllers.
- **Vertically integrated humanoids**: [[Figure AI]] (Helix VLA + Figure 03 + BotQ factory), [[1X Technologies]] (NEO + Redwood AI on-device VLA): in-house hardware + models + manufacturing.
- **Consumer/semi-humanoids**: [[Sunday]]'s Memo with a wheeled base and humanoid upper body (sidesteps the difficulty of bipedalism, designed for safety), [[The Bot Company]]'s non-humanoid bet.
- **General-purpose humanoid foundation models**: [[GR00T N1]] (NVIDIA), Helix, Redwood AI: treat the humanoid as one embodiment plugged into [[Cross-Embodiment Generalization]].

## vs. adjacent concepts

| Concept | Difference |
|---|---|
| [[Locomotion]] | Locomotion is the motion layer underlying humanoids; humanoids upgrade it from quadrupedal to the harder problem of bipedal balance |
| [[Vision-Language-Action Model]] | The VLA is the humanoid's "high-level brain", and the humanoid is one deployment form of the VLA |
| [[Cross-Embodiment Generalization]] | The humanoid is the most difficult and most closely watched target embodiment in cross-embodiment generalization |
| [[Diffusion Policy]] | Often used as the low-level policy representation for humanoid manipulation (e.g., Sunday ACT-1) |

## Related

- [[Locomotion]]
- [[Vision-Language-Action Model]]
- [[Cross-Embodiment Generalization]]
- [[Diffusion Policy]]
- [[Figure AI]]
- [[1X Technologies]]
- [[Sunday]]
- [[The Bot Company]]
- [[GR00T N1]]
- [[Behavior Foundation Model (BFM)]]
- [[Contact-Implicit Trajectory Optimization (CITO)]]
- [[Human-Robot Collaboration (HRC)]]
- [[Motion Retargeting]]
- [[Whole-Body Control (WBC)]]

## Appears in

- [[Robotics]]
- [[Claude Plays Robotics]] (LLM control of the [[Unitree G1]] 29-DoF humanoid is still extremely difficult)
- [[SuperMimic]]: a general-purpose humanoid motion tracker trainable on a single GPU

## Next

- [[Cross-Embodiment Generalization]]: the humanoid is the most difficult, and also the most closely watched, target embodiment.
- [[Whole-Body Control (WBC)]]: the lower layer: bipedal balance and manipulation must be solved simultaneously within the same system.
- [[Human Data]]: the other half of the argument above; the two must take off jointly.
