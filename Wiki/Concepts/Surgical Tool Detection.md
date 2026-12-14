---
type: concept
aliases:
  - Surgical Tool Detection
  - Surgical Tool Detection/Localization
  - Surgical Tool Localization
  - Tool Presence Detection
domains:
  - Surgery Robotics
tags:
  - surgical-perception
updated: 2026-10-16
sources: 12
---

**Surgical Tool Detection / Localization** is the task of identifying, from surgical video, which instruments are in the frame (tool presence, multi-label classification) and locating them (bounding box / segmentation). It is the perceptual foundation of surgical scene understanding.

## Why it matters

It is the lowest-level perception in the "surgical scene understanding → autonomy" chain: a robot must first understand "which instruments are present, where they are, and which step is being performed" before world models/PLWM can learn dynamics on top of it. The core pain point is **weak supervision**: instrument presence labels can be obtained automatically and for free from robotic system data (which tool is mounted on which arm), but bounding boxes rely on human annotation and are extremely expensive. The four-year leaderboard of [[SurgToolLoc (SurgVU Challenges)]] shows that purely weakly supervised detection has long been capped at mAP≈0.5.

## vs.

- **vs. [[Surgical Phase Recognition]]**: Tool detection is a **spatial** problem (what is in the frame and where), while phase recognition is a **temporal** problem (which step of the procedure is currently underway). The two are highly complementary and are often learned jointly in the same workflow: which instrument appears is itself a strong feature of the phase.
- **vs. [[Surgical Action Triplet]]**: The triplet ⟨instrument, verb, target⟩ connects the instrument slot of this page to an action and the object acted upon. The progression in granularity is: tool presence → tool localization → action triplet → phase.
- **vs. general object detection**: What is special about the surgical domain is the **asymmetry of weak supervision**: instrument presence labels can be obtained automatically and for free from robotic system data (which tool is mounted on which arm), yet bounding boxes require human annotation and are extremely expensive. This asymmetry has shaped the methodology of the entire field, and general detection has no corresponding structure.
- **vs. [[Instance Segmentation]]**: Detection gives boxes, segmentation gives per-pixel masks. In surgical scenes, instruments are slender and often occlude one another, and boxes overlap so heavily that they are nearly uninformative, so segmentation is more necessary in this domain than in general scenes.

## Related

- [[Surgical Phase Recognition]]
- [[SurgToolLoc Dataset]]
- [[Convolutional Neural Network]]
- [[Nicolas Padoy]]
- [[Cholecystectomy]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Segment Anything (SAM)]]
- [[Self-Supervised Learning]]
- [[Joint Compatibility Branch and Bound (JCBB)]]

## Appears in

- [[SurgToolLoc (SurgVU Challenges)]]
- [[EndoNet (Cholec80)]]
</content>
- [[Expanded CRCD]] -- FBF / PCH keypoint annotations; ⚠️ DT2-Kpt metrics are exactly identical to those of the previous work, with no visible gain on the keypoint side
- [[SurgCast]] -- current-frame keypoints are supplied by offline per-frame SurgPose detection; this link has not been stress-tested and is the most likely first point of failure in the whole chain
SurgPose - Articulated Robotic Surgical Tool Pose Estimation -- an articulated instrument keypoint dataset with about 120K instrument instances / 60K annotated frames
SurgRIPE Challenge - Surgical Robot Instrument Pose Estimation -- instrument 6DoF pose rather than 2D detection; ⚠️ all methods must be retrained for every new instrument
- [[Swin-TTE YOLO-Guided Phase Recognition (Cholec80)|Swin-TTE]] (2026-10 arXiv: Swin-T + 12-frame temporal Transformer + causal mode smoothing; acc 92 % on Cholec80 61–80, baselines copied as reported, test sets differ)
