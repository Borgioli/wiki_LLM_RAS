---
type: entity
category: dataset
aliases:
  - SurgToolLoc
  - SurgToolLoc-2022
  - SurgVU
  - SurgVU Dataset
domains:
  - Surgery Robotics
tags:
  - dataset
updated: 2026-11-20
sources: 4
---

**SurgToolLoc Dataset** is a laparoscopic surgical video dataset released by the MICCAI 2022 SurgToolLoc Challenge. It was originally intended for **surgical tool detection and localization**, and provides a large number of robotic surgery video clips **without kinematic/action annotations**.

## Key facts

- **Source**: MICCAI 2022 SurgToolLoc Challenge
- **Content**: laparoscopic robotic surgery videos with tool presence/location annotations, **without synchronized kinematic labels**
- **Use in world models**: serves as training corpus for [[SurgWM (Surgical Vision World Model)]] — precisely because it has no action annotations, it fits the [[Action-Free Training]] paradigm, in which the model learns [[Latent Action Model]] latent actions from video on its own
- **Generation setup**: SurgWM is trained on it to generate 9 subsequent video frames (at roughly 120×180 resolution)

## Related

- [[SurgWM (Surgical Vision World Model)]]
- [[Action-Free Training]]
- [[University of Aberdeen]]
- [[SATA Dataset]] — also a surgical world model corpus (but with expert annotations/action alignment)
- [[Cosmos-H-Surgical]]
- [[Intuitive Surgical]] — dataset host / challenge publisher
- [[da Vinci]] — real-robot acquisition platform
- [[Surgical Tool Detection]] — the dataset's main task

## Appears in

- [[Surgical Vision World Model (SurgWM)]]
- [[SurgToolLoc (SurgVU Challenges)]] (summary report of the 2022–2025 challenges + the SurgVU extension)
- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer]] (action transfer evaluation: two time segments of each 30-second clip are paired as source / target, so the "cross-scene" aspect is rather weak)
