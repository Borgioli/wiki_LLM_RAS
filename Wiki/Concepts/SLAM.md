---
type: concept
aliases: [SLAM, Simultaneous Localization and Mapping]
domains: [Robotics]
tags: [concept, perception, state-estimation]
updated: 2026-11-30
sources: 13
---
**SLAM (Simultaneous Localization and Mapping)** is the core problem in which a mobile robot, not knowing its own position, builds a map of the environment while simultaneously estimating its own pose. It is essentially a "chicken-and-egg" dilemma — accurate mapping requires a known position, and accurate localization requires a known map — and is usually solved with front-end registration + back-end pose graph optimization, with Bayesian filtering used to fuse IMU, odometry, and camera data.

## Why It Matters
- It provides the real-time robot pose in the world frame ${}^W T_{\text{robot}}$ for mobile manipulation, and is the state estimation foundation for putting a manipulation pipeline on a mobile platform.
- Its output is often integrated with environment representations such as [[Octree]]/OctoMap: SLAM provides the pose, and OctoMap provides the collision geometry.
- When the camera pose is unknown and there is no background model of the environment, SLAM is a realistic alternative to a "perception oracle".

## vs.

- **vs. Odometry**: odometry performs only **incremental pose estimation**, and its error accumulates without bound over time; SLAM adds a map and **loop closure**, which can correct the accumulated drift in one go when a previously visited place is revisited. This difference determines whether it is usable for long-duration operation — after an hour of running on pure odometry, the pose is essentially meaningless.
- **vs. [[Calibration]]**: calibration solves for **fixed unknown parameters under a known structure** (camera intrinsics, hand-eye transform), is done once, and remains valid for a long time; SLAM solves for **states that change online** (pose evolving over time). The two are connected in series in the pipeline — inaccurate calibration causes a systematic bias in SLAM.
- **vs. [[Octree]] / OctoMap**: the division of labor is clear — SLAM provides the **pose**, and OctoMap provides the **collision geometry**. The two are often deployed together but do not solve the same problem; the "map" in SLAM usually consists of sparse feature points and cannot be used directly for collision detection.
- **vs. [[4D Gaussian Splatting]]**: both reconstruct a scene from images, but with different goals — SLAM solves for **pose** (geometric accuracy first, representation as sparse as possible), whereas Gaussian splatting solves for **novel view rendering** (appearance fidelity first). The two are converging, but if you use the latter as SLAM, you will find that its pose accuracy is insufficient.

## Related
- [[Octree]]
- [[Rigid Body Transforms]]
- [[Point Cloud]]
- [[EgoVerse]]
- [[Egocentric Video]]
- [[Joint Compatibility Branch and Bound (JCBB)]]

## Appears in
- [[RM L13 - Mobile Manipulation]]
- [[Free-SurGS - SfM-Free 3D Gaussian Splatting for Surgical Scene Reconstruction|Free-SurGS]] — alternates between tracking and mapping, no BA / loop closure
- [[Ada-Tracker - Soft Tissue Tracking via Inter-Frame and Adaptive-Template Matching|Ada-Tracker]] — inter-frame chained matching (odometry) + adaptive template anchor (relocalization) to resist drift
- [[Endo3R - Unified Online Reconstruction from Dynamic Monocular Endoscopic Video|Endo3R]] — feed-forward online reconstruction + PnP pose; collapses in a single online pass over long sequences
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction|EndoWave]] — 4DGS reconstruction with known poses; optical flow residuals can serve as a pose diagnostic
- [[Scale-aware Monocular Reconstruction via Robot Kinematics and Visual Data in Neural Radiance Fields|KV-EndoNeRF]] — recovers monocular reconstruction scale using the magnitude of kinematic translation
- [[SaLon3R - Structure-aware Long-term Generalizable 3D Reconstruction from Unposed Images|SaLon3R]] — online mapping, but with no feedback to the pose; the authors recommend keyframes + BA for long sequences
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]] — feed-forward online reconstruction, with the pose head regressing directly; global anchors correct local segments to suppress drift (beneficial in only 1/5 trials on CRCD)
- [[NRGS-SLAM - Monocular Non-Rigid SLAM for Endoscopy via Deformation-Aware 3D Gaussian Splatting|NRGS-SLAM]] — monocular non-rigid SLAM: each Gaussian carries a deformation probability, and tracking trusts only low-deformation regions to decouple camera motion from tissue deformation; about 0.9 FPS
- [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]] — offline per-video optimization: alignment + trajectory smoothing + static optical flow term
