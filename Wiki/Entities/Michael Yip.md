---
type: entity
category: person
aliases:
  - Michael Yip
  - UC San Diego ARCLab
  - ARCLab
domains:
  - Surgery Robotics
tags: []
updated: 2026-11-13
sources: 5
---

PI of the UC San Diego Advanced Robotics and Controls Lab (ARCLab), a core researcher in [[Sim-to-Real Transfer]] for robot-assisted surgery and deformable tissue manipulation, and a main contributor to [[ORBIT-Surgical]] and Real-to-Sim [[Deformable Object Dynamics|DOM]] methods.

## Key facts

- **Position**: Associate Professor in the ECE department at UC San Diego, Director of ARCLab.
- **Core research directions**:
  - [[Sim-to-Real Transfer]] for surgery: transferring simulation policies to tissue manipulation on real robots, with a focus on the hard problem of modeling tissue deformation.
  - **Real-to-Sim**: reconstructing simulation environments from real surgical video (the DOM pipeline), using methods such as [[4D Gaussian Splatting]] and [[Position-Based Dynamics (PBD)]] in the reverse direction.
  - **[[ORBIT-Surgical]]**: a surgical simulation platform built on NVIDIA Isaac Sim ([[Isaac Sim]]), supporting benchmarks for a variety of surgical tasks.
  - Policy learning for [[Deformable Linear Objects (DLO)]] and soft tissue manipulation.
- **Collaboration ecosystem**: deep collaboration with [[NVIDIA]] ([[Isaac Sim]]); data/platform sharing with the Krieger lab at [[Johns Hopkins University]].
- **Impact**: ARCLab is one of the most active labs worldwide in sim-to-real research for surgical robotics, and [[ORBIT-Surgical]] has been cited as a base environment by multiple follow-up works (including [[Cosmos-H-Surgical]]).

## Related

- [[ORBIT-Surgical]] — simulation platform whose development it led
- [[Cosmos-H-Surgical]] — follow-up work citing ORBIT-Surgical
- [[Sim-to-Real Transfer]] — core research topic
- [[Deformable Object Dynamics]] — key technical direction
- [[Position-Based Dynamics (PBD)]] — deformation simulation method
- [[4D Gaussian Splatting]] — reconstruction technique
- [[Deformable Linear Objects (DLO)]] — one of the research subjects
- [[Isaac Sim]] — collaboration platform
- [[NVIDIA]] — partner organization
- [[Johns Hopkins University]] — collaborator in the field

> 💡 **UCSD is a contributing institution to [[Open-H-Embodiment]]**, and one of the larger contributors — there are 4 datasets under `Surgical/ucsd/` in the repository: `surgical_learning_dataset` · `surgical_learning_dataset2` · `surgical_learning_retraction_dataset3` · **`surgical_learning_retraction_failurecase`**.
> ⭐ The last one is an explicit **failure case** dataset, which corresponds exactly to what the [[Cosmos-Surg-dVRK]] ablation argues for, namely that "the training data of a world model used for evaluation must include failures" — a rare concrete realization of that principle on the data side. Retraction is also directly related to this group's main line of work on [[Deformable Object Dynamics]].
> (The attribution is inferred from the institution directory and has not been verified against the files inside the datasets; ARCLab is the main source of surgical robotics work at UCSD.)
> 💡 **Cross-institution pairing**: [[Hamlyn Centre]] also contributes `tissue_retraction` — for the same task there is data from two institutions with two different collection setups, which can serve as OOD test sets for each other.

## Appears in

- [[Lit Review - Autonomous Surgery Robotics (Organized)]]
- [[Real-to-Sim Deformable Object Manipulation]]
- [[Open-H-Embodiment]] (UCSD contributes 4 datasets)
- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]] —— last author (Liang et al., IROS 2025): differentiable rendering replaces PnP for single-frame initialization of a dVRK instrument tracker; RCM convergence consistency of 0.46–2.53 mm, but no external ground truth
- [[Efficient Surgical Instrument Pose Reconstruction via Unified Feature Detection]] —— last author (Liang et al., arXiv 2025): learnable shaft edges (Hough heatmap) + keypoints sharing a DINOv2 encoder, with a closed-form cylinder inversion solving for the shaft axis, leaving only a 2-parameter optimization; 72 ms, RCM convergence of 0.95 mm on the hard group. Still no external ground truth
