---
type: concept
aliases:
  - Surgical Phase Recognition
domains:
  - Surgery Robotics
tags: []
updated: 2026-11-20
sources: 17
---

**Surgical Phase Recognition** is the task of automatically identifying, from surgical video (or kinematic data), which semantic phase the surgical workflow is currently in, for example "dissection of Calot's triangle", "clipping the bile duct", "gallbladder resection", or "irrigation" in cholecystectomy. Phase labels are usually annotated along the timeline by expert surgeons, which yields a temporal classification task.

## Why It Matters

Surgical phase recognition is a fundamental upstream task for surgical scene understanding and directly affects several high-value downstream applications:
- **Autonomous control assistance**: once the current phase is known, the robot can automatically switch to the appropriate motion mode or safety constraints.
- **Surgical report generation**: automatically filling in the temporal structure of operative records.
- **[[Surgical Anticipation]]**: predicting future phases or actions on top of phase recognition; one of the core tasks of [[SurgFUTR]].
- **Dataset construction**: providing phase-level label alignment for [[Inverse Dynamics Model (IDM)]] or [[World Model]].

Representative datasets: **CholecT50** (triplet annotations for cholecystectomy) and **GraSP** (surgical gestures + phases).


## Prerequisites

- [[Transformer]] → [[Surgical Data Science]] → (this concept)

⚠️ This and [[Surgical Data Science]] are **prerequisites of each other, depending on where you come from**: if you enter from the engineering side, do the concrete task on this page first and then read the overview; if you enter from the domain side, do the reverse. This vault records both paths, because this is indeed one of the earliest tasks in surgical AI to be made to work, and also the one most often reused as an upstream module.

## Variants / Lineage

- **Phase Recognition**: takes video frames (or clips) as input and outputs discrete phase labels; essentially temporal classification.
- **Step Recognition**: finer-grained than phases, usually further subdividing the operative steps within a phase.
- **Surgical Tool Detection/Segmentation**: highly complementary to phase recognition and often learned jointly in the same workflow; [[YOLOv8]] is a commonly used backbone for tool detection.
- **[[Surgical Anticipation]]**: not only recognizes the present but also predicts future phases or action sequences; [[SurgFUTR]] has made progress in this direction using a Transformer.
- **Online vs. offline recognition**: offline methods can model the complete video bidirectionally; online methods can only use past information and face stricter real-time requirements.

## vs.

- **vs. [[Surgical Anticipation]]**: Phase Recognition is a posteriori recognition (which phase the current frame is in); Anticipation is forward-looking prediction (which phase will be entered / which action will occur). The two usually share a feature extraction backbone but have different prediction heads.
- **vs. general video action recognition**: surgical video has highly specialized semantics, monotonous camera motion (usually no cuts), and class imbalance (some phases are extremely short), so it requires domain-specific design.

## Related

- [[Surgical Anticipation]]
- [[SurgFUTR]]
- [[Imitation Learning]]
- [[Inverse Dynamics Model (IDM)]]
- [[World Model]]
- [[Transformer]]
- [[YOLOv8]]
- [[dVRK (da Vinci Research Kit)]]
- [[CRCD Dataset]]
- [[Nicolas Padoy]]
- [[Levels of Autonomy (LASR)]]
- [[Cholecystectomy]]

## Appears in

- [[SurgFUTR]]
- [[EndoNet (Cholec80)]] (Cholec80 defines the 7-phase annotation)
- [[CholecT50 (Data Splits and Metrics)]]
- [[SurgToolLoc (SurgVU Challenges)]] (SurgVU 2024 task recognition)
- [[Surgical Data Science]] (a core subtask of context-aware assistance)
MiDAS - Multimodal Data Acquisition for RAMIS -- multimodal comparison for gesture-level recognition; ⚠️ with small samples, image-only Acc is just 0.40–0.48, far below kinematics
- [[SRT-H (paper)]] — the task instructions of the high-level policy are essentially online phase recognition (17 classes, Acc 97 %), and it predicts the phase 0.5 s ahead
- [[Semantic-Coupled Perception for Autonomous Laparoscope Control|Semantic-coupled autonomous laparoscope holding]] -- phase recognition in turn constrains tracking: the phase determines the entity relations (static / grasp-bound), reducing MPE under occlusion by 73–81 %
- [[Swin-TTE YOLO-Guided Phase Recognition (Cholec80)|Swin-TTE]] (2026-10 arXiv: Swin-T + 12-frame temporal Transformer + causal mode smoothing; acc 92 % on Cholec80 61–80, baseline numbers copied as is, test sets differ)
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] (ranks first with frozen probes on all 7 workflow datasets; also uses "predict future clip representations, then classify the phase" to validate out-of-view prediction, but lacks a phase-continuation control)

## Next

- [[Surgical Anticipation]] -- from "which phase are we in now" to "which phase will come next"; same shared backbone, different prediction head.
- [[World Model]] -- a more radical shift: instead of predicting discrete labels, predict the future scene itself.
- [[Levels of Autonomy (LASR)]] -- the downstream use of phase recognition: automatically switching motion modes and safety constraints is only possible once the current phase is known.
