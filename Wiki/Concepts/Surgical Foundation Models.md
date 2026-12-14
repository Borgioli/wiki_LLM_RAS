---
type: concept
aliases:
  - Surgical Foundation Model
  - Large Surgical Model
domains:
  - Surgery Robotics
tags: []
updated: 2026-11-30
sources: 8
---

**Surgical Foundation Models** are general-purpose models that are pretrained on large-scale surgical video/multimodal data and can be transferred to a variety of downstream surgical tasks (phase recognition, tool detection, triplet recognition, skill assessment, future prediction, etc.). They bring the paradigm of general foundation models ([[World Model]], video self-supervision, [[Vision-Language-Action (VLA)]]) into the surgical domain, in an attempt to alleviate the scarcity of surgical data and the difficulty of generalizing across procedure types.

## Why It Matters

Surgical AI has long been hampered by small, fragmented datasets and task-specific models. Surgical foundation models aim to "pretrain once, use everywhere": EndoViT, SurgeNetXL and others perform self-supervised pretraining on surgical video; [[SurgFUTR]] uses a unified [[State-Change Learning]] pretraining framework to cover 5 classes of prediction tasks and validates cross-procedure transfer from cholecystectomy → gastric bypass; [[SurgWM (Surgical Vision World Model)]] and [[Cosmos-H-Surgical]] push surgical world models toward data flywheels and real-robot policies. Whether they can scale to sufficient size and diversity while meeting clinical verifiability requirements is the core open question in this direction.

## Variants / Lineage

- **Video self-supervised pretraining**: VideoMAEv2, EndoViT, SurgeNetXL.
- **Surgical world models**: [[SurgWM (Surgical Vision World Model)]], [[Cosmos-H-Surgical]].
- **Unified prediction pretraining**: [[SurgFUTR]] / [[SFPBench]].

## vs.

- **vs. general foundation models**: surgical foundation models are constrained by data scale, privacy and procedure-type heterogeneity, and are far smaller than internet-scale LLM/video models.
- **vs. task-specific models**: the latter solve only one task and are not transferable; foundation models pursue reuse across tasks/procedure types.

## Related

- [[World Model]]
- [[SurgFUTR]]
- [[SurgWM (Surgical Vision World Model)]]
- [[Cosmos-H-Surgical]]
- [[Vision-Language-Action (VLA)]]
- [[Surgical Skill Assessment]]
- [[Sim-to-Real Transfer]]
- [[Pier Cristoforo Giulianotti]]

## Appears in

- [[Lit Review - Autonomous Surgery Robotics]]
- [[InnerLogic-Surg]] -- an open-source surgical encoder (ViT-S/B/L) obtained by continued pretraining of DINOv3; across 20 linear probing items ViT-L wins all of them, but many by very small margins
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] -- video-level JEPA trained from scratch (ViT-L, 348 h of public data, 1 fps), ranking first on all 17 frozen-probe items; on polyp segmentation it is only 0.1–1.7 points higher than its GVS teacher DINOv3
- [[SurgSigma - A Spectrum of Large-Scale Multimodal Data and Foundation Models for Surgical Intelligence|SurgΣ]] — the SurgΣ-DB multimodal data foundation (23 datasets under a unified schema) + four models: BSA / SurgVLM / Surg-R1 / Cosmos-H-Surgical
