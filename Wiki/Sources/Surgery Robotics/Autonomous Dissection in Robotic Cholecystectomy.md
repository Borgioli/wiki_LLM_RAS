---
type: source
aliases:
  - Autonomous Dissection in Robotic Cholecystectomy
  - UIC Auto-Dissection V2
domains: [Surgery Robotics]
source_path: "[[Notes_Autonomous Dissection in Robotic Cholecystectomy]]"
authors: Ki-Hwan Oh, Leonardo Borgioli, Miloš Žefran, Valentina Valle, Pier Cristoforo Giulianotti
venue: IROS 2025 (accepted); arXiv:2503.00666v2
date: 2025-03-01
tags: [surgical-automation, dissection, cholecystectomy, dvrk, bimanual-manipulation, instance-segmentation, keypoint-detection, deformable-tissue, uic, my-research]
updated: 2026-09-01
---

## TL;DR

The [[University of Illinois Chicago (UIC)|UIC]] group advances autonomous [[Cholecystectomy|cholecystectomy]] from **single-arm cauterization along an offline trajectory** to **bimanual closed-loop control**: the left-arm FBF first performs align → grasp → pull, drawing the gallbladder-liver boundary into an approximately straight line (criterion: boundary points deviate < 0.5 mm from the ideal straight line); the right-arm PCH then performs online dissection on the segmentation boundary, which is **updated in real time**, reselecting the next target from the new boundary each time it reaches a point (lookahead ≤ 1 cm; it terminates when no point > 1 mm can be found). The key change on the perception side is a new `liver bed` semantic class (the liver surface exposed after cauterization), so that multi-round dissection no longer breaks down because of appearance changes. On porcine ex vivo tissue, YOLO11l-seg + YOLO11l-pose cuts a single round of complete boundary dissection from **100.8 s in the prior work to 30.6 s**, with a boundary RMSE of 0.49 mm and a PCH travel distance of 52.2 mm. **The thing most worth remembering from the whole paper is not a number but a structural insight: rather than trying to model tissue deformation well, first use the other hand to physically eliminate the degrees of freedom of that deformation.**

## Key Contributions / Claims

- **Three changes map one-to-one onto three failures of the prior work** (V1): insufficient dataset variability → rebuild the dataset from [[CRCD Dataset]] videos; offline trajectory becoming inaccurate after energy application → switch to online target point selection; boundary lost after multiple rounds → add the `liver bed` class. The causal chain is **deformation → appearance change → segmentation failure → boundary loss → inability to proceed to the next round**.
- ⭐ **The left arm's job is to "create and maintain tissue tension", not to symmetrically do the same thing as the right.** This is a rare bimanual pipeline on the dVRK in which the division of labor between the two hands has physical meaning, and it can be directly absorbed by [[Imitation Learning|imitation learning]] as an action primitive of "establish the constraint first, then execute".
- **"Pulling into an approximately straight line" is a geometric proxy for a mechanical quantity**: the first-generation dVRK has no wrist force feedback, so measuring tension indirectly through boundary curvature (deviation < 0.5 mm) is a clever substitute. Moreover, this threshold is **parametrically coupled** with the 1 cm lookahead in §5: straight-line interpolated lookahead is safe only if the boundary has been pulled straight (not stated explicitly in the paper; this is the note author's inference).
- ⭐ **The real role of the new `liver bed` class is to bring the consequences of the robot's own actions back into the observable state space.** For a [[World Model|world model]], this amounts to acknowledging that **actions push observations outside the training distribution unless the post-action states are also included in the training distribution**.
- **No dedicated detector is trained for boundary extraction**: skeletonization ([[Instance Segmentation|mask]] → medial axis) → take the points on the right side of the skeleton as the boundary of interest → PCA yields a local coordinate frame for instrument alignment. A geometrically decidable condition replaces a "dissection line detector" that would require large amounts of data.
- ⚠️ **The attribution of the speedup is easy to misread**: going from Old to New, DT2 drops from 100.8 s → 32.4 s by **changing only the training data**; the YOLO11 combination then reaches 30.6 s. **The vast majority of the gain comes from the data + the newly added alignment/grasping module, not from the model architecture.**
- **The std is more persuasive than the mean**: the YOLO11 combination has the smallest standard deviation on all three metrics (0.02 / 4.2 / 1.3), showing that the improvement comes from **fewer failure modes**. The root-cause chain of high variance is insufficient keypoint accuracy + point cloud noise around the instrument → wrong tip position estimate → robot arm oscillation.
- **[[MaskDINO]] has the highest AP on gallbladder segmentation (99.0) yet is the slowest overall (55.4 s)**, a clean instance of "best per-class metric ≠ best closed-loop system". Both [[Detectron2|DT2-seg]] and MaskDINO struggle to distinguish liver from liver bed (the latter is, after all, the surface layer of the former).
- ⚠️ **The paper explicitly does not report task success rate or boundary coverage**, because the adaptively updated boundary has no fixed ground truth. This candor is more useful than any number: it points out that **an evaluation framework for this direction has not yet been established**, and that a comparative evaluation against surgeons must first be supplied with a credible success criterion.
- **The unaddressed capability gap is one the authors name themselves**: the clinically safer **hook-and-pull** (first hook and pull, then add energy if the tissue will not tear, which reduces energy damage to the liver → lowers the risk of postcholecystectomy syndrome) has not yet been implemented; moreover, all experiments are ex vivo porcine, with no bleeding, no perfusion, and no respiratory motion.

## Involves

- Entities: [[Kihwan Oh]] · [[Leonardo Borgioli]] · [[Milos Zefran]] · [[Pier Cristoforo Giulianotti]] · [[University of Illinois Chicago (UIC)]] · [[dVRK (da Vinci Research Kit)]] · [[da Vinci]] · [[CRCD Dataset]] · [[Segment Anything (SAM)]] · [[Detectron2]] · [[MaskDINO]] · [[ROS2]]
- Concepts: [[Cholecystectomy]] · [[Deformable Object Manipulation]] · [[Deformable Object Dynamics]] · [[Instance Segmentation]] · [[Surgical Tool Detection]] · [[6-DoF Pose Estimation]] · [[Point Cloud]] · [[Hand-Eye Calibration]] · [[Levels of Autonomy (LASR)]] · [[Imitation Learning]] · [[World Model]]

## Related sources

- [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]]: the **original video source** of this paper's new segmentation dataset; the resulting annotations were merged into [[Expanded CRCD]] and released publicly
- [[Kihwan Defence (Source Card)]]: a panorama of the same research line plus defense Q&A; ⭐ that card has independently recorded the same conclusion (**bimanual stabilization, rather than better trajectory planning**, brought ~100 s down to ~30 s)
- [[Sensory Glove-Based Surgical Robot User Interface]]: master-side work by the same group on the same platform, sharing with this paper the same self-built calibration that bypasses the SUJ
- [[Cosmos-Surg-dVRK]] · [[Cosmos-H-Surgical]]: the world model/VLA route on the same procedure; **this paper constitutes a strong non-learning baseline for them**: if PLWM cannot significantly outperform "pull taut + re-detect every frame" on the same task, then its predictive component has not earned its compute

> For details see the original: `source_path`. Local PDF [[Autonomous Dissection in Robotic Cholecystectomy.pdf]]. This card only provides synthesis and cross-references; it does not reproduce the full text.
