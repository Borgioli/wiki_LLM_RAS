---
type: entity
category: dataset
aliases:
  - JHU-ISI Gesture and Skill Assessment Working Set
  - JIGSAWS dataset
  - Surgical skill assessment dataset
domains:
  - Surgery Robotics
tags:
  - dataset
  - skill-assessment
  - gesture-recognition
  - dVRK
  - JHU
  - foundational
updated: 2026-09-01
sources: 4
---

JIGSAWS (JHU-ISI Gesture and Skill Assessment Working Set) is a **dataset for surgical activity and skill assessment** released jointly by [[Johns Hopkins University]] ([[LCSR (Laboratory for Computational Sensing and Robotics)|LCSR]]/CIRL) and [[Intuitive Surgical]]. It is one of the longest-used and most standardized public datasets in surgical data science.

> ℹ️ **Provenance**: This page was compiled from public material (the dataset homepage and secondary reviews); **the original paper has not been read in full**. The authors include Gao, Swaroop Vedula, [[Gregory Hager]] and others; the publication year/venue has not been verified. For a close reading, it is recommended to run `paper-notes-builder` and then convert the result into a source card.

## Key facts

- **Collection**: On the [[da Vinci]] system, **8 surgeons of differing skill levels** each performed **5 repetitions** of 3 basic tasks.
- **Three tasks**: **suturing · knot-tying · needle-passing** — all standard components of surgical skills training curricula.
- **Data**: kinematics (**30 Hz, 76-dimensional**) collected via the da Vinci API + endoscopic video.
- **Two levels of annotation**:
  - **Gesture level** (gesture / atomic activity segments): manually annotated by a senior cardiac surgeon using a **vocabulary of 15 gestures**;
  - **Skill level**: global rating score.
- **⭐ Standardized cross-validation protocols**: **LOSO** (Leave-One-Supertrial-Out) and **LOUO** (Leave-One-User-Out). The latter requires models to generalize to **operators they have never seen**, and is one of the dataset's most valuable methodological legacies.
- Hosted at `cirl.lcsr.jhu.edu`, i.e. under [[LCSR (Laboratory for Computational Sensing and Robotics)|LCSR]].

## ⭐ Why it is the missing link in this vault

This wiki had previously jumped straight from [[Surgical Data Science]] (the 2017 agenda paper) to the wave of world-model work such as [[Cosmos-H-Surgical]] / [[Cosmos-Surg-dVRK]], **leaving out the line of surgical skill assessment** in between. JIGSAWS is exactly that link, and what it left behind is still being inherited today:

1. **It set the task vocabulary of this field**. The three tasks of suturing / knot-tying / needle-passing have since recurred in:
   - the four tabletop tasks of [[Cosmos-Surg-dVRK]] (needle pickup · handover · **throw** · **knot tying**)
   - the tasks in the [[Cosmos-H-Surgical]] paper (needle pickup & hand-over)
   - the 7 datasets from [[Hamlyn Centre]] in [[Open-H-Embodiment]] (**suturing_1/2 · knot_tying** · needle_grasp_and_handover · …), the 8 from UBC (**suturing · knottying · needlepassing** …), obuda's needlethreading, etc.
   > In other words, surgical world models in 2026 are still being evaluated on **the same task vocabulary**. This makes comparison convenient, but it also warrants caution: **the task vocabulary itself may have become an unexamined inductive bias**.
2. **It wrote the "evaluation protocol" into the dataset**. Splits such as LOSO / LOUO, which explicitly require cross-operator generalization, are of a piece with the four axes summarized on this wiki's [[Policy Evaluation]] page (especially the "correlation validation metrics" and the idea of cross-institution OOD) — the surgical field has a tradition of valuing **evaluation rigor**, which did not begin only in the world-model era.
3. **It is the tangible product of the [[Gregory Hager]] line of work**: the middle segment of perception → **modeling** → decision in the SDS agenda was already backed by a dataset well before the agenda paper.

## Related

- [[Johns Hopkins University]] · [[LCSR (Laboratory for Computational Sensing and Robotics)]] · [[Intuitive Surgical]]
- [[Gregory Hager]] · [[Swaroop Vedula]] — authors
- [[dVRK (da Vinci Research Kit)]] · [[da Vinci]] — lineage of the collection platform
- [[Surgical Data Science]] — the agenda; this dataset is an early tangible product of its modeling segment
- [[Surgical Phase Recognition]] — direct downstream task
- [[Open-H-Embodiment]] · [[CRCD Dataset]] · [[SATA Dataset]] — successor surgical datasets
- [[Policy Evaluation]] — LOSO/LOUO share the same roots as its concern for "cross-institution/cross-environment generalization"

## Appears in



> 📌 To do: following the ⭐ section above, connect this page to the lineage narrative of the PLWM survey (`Notes - Predictive Latent World Models`); that card should then link back to this page.
- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]] — CRCD's most direct benchmark counterpart and target of criticism: although JIGSAWS has suturing / knot-tying, these are toy experiments that **do not act on real tissue**
- [[Expanded CRCD]] — a reference point in the side-by-side comparison: JIGSAWS has kinematics but **no ECM information, its procedures are ex vivo toy tasks, and it has no pedal data**
MiDAS - Multimodal Data Acquisition for RAMIS — a precedent for gesture-level annotation; this is precisely the layer that MiDAS criticizes CRCD for lacking
- [[Semantic-Coupled Perception for Autonomous Laparoscope Control|Semantic-coupled autonomous laparoscope control]] — the suturing subset is used for phase recognition and tracking evaluation
