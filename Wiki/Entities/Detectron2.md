---
type: entity
category: system
aliases: [Detectron2, DT2, DT2-Seg, DT2-Kpt]
domains: [Surgery Robotics, Robotics]
tags: [entity, instance-segmentation, keypoint-detection, mask-rcnn, meta, perception-stack]
updated: 2026-09-01
sources: 3
---
**Detectron2** is [[Meta AI]]'s object detection / instance segmentation library, based on **Mask R-CNN**. Its role in this line of work within this vault is well defined: it is the **first-generation perception backbone of the [[Kihwan Oh]] group's autonomous dissection pipeline**, handling two tasks at once -- [[Instance Segmentation|instance segmentation]] of tissue and keypoint detection on instruments. To avoid confusion, the papers denote the two as **DT2-Seg** and **DT2-Kpt** respectively.

## Key Facts

- **The selection criterion was speed, not accuracy**: BioRob 2024 states explicitly that the pretrained **Mask R-CNN R50-FPN** was chosen because it had "the fastest inference among several models of similar performance" -- since it has to fit into the real-time closed loop of [[Position-Based Visual Servoing (PBVS)|PBVS]].
- **The performance of the two heads is severely asymmetric**. Keypoints are extremely accurate (LND 99.0 / PCH 98.4 / FBF 94.6 AP), whereas tissue segmentation is uneven: **porcine liver has a detection box AP of 97.4 but a segmentation AP of only 37.5**. Put as an actionable judgment -- **the model knows where the liver is but cannot draw its boundary accurately, and the boundary is precisely what this pipeline outputs**. At the time, the system was propped up by the high-accuracy mask on the gallbladder side at 94.3; once the gallbladder also changes color, there is no redundancy.
- **Changing the data recovers half of it**: with the same DT2-Seg architecture, after switching the training set from "a single liver specimen" to the roughly 55,000 annotated images of [[Expanded CRCD]], porcine liver AP(Seg.) rose from **37.5 → 68.4**.
- ⭐ **But changing the architecture recovers more**: on the **exact same** training set, [[MaskDINO]] pushes it further to **90.0**. Qualitatively, DT2-Seg **has difficulty isolating the instruments from the tissue**, while MaskDINO can filter out the instruments precisely, with less noise at the tissue boundary. This comparison is the direct answer, within this line of work, to "should one expand the data first or change the model first?".
- **The keypoint side, however, never moved**: the two DT2-Kpt rows in Table V of [[Expanded CRCD]] (FBF 77.1/94.6, PCH 74.2/98.4) are **identical** to those in Table III of BioRob 2024, even though the volume of keypoint annotations grew by an order of magnitude. The paper states that it did retrain the model, so one cannot claim it was "not retrained", but **the keypoint side indeed showed no visible gain** -- this is the background to [[Autonomous Dissection in Robotic Cholecystectomy|IROS 2025]] replacing the keypoint model altogether with **YOLO11l-pose**.
- **It was ultimately replaced because of variance rather than the mean**: in the IROS 2025 comparison, the standard deviations of both duration and path length for the DT2 combination were significantly larger than for the YOLO11 combination. The root-cause chain was **insufficient keypoint accuracy + point cloud noise around the instruments → wrong tip position estimate → robot arm oscillation**.

## Related

- [[Meta AI]] · [[Segment Anything (SAM)]] (upstream annotation engine, not the same stage) · [[MaskDINO]] (alternative architecture for the same task) · [[Track Anything]]
- [[Instance Segmentation]] · [[Surgical Tool Detection]] · [[6-DoF Pose Estimation]] · [[Position-Based Visual Servoing (PBVS)]]
- [[Kihwan Oh]] · [[Milos Zefran]] · [[University of Illinois Chicago (UIC)]] · [[CRCD Dataset]] · [[dVRK (da Vinci Research Kit)]]

## Appears in

- [[Expanded CRCD]] -- serves as the comparison baseline for MaskDINO (DT2-Seg) and as the keypoint model that was not updated (DT2-Kpt)
- [[Autonomous Dissection in Robotic Cholecystectomy]] -- appears as the "Old / New" baseline and is ultimately replaced by the YOLO11 combination
