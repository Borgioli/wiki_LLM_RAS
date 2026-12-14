---
type: entity
category: lab
aliases:
  - NVIDIA GEAR
  - GEAR Lab
  - NVIDIA GEAR Lab
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-06-23
sources: 2
---

An embodied AI research lab under [[NVIDIA]] (GEAR = Generalist Embodied Agent Research), led by Linxi "Jim" Fan and Yuke Zhu, studying general-purpose robot foundation models, world models, and synthetic data. [[DreamGen - Video World Models for Robot Learning|DreamGen]] (using video world models as a large-scale synthetic data engine) comes from this lab and shares its origins with the [[GR00T N1]] humanoid policy work.

## Key facts

- **DreamGen** (2025): a 4-step pipeline ([[LoRA]] fine-tuning of a video [[World Model]] → rollout of [[Neural Trajectories|dreams]] → [[Inverse Dynamics Model (IDM)|IDM]] / [[Latent Action Model|LAPA]] pseudo-labeling → policy training) that enables a policy to unlock entirely new behaviors with zero real-robot data.
- **GR00T N1**: an open-source humanoid robot foundation policy, and the policy backbone that gains the most from DreamGen.
- Collaborates with multiple universities (University of Washington / KAIST / UCLA / UCSD / CalTech, etc.).

## Related

- [[NVIDIA]] — parent company
- [[GR00T N1]] — humanoid policy foundation model of the same origin
- [[World Model]] — core component of DreamGen
- [[Neural Trajectories]] — the dream data concept proposed by DreamGen
- [[Cosmos-H-Surgical]] — downstream surgical work that inherits the DreamGen paradigm
- [[Behavior Foundation Model (BFM)]]
- [[DexMimicGen]]
- [[DreamDojo]]
- [[Eureka]]
- [[VIMA]]
- [[Voyager]]
- [[Whole-Body Control (WBC)]]

## Appears in

- [[DreamGen - Video World Models for Robot Learning]]
