---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Semantic-Coupled Perception Framework for Autonomous Laparoscope Control]]"
url: https://arxiv.org/abs/2610.34128
authors: Enduo Zhao, Fangzhou Li, Yujie Zhu, Sicheng Lu, Fang Chen, Longfei Ma, Hongen Liao
venue: Submitted to IEEE RA-L; arXiv 2610.34128v1 (8 pages)
date: 2026-10-25
tags: [autonomous-camera-control, laparoscope, phase-recognition, visual-tracking, rcm, tsinghua, sjtu]
updated: 2026-11-08
aliases: [Semantic-Coupled Laparoscope Control, Semantically Coupled Autonomous Laparoscope Holding]
---
> In-depth note: [[Notes_Semantic-Coupled Perception Framework for Autonomous Laparoscope Control]] · PDF: [[Semantic-Coupled Perception Framework for Autonomous Laparoscope Control.pdf]]

## TL;DR

Work from Tsinghua and Shanghai Jiao Tong University (Hongen Liao's group) on autonomous laparoscope holding. Previous methods either follow the instruments or use the surgical phase to decide where to look, but detection and tracking are themselves decoupled from the phase. This paper connects the two into a closed loop, with the following pipeline:

1. **Observation**: YOLOv8 detection plus point tracking.
2. **Removing camera motion**: a 2D homography is estimated from the entities not currently being manipulated, and the motion of the camera itself is removed.
3. **Phase recognition**: a TCN recognizes the [[Surgical Phase Recognition|surgical phase]] from a window of compensated kinematics.
4. **Imposing relational constraints by phase**: inactive entities are treated as stationary; a grasped object keeps a fixed relative position to the active instrument, which is used to maintain the target state under occlusion.
5. **Control**: with the centroid of the active entities as the field-of-view target, an event-triggered controller under [[Remote Center of Motion (RCM)|RCM]] constraints drives the [[iiwa]] that holds the laparoscope.

## Key Contributions / Claims

- Ablation: with semantic coupling added, the tracking error (MPE) on SAR-RARP50, Peg Transfer and [[JIGSAWS]] drops from 9.4, 36.9 and 21.3 px to 2.5, 7.1 and 4.2 px, respectively.
- Phantom experiments: 4 operators, 5 trials each, N=20 per task for each condition. Compared with a fixed field of view, the number of times the target leaves the outer ring of the view falls from 12.3 to 7.1 (Peg Transfer) and from 14.8 to 7.6 (suturing).
- ⚠️ (note author) The paper says "nearly halved", but Peg Transfer actually drops by 42 %. Compared with the tracking-based baseline, camera path length is shortened by 30–40 %, and latency rises from 64.8 ms to 75.2 ms.
- ⚠️ (note author) Several points are not clearly explained:
  - the relational constraints for each task are manually hard-coded;
  - the control law, window length and test set size are not in the main text, and the supplementary material is not attached to the PDF;
  - the experimental datasets do not include Cholec80.

## Related Items

- Entities: [[Tsinghua University]] · [[YOLOv8]] · [[JIGSAWS]] · [[iiwa]]
- Concepts: [[Surgical Phase Recognition]] · [[Remote Center of Motion (RCM)]] · [[Position-Based Visual Servoing (PBVS)]] · [[Kalman Filter]]

## Related sources

- [[Revisiting Distribution Matching for State-to-Vision Policy Distillation]]: a paper on laparoscopic autonomy tasks from the same batch; Peg Transfer also appears there.
- [[EndoNet (Cholec80)]]: cited in the motivation section of this paper as the starting point for phase recognition.
- [[Swin-TTE YOLO-Guided Phase Recognition (Cholec80)|Swin-TTE]]: YOLO + phase recognition work from the same batch, but the phase is used only for display and does not enter the control loop
