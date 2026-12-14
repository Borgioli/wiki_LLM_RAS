---
type: entity
category: system
aliases:
  - GR00T N1
  - GR00T N1.5
  - GR00T
domains:
  - Robotics
  - Surgery Robotics
tags: []
updated: 2026-07-22
sources: 13
---

A general-purpose humanoid robot foundation model (Project GR00T) released by [[NVIDIA]], providing a pretrained [[Vision-Language-Action Model (VLA)]] policy backbone; version N1.5 was applied by [[Cosmos-H-Surgical]] as the VLA policy head in surgical robotics scenarios.

## Key facts

- **Full name**: Generalist Robot 00 Transformer; released at GTC 2024 / CVPR 2024.
- **Hardware ecosystem**: Released together with the NVIDIA [[Isaac Sim]] simulation platform and Jetson inference hardware, providing an end-to-end sim-to-real toolchain.
- **Architecture**: Dual-stream (vision + language) [[Transformer]] backbone, with a policy head that outputs joint actions; N1.5 uses a larger VLM backbone and adds an action diffusion head.
- **[[Sim-to-Real Transfer]]**: Makes heavy use of Isaac Sim synthetic data for pretraining, relying on [[Domain Randomization]] to bridge the sim-real gap.
- **N1 → N1.5**: N1.5 strengthens multi-task language conditioning and improves action representation precision for dexterous hand manipulation.
- **Surgical applications**: [[Cosmos-H-Surgical]] uses GR00T N1.5 as the policy backbone on [[dVRK (da Vinci Research Kit)]] hardware, combined with a surgical-scene world model for data augmentation.
- **Competitive relationship**: Alongside [[π₀ (pi-0)]], it ranks among the most closely watched general-purpose manipulation VLAs of 2024–2025; π₀ focuses on dexterous manipulation, while GR00T focuses on the humanoid form factor.
- Announced by **[[Jensen Huang]]** in a GTC keynote, with a high degree of market visibility.

## Related

- [[Vision-Language-Action Model (VLA)]] — the paradigm GR00T belongs to
- [[Transformer]] — backbone architecture
- [[Isaac Sim]] — companion simulation platform
- [[Sim-to-Real Transfer]] — core training strategy
- [[Domain Randomization]] — key sim-to-real technique
- [[Cosmos-H-Surgical]] — uses GR00T N1.5 in a surgical robotics application
- [[dVRK (da Vinci Research Kit)]] — deployment hardware for surgical scenarios
- [[π₀ (pi-0)]] — main competing system
- [[RT-2]] — source of the paradigm
- [[Open X-Embodiment]] — reference for cross-embodiment pretraining data
- [[NVIDIA]] — releasing organization
- [[Jensen Huang]] — company CEO, keynote presenter of the release
- [[Embodied Intelligence]] — core positioning of GR00T
- [[Behavior Foundation Model (BFM)]]
- [[DexMimicGen]]
- [[DreamDojo]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[RL Post-Training (for VLA)]]
- [[VIMA]]
- [[Whole-Body Control (WBC)]]

## Appears in

- [[GR00T N1 - An Open Foundation Model for Generalist Humanoid Robots]] (source card in the VLA lineage)
- [[DreamGen - Video World Models for Robot Learning]] (primary policy backbone + generalization baseline)
- [[Qwen-RobotManip (paper)]] (GR00T-N1.x / GR00T-MULTI as comparisons in OOD evaluation)
- [[Cosmos-H-Surgical]]
- [[Topic-by-Topic Survey Suite]]
- [[VLA Model Survey - An Action Tokenization Perspective]]
