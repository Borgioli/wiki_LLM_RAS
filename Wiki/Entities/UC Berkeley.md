---
type: entity
category: org
aliases:
  - UCB
  - Berkeley
  - University of California, Berkeley
domains: [Surgery Robotics, Robotics]
tags:
  - university
  - research-institution
updated: 2026-11-30
sources: 14
---

The University of California, Berkeley (UC Berkeley) is one of the most important academic powerhouses in robot learning. It is home to AUTOLAB (Ken Goldberg), Berkeley AI Research (BAIR) and several other top research groups, and has produced foundational work in grasping, [[Imitation Learning]], [[Robot Manipulation]] and surgical robotics.

## Key facts

- **Location**: Berkeley, California, USA
- **Representative research groups**: AUTOLAB (Ken Goldberg), RAIL ([[Sergey Levine]]), BAIR
- **Research directions**: robotic grasping, [[Imitation Learning]], [[Robot Manipulation]], [[Sim-to-Real Transfer]], surgical robotics
- **Representative work**: [[SayCan]] (collaboration with Google/PaLM), [[RT-2]] (collaboration), [[Open X-Embodiment]] (joint dataset); AUTOLAB leads in surgical automation benchmarks and grasping algorithms

## Related

- [[Sergey Levine]] — PI of the RAIL lab, core contributor to [[Imitation Learning]] and [[Robot Manipulation]]
- [[SayCan]] — collaborative output
- [[RT-2]] — collaborative output
- [[Open X-Embodiment]] — cross-institution joint dataset
- [[Stanford University]] — neighboring institution in robot learning
- [[Carnegie Mellon University]] — peer institution of comparable standing in robotics
- [[Imitation Learning]] — main research paradigm
- [[Sim-to-Real Transfer]] — important research direction
- [[vLLM]]

## Appears in

- [[Open-H-Embodiment]] — contributed `Surgical/ucberkeley/debridement_lerobot` (surgical debridement, [[Ken Goldberg]] / AUTOLAB's classic [[dVRK (da Vinci Research Kit)|dVRK]] task line)
- [[ACT-ALOHA - Action Chunking with Transformers]]
- [[DDPM - Denoising Diffusion Probabilistic Models]]
- [[DiT - Scalable Diffusion Models with Transformers]]
- [[VPP2]] — one of the co-affiliated institutions
- [[SuperMimic]] —— SuperMimic (Sreenath / Abbeel groups, CoRL 2026 Oral)
- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]] —— AUTOLAB's dVRK calibration + autonomous peg transfer (T-ASE 2022); Table I gives per-joint statistics showing that wrist error is overwhelmingly dominant
- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]] —— AUTOLAB's dVRK wrist calibration (RA-L 2020): ablation over 13 models × history windows, training distribution determines 2.05 vs 0.65 mm
- [[AW-0 - Agentic World Action Models|AW-0]] (Berkeley + NVIDIA 2026-10: code / video / action three-expert MoT with joint denoising; RoboTwin clean 80.8 %, real robot 71.1 vs 46.0)
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]] — collaborator Wenzhao Zheng: online pose-free generalizable 3DGS
- [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]] — Junyi Zhang / Trevor Darrell: DUSt3R for dynamic video (ICLR 2025)
