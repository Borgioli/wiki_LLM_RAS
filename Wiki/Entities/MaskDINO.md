---
type: entity
category: system
aliases: [MaskDINO, Mask DINO, Mask-DINO]
domains: [Surgery Robotics, Robotics]
tags: [entity, instance-segmentation, transformer, detr, perception-stack]
updated: 2026-09-01
sources: 3
---
**MaskDINO** (Li, Zhang, Xu, Liu, Zhang, Ni, Shum, 2022) is a model that unifies object detection and segmentation within a single **[[Transformer]] / DETR-family** framework. Along this thread of the vault, it is the step where [[Kihwan Oh]]'s group moved its perception stack from CNNs ([[Detectron2|Mask R-CNN]]) to transformers, and it is also the **largest single measurable source of gain** in [[Expanded CRCD]].

## Key Facts

- ⭐ **Net architectural gain on the same data and test set**: [[Expanded CRCD]] used the same training set and evaluated on 5,520 independent images from participant C. Pig liver AP(Seg.): **[[Detectron2|DT2-Seg]] 68.4 → MaskDINO 90.0**; gallbladder: **67.8 → 84.1**; on the detection-box side, pig liver went 63.2 → 91.2. **The absolute gain from this step is even larger than that from the step of "expanding the data 35-fold".**
- **The qualitative difference is closer to downstream needs than AP is**: DT2-Seg **has difficulty isolating instruments from tissue**, whereas MaskDINO can precisely filter out surgical instruments, and **the boundary between the two tissues is more accurate and less noisy**. In autonomous dissection this is not rhetoric: what the control loop consumes is precisely the liver-gallbladder boundary (nearest neighbors between the two mask classes + disparity peak → trajectory points), and **noise on the mask boundary translates directly into target-point jitter, which then becomes robot arm oscillation**.
- **Training recipe for small datasets** ([[Expanded CRCD]] §IV-B, directly reusable): base learning rate raised to **0.0004**, decayed at **1000 / 2000 steps**; **16 images per batch**, only **3000** total iterations, because this dataset is very small relative to COCO. All other parameters are default.
- ⚠️ **Best per-class metric ≠ best closed-loop system**: in the comparison in [[Autonomous Dissection in Robotic Cholecystectomy|IROS 2025]], MaskDINO had the highest AP on gallbladder segmentation (99.0) **yet was the slowest overall (55.4 s)**, and was ultimately not selected. This is the cleanest example along this thread of "what to look at when choosing a model": the criterion is end-to-end duration and variance, not single-class AP.
- **Shared difficulty**: both DT2-Seg and MaskDINO **struggle to distinguish liver from `liver bed`** (the latter being simply the surface layer of the former after cauterization).

## Related

- [[Transformer]] · [[Detectron2]] (the CNN baseline compared against) · [[Segment Anything (SAM)]] · [[Track Anything]]
- [[Instance Segmentation]] · [[Surgical Tool Detection]] · [[Point Cloud]]
- [[Kihwan Oh]] · [[CRCD Dataset]] · [[University of Illinois Chicago (UIC)]] · [[dVRK (da Vinci Research Kit)]]

## Appears in

- [[Expanded CRCD]] -- the main arena: pushed pig liver AP(Seg.) from 68.4 to 90.0 on the same data and test set
- [[Autonomous Dissection in Robotic Cholecystectomy]] -- included in the comparison as a candidate perception backbone; highest single-class AP but slowest end to end, so it was not selected
