---
type: entity
category: org
aliases:
  - UCSD
  - University of California San Diego
domains: [Surgery Robotics, Robotics]
tags:
  - university
  - research-institution
updated: 2026-11-13
sources: 6
---

The University of California San Diego (UC San Diego) is a public research university in the United States. Its robotics work is represented by ARCLab (Advanced Robotics and Controls Lab), led by [[Michael Yip]], which focuses on surgical robotics and deformable manipulation research. The university is also a participating institution in the [[G-DOOM]] work on latent dynamics for deformable objects.

## Key facts

- **Location**: La Jolla, California, USA
- **Representative research group**: ARCLab — [[Michael Yip]]
- **Research areas**: surgical robotics, [[Deformable Object Dynamics]], deformable linear objects ([[Deformable Linear Objects (DLO)]]), [[Robot Manipulation]]
- **Representative work**: surgical and deformable manipulation papers such as [[G-DOOM]] (a latent dynamics model for deformable objects)

## Related

- [[Michael Yip]] — ARCLab PI
- [[G-DOOM]] — representative work
- [[Deformable Object Dynamics]] — core research area
- [[Deformable Linear Objects (DLO)]] — specialized object of study
- [[Johns Hopkins University]] — neighboring institution in the field of surgical robotics
- [[dVRK (da Vinci Research Kit)]] — commonly used experimental platform
- [[Dan Fu]]
- [[EgoVerse]]

## Appears in

- [[Notes - Predictive Latent World Models]]
- [[Real-to-Sim Deformable Object Manipulation]]
- [[Open-H-Embodiment]] — contributed 4 datasets under `Surgical/ucsd/` (surgical_learning ×2 · retraction ×1 · **retraction_failurecase** ×1); the failure-case dataset corresponds to the argument made by [[Cosmos-Surg-dVRK]] that "training data must include failures"
- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]] — ARCLab (Liang / Chiu / Richter / Yip): pose calibration via differentiable silhouette rendering with a "look-at" hypothesis space × 500 initial values, continuing the lumped-error tracking line of SuPer → Richter 2021 → D'Ambrosia 2024
- [[Efficient Surgical Instrument Pose Reconstruction via Unified Feature Detection]] — ARCLab (Liang / Miyata / Liang / Richter / Yip, arXiv 2025): a faster follow-up to the previous entry, using a DINOv2 shared encoder to detect shaft edges (Hough) + keypoints, with closed-form solution of the shaft axis by cylinder inversion, 72 ms
