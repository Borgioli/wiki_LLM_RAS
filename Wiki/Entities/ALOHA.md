---
type: entity
category: system
aliases:
  - ALOHA
  - ACT-ALOHA
  - ALOHA platform
  - Low-cost bimanual teleoperation platform
  - A Low-cost Open-source Hardware System for Bimanual Teleoperation
domains:
  - Robotics
  - Surgery Robotics
tags: [bimanual, teleoperation, imitation-learning, low-cost-hardware, action-chunking, data-collection]
updated: 2026-10-25
sources: 3
---

**ALOHA** (A Low-cost Open-source Hardware System for Bimanual Teleoperation) is a **low-cost, open-source bimanual teleoperation platform**, proposed together with [[Action Chunking|ACT]] by Zhao et al. Its role in this wiki is not the hardware itself but that of a **de facto standard substrate for bimanual data and evaluation**: the "real-robot results" of a large body of imitation learning / [[Vision-Language-Action Model (VLA)|VLA]] / [[World Action Model (WAM)|WAM]] work are obtained on ALOHA or ALOHA-style embodiments.

## Key facts

- **Positioning**: leader-follower teleoperation data collection → behavior cloning; the core selling point is bringing the entry cost of "fine bimanual manipulation" down to a level a lab can afford.
- **Inseparable from ACT**: the platform is responsible for collecting high-quality bimanual demonstrations, and [[Action Chunking]] (ACT) is responsible for making policies learnable on these demonstrations; within the vault, both are covered by the same raw note ([[Notes_Learning Fine-Grained Bimanual Manipulation with Low-Cost Hardware (ACT - ALOHA)]]).
- **Why it recurs in "zero-shot" claims**: ALOHA-style embodiments are almost always present in large-scale cross-embodiment training corpora (self-collected ALOHA data is a common source), ==so "zero-shot on ALOHA" usually refers to **unseen tasks** rather than an **unseen robot**== — this distinction must be made when citing such results ([[VPP2]] is exactly such a case).
- Connections within this vault: [[Tony Zhao]] (author) · the bimanual manipulation ecosystem around [[UC Berkeley]] / [[Chelsea Finn]] · the bimanual tracks in evaluations such as [[RoboChallenge]].

## Related

- [[Action Chunking]]
- [[Imitation Learning]]
- [[Vision-Language-Action Model (VLA)]]
- [[World Action Model (WAM)]]
- [[Tony Zhao]]
- [[dVRK (da Vinci Research Kit)]] — the counterpart on the surgical side: likewise leader-follower and bimanual, and likewise turning a "platform" into the entry point of a research line; the difference is that the kinematic readings of the dVRK are unreliable (see [[Kinematic Calibration]]), whereas ALOHA does not have this problem

## Appears in

- [[VPP2]] — real-robot zero-shot evaluation platform (58.5% average over 10 task categories); ⚠️ this embodiment appeared in the training data
- [[Preserving Operator Intent Under Actuation Constraints]] — inference from the note: ALOHA-type pipelines use the leader joint angles as action labels, so under saturation the label ≠ what the follower actually executes; it is advisable to record an executable reference, and $\alpha<1$ can serve as a data quality flag
- [[Revisiting Distribution Matching for State-to-Vision Policy Distillation]] — used as an IL baseline: strongest on simple tasks (NeedlePick 93.6%), but drops to 16.4 / 10.0% on the hard tasks PegTransfer / NeedleRegrasp; ⚠️ the number and source of demonstrations are not reported
