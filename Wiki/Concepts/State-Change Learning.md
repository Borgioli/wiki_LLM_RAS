---
type: concept
aliases:
  - State Change Learning
  - State-Change Classification
domains:
  - Surgery Robotics
tags: []
updated: 2026-06-08
sources: 2
---

**State-Change Learning** is the unified formulation for surgical future prediction proposed by [[SurgFUTR]]: it unifies short-horizon and long-horizon surgical prediction into a **four-class temporal state-change classification** - Continuity / Discontinuity / Onset / Background. Looking only at the current clip, the model has to predict how the semantic state will change relative to the future, thereby turning "future prediction" into a unified classification problem.

## Why It Matters

Surgical prediction tasks have historically been fragmented (phase anticipation, triplet prediction, and remaining-time estimation each use their own methods). State-change learning covers all time scales with a single formulation and is the methodological core of [[SurgFUTR]] (with its accompanying [[SFPBench]] benchmark: 5 tasks × 4 datasets × 3 procedure types). It uses [[Teacher-Student Distillation]] to let the student model infer future states from the current clip alone, and uses the centroid transition matrix of the ActDyn module to explicitly model semantic state evolution; short-horizon cystic triplet prediction improves by about 6 pp mAP, which has direct value for clinical early warning.

## Variants / Lineage

- **Four-state classification**: Continuity / Discontinuity / Onset / Background (the core of [[SurgFUTR]]).
- **ActDyn module**: a centroid transition matrix models transitions between states.
- Combined with [[Sinkhorn-Knopp Clustering]] for online semantic clustering and [[Teacher-Student Distillation]] for inference without future frames.

## vs.

- **vs. [[Surgical Phase Recognition]]**: phase recognition predicts the current phase; state-change learning predicts **changes in the future semantic state**.
- **vs. [[Surgical Anticipation]] (broad sense)**: state-change learning is one specific formulation that unifies anticipation as classification.

## Related

- [[SurgFUTR]]
- [[SFPBench]]
- [[Teacher-Student Distillation]]
- [[Sinkhorn-Knopp Clustering]]
- [[Surgical Anticipation]]
- [[Surgical Phase Recognition]]
- [[Nicolas Padoy]]

## Appears in

- [[SurgFUTR]]
