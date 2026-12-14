---
type: entity
category: org
aliases:
  - NVIDIA
domains:
  - Surgery Robotics
  - Robotics
  - Podcasts
tags: []
updated: 2026-11-30
sources: 43
---

A core global supplier of AI compute and the creator of the CUDA ecosystem; it also pursues in-depth embodied AI research, with [[Isaac Sim]], the Cosmos world foundation models and the [[GR00T N1]] humanoid policy under its umbrella, and serves as the main institutional partner on [[Cosmos-H-Surgical]].

## Key facts

- **Hardware and platforms**: Blackwell / Vera Rubin GPU architectures; the CUDA ecosystem unifies deep learning training and inference across the whole industry on its platform; cloud providers such as [[RunPod]] are built around NVIDIA GPUs.
- **Embodied intelligence research**:
  - **[[Isaac Sim]]**: a high-fidelity robot simulation platform based on USD / PhysX, widely adopted by [[Michael Yip]] ([[ORBIT-Surgical]]), [[MimicGen]] and others.
  - **Cosmos**: a family of world foundation models (video generation + physical understanding), used for [[Sim-to-Real Transfer]] and data augmentation; extends to **[[Cosmos-H-Surgical]]** (a surgery-specific world model).
  - **[[GR00T N1]]**: an open-source foundation policy for humanoid robots, trained together with Isaac simulation and [[Domain Randomization]].
- **Surgical robotics**: led by NVIDIA Medtech and in collaboration with [[Chinese University of Hong Kong]] / [[National University of Singapore]], it launched [[Cosmos-H-Surgical]], exploring [[World Model]] generation and data synthesis for surgical scenes.
- **Commercial positioning**: CEO [[Jensen Huang]] defines "physical AI" as the next supercycle; [[Lex Fridman]] Podcast #494 covers this vision in a detailed interview.

## Related

- [[Jensen Huang]] — CEO and chief evangelist
- [[Isaac Sim]] — flagship simulation platform
- [[GR00T N1]] — foundation policy for humanoid robots
- [[Cosmos-H-Surgical]] — joint work on a surgical world model
- [[ORBIT-Surgical]] — surgical simulation built on Isaac Sim
- [[Michael Yip]] — ARCLab collaborator
- [[Chinese University of Hong Kong]] — Cosmos-H-Surgical partner institution
- [[National University of Singapore]] — Cosmos-H-Surgical partner institution
- [[Sim-to-Real Transfer]] — core area it enables
- [[Domain Randomization]] — GR00T training method
- [[World Model]] — core concept of the Cosmos family
- [[Maestro]] — Moon Surgical's ScoPilot is the first AI application to **run Holoscan locally intraoperatively** on a commercial surgical robot platform (FDA clearance 2025-03)
- [[hinotori]] — one of the partners of Kawasaki Heavy Industries' San Jose development center (2026-05), connecting a domestically developed Japanese surgical platform to the general-purpose AI compute ecosystem
- [[Lex Fridman]] — podcast interviewer
- [[Collective Operations]]
- [[GPU Interconnect]]
- [[Hugging Face]]
- [[Mamba]]
- [[Quantization]]
- [[Synthetic Data]]
- [[TPU]]
- [[Triton]]
- [[Behavior Foundation Model (BFM)]]
- [[DexMimicGen]]
- [[DreamDojo]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Eureka]]
- [[VIMA]]
- [[Voyager]]

## Appears in

- [[DreamGen - Video World Models for Robot Learning]] (produced by [[NVIDIA GEAR]])
- [[Cosmos-H-Surgical]]
- [[Lex Fridman 494 - Jensen Huang NVIDIA]]
- [[Notes - Predictive Latent World Models]]
- [[Modern GPU Programming for MLSys]]
- [[Cosmos-Surg-dVRK]] — collaboration with JHU; a world model used as an automated online evaluator of surgical policies (r=0.756 correlation with the real robot)
- [[World Simulation with Video Foundation Models for Physical AI]] — Cosmos-Predict2.5 technical report (88 authors), the foundation of the entire Cosmos line
- [[The State of Simulation for Physical AI]] — an overview of its in-house simulation stack (Isaac Sim / Isaac Lab 3.0 / Newton) and the three-computer paradigm
- [[Cosmos 3 Edge]] — a 4B edge world-action model, two-tower architecture + unified cross-embodiment action representation
- [[Nemotron 3 Embed]] — retrieval embedding family (8B ranked #1 on RTEB)
- [[NeMo AutoModel × Diffusers]] — collaboration with Hugging Face to bring distributed diffusion training to any Diffusers model
- [[Cosmos-H-Dreams]] — the real-time follow-up in the Cosmos surgical world model line (causal distillation + the FlashDreams streaming inference library), which also releases the Open-H-Embodiment dataset and a complete transfer recipe
- [[Humanity's Last Machine]] — Jetson (Thor / NX / ADX) holds a near monopoly in robot computing, letting companies skip the extremely hard problem of chip development; for the same reason, this item in the humanoid BOM is unlikely to see a major price drop in the near term, the only exception being [[Tesla]] with its in-house silicon
- [[AW-0 - Agentic World Action Models|AW-0]] (Berkeley + NVIDIA 2026-10: joint denoising with a three-expert MoT for code / video / action; RoboTwin clean 80.8 %, real robot 71.1 vs 46.0)
- [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] — Daguang Xu is co-corresponding author; Cosmos-family world model
