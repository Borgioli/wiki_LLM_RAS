---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_SurgFUTR- State-Change Learning for Prediction of Future Events in Endoscopic Vid]]"
authors: Saurav Sharma, Chinedu Innocent Nwoye, Didier Mutter, Nicolas Padoy
venue: arXiv preprint (in submission)
date: 2025-10-14
tags: [surgical-anticipation, pretraining, phase-recognition, unified-framework]
updated: 2026-10-16
aliases: [SurgFUTR]
---
## TL;DR

A unified pretraining framework for "semantic prediction of the surgical future" that unifies short-horizon and long-horizon surgical prediction into a four-class state-change classification (Continuity / Discontinuity / Onset / Background). Through teacher-student distillation, the model can infer the future state from the current clip alone. The accompanying SFPBench benchmark covers 5 tasks × 4 datasets × 3 surgery types; SurgFUTR-TS consistently outperforms baselines such as VideoMAEv2, EndoViT, and SurgeNetXL on all tasks, and cross-procedure transfer from cholecystectomy → gastric bypass is validated.

## Key Contributions / Claims

- First to unify surgical prediction at all time scales under a "state-change classification" formulation
- ActDyn module: a centroid transition matrix that explicitly models semantic state evolution
- SFPBench provides the community with a complete benchmark of 4 datasets × 5 tasks
- Short-horizon cystic triplet prediction improves by 6 pp mAP, which has direct value for clinical early warning

## Related Items

- Entities: [[University of Strasbourg]] · [[IHU Strasbourg]] · [[Nicolas Padoy]]
- Concepts: [[Surgical Anticipation]] · [[State-Change Learning]] · [[Teacher-Student Distillation]] · [[Sinkhorn-Knopp Clustering]] · [[Surgical Phase Recognition]] · [[SFPBench]] · [[Transformer]] · [[Human Data]]
- [[Cholecystectomy]]

## Related sources

- [[Cosmos-H-Surgical]] · [[Surgical Vision World Model (SurgWM)]] · [[Notes - Predictive Latent World Models]] · [[Background Roadmap - PLWM Getting-Started Roadmap]] (cites this work)
- [[SurgCast]] — likewise abandons "directly predicting pixels", but reduces dimensionality in a different direction: SurgFUTR reduces to **state changes**, while SurgCast reduces to **instrument skeletons + derived kinematics**

> See the original text for details.
