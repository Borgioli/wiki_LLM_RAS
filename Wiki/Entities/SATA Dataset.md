---
type: entity
category: dataset
aliases:
  - SATA
  - SATA Dataset
domains:
  - Surgery Robotics
tags:
  - dataset
updated: 2026-11-30
sources: 3
---

**SATA Dataset** is a surgical video dataset curated by [[Cosmos-H-Surgical]] (NVIDIA Medtech), containing **2,447 expert-annotated surgical videos** covering **8 procedure types × 4 action categories**. It serves as the base corpus for the "surgical world model → real-robot VLA policy" data flywheel.

## Key facts

- **Scale**: 2,447 expert-annotated surgical videos
- **Coverage**: 8 procedure types × 4 action categories
- **Curator**: [[NVIDIA]] Medtech (the first step of [[Cosmos-H-Surgical]])
- **Use**: fine-tuning the Cosmos-Predict2.5 world model; downstream, used together with an [[Inverse Dynamics Model (IDM)]] to back out pseudo-kinematics and train [[GR00T N1]]-series [[Vision-Language-Action (VLA)]] policies
- **Positioning**: a community-reusable resource, targeting tasks such as needle pickup & hand-over

## Related

- [[Cosmos-H-Surgical]]
- [[NVIDIA]]
- [[Vision-Language-Action (VLA)]]
- [[Inverse Dynamics Model (IDM)]]
- [[SurgToolLoc Dataset]] — for contrast: a SurgWM corpus without action annotations
- [[World Model]]
- [[Open-H-Embodiment]] — ⚠️ **easily confused, see below**

> ⚠️ **Do not conflate with [[Open-H-Embodiment]] (clarified 2026-07-28)**: SATA is the set of 2,447 expert-annotated videos curated in the [[Cosmos-H-Surgical]] **paper**; Open-H is the community-built multi-embodiment benchmark (~26,500+ demonstrations, 32 datasets, 9 embodiments, ~4.9 million frames) used to train the **released model** Cosmos-H-Surgical-Simulator. The two are artifacts of different scope from the same project line. The model's card does not mention SATA at any point.
> **Checked (2026-07-28)**: after pulling the complete tree of the Open-H repository (76 leaf datasets / 26 institutions / 3 major categories), **SATA did not appear at any level**, and neither its dataset card nor its model card mentions it. The existing evidence therefore leans toward **SATA not being part of Open-H** (at least not under that name).

## Appears in

- [[Cosmos-H-Surgical]]
- [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] — the source of the BSA ontology of 10 basic action classes; the text states that SATA is "curated from BSA", and how this relates to the source datasets listed on this page remains to be verified
