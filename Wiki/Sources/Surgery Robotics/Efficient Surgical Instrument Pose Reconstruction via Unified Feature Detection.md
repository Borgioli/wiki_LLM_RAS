---
type: source
aliases:
  - Efficient Surgical Robotic Instrument Pose Reconstruction in Real World Conditions Using Unified Feature Detection
  - Unified Feature Detection (Liang 2025b)
  - Instrument pose reconstruction with a unified feature detector
domains: [Surgery Robotics]
source_path: "[[Notes_Efficient Surgical Robotic Instrument Pose Reconstruction in Real World Conditions Using Unified Feature Detection]]"
authors: Zekai Liang, Kazuya Miyata, Xiao Liang, Florian Richter, Michael C. Yip
venue: arXiv preprint (arXiv:2510.03532v1; v1 does not state a conference)
date: 2025-10-03
tags: [dvrk, pose-estimation, keypoint-detection, shaft-edges, hough-transform, cylinder-inversion, dinov2, synthetic-data, rcm]
updated: 2026-11-13
---
## TL;DR

A faster version, from [[Michael Yip]]'s group (ARCLab at [[UC San Diego]]), of the same group's earlier work [[Differentiable Rendering-based Pose Estimation for Surgical Instruments|Liang 2025 differentiable rendering]] (670 s). A single shared DINOv2-L encoder regresses both **keypoint heatmaps** and **Hough $(\rho,\theta)$ heatmaps of the instrument shaft edges**, and the edges are refined with LSD + RANSAC. Cylinder inversion (Doignon & de Mathelin 2007) then solves in closed form for the 3D position and direction of the shaft's central axis from the two shaft edges plus the known shaft radius, giving metric scale even with a monocular camera. Finally, forward kinematics is computed from the joint readings, and only two parameters are optimized: the roll angle γ about the shaft and the offset k along the shaft. The full pipeline takes 72 ms, and the RCM convergence σ on the hard group is 0.95 mm (differentiable rendering: 2.53 mm; PnP: 67.6 mm).

## Key contributions / claims

- **Shaft edges are the learnable primary signal, with keypoints only as a supplement**: regressing lines in Hough space sidesteps the problem that line segment endpoints are undefined under occlusion. Trained only on 20,000 synthetic frames from [[Isaac Sim]] ([[Synthetic Data]] → [[Sim-to-Real Transfer|sim-to-real]]), it reaches an edge EA of 0.93–0.95 on 290 real frames, versus 0.62–0.80 for Canny.
- **A closed-form geometric solution takes on the hardest part**: the 4 degrees of freedom of the shaft axis are computed directly by cylinder inversion, leaving only 2 parameters for nonlinear optimization, which is why the method is both fast and stable.
- ⚠️ **Joint training makes the keypoints worse**: the final model's keypoint error is 22–35 px, while the ablated version trained only on keypoints achieves 15–23 px (the error is 44–49% higher with joint training). On the Occluded group it is even worse than the SuPer Deep baseline (34.74 vs 31.12 px), which is inconsistent with the authors' claim of "leading by a wide margin".
- ⚠️ **There is still no external ground truth**: [[Remote Center of Motion (RCM)|RCM]] convergence only demonstrates consistency, not accuracy, just as in the earlier work. The hard group does better than the medium group, so results are not monotonic in the difficulty grouping. The PnP baseline relies on manual correspondences and is not a like-for-like comparison.
- ⚠️ **Depends on joint readings**: γ requires forward kinematics. In video-only settings (surgical recordings, console video), only 5 degrees of freedom can be obtained: 4 for the shaft axis line, plus the end position fixed by the Outer Roll keypoint. It handles a single instrument on a single arm, solves frame by frame, and has no temporal consistency.

## Involves

- Entities: [[Michael Yip]] · [[UC San Diego]] · [[dVRK (da Vinci Research Kit)]] · [[Isaac Sim]] · [[DINOv2]]
- Concepts: [[6-DoF Pose Estimation]] · [[Remote Center of Motion (RCM)]] · [[Hand-Eye Calibration]] · [[Synthetic Data]] · [[Sim-to-Real Transfer]] · [[Differentiable Rendering]] (the earlier approach that this one replaces)

## Related sources

- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]] — the direct predecessor (its [10]), which proposed the RCM convergence metric; this paper promotes the shaft edges from one term in the rendering loss to a learnable detection target, and is about 9000 times faster
- [[SurgiPose - Surgical Tool Kinematics from Monocular Video]] — a video-only approach that uses no encoders; this paper, by contrast, needs the encoders precisely at the γ step
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]] — another single-forward-pass, real-time approach that also takes shaft edge lines as network input

> For details, see the original: `source_path`. Local PDF: [[Efficient Surgical Robotic Instrument Pose Reconstruction in Real World Conditions Using Unified Feature Detection.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
