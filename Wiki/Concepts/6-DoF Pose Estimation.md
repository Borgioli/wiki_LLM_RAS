---
type: concept
aliases:
  - Six-Degree-of-Freedom Pose Estimation
  - Pose Estimation
  - 6D Pose Estimation
  - Object Pose Estimation
domains: [Robotics]
tags: [concept, perception, manipulation]
updated: 2026-11-30
sources: 21
---

**6-DoF Pose Estimation** is the estimation, from sensing (point cloud / RGB / RGB-D), of the **full rigid-body pose** $X^W_O\in SE(3)$ (3 translations + 3 rotations) of a target object relative to the camera or world frame. It is the key step that turns "seeing an object" into "being able to grasp/manipulate it", and its output feeds directly into grasping and motion planning.

## Why It Matters

- **Geometric approach**: when the object model is known, pose estimation ≈ point cloud registration: [[Iterative Closest Point (ICP)|ICP]] / CPD align the observed point cloud to the model; the orthogonal Procrustes / Wahba problem has a closed-form SVD solution (see [[RM L08 - Point Cloud Registration and ICP]]).
- **Learning-based approach**: directly regressing the pose runs into the difficulty of **symmetry** (a symmetric object has multiple valid poses), so modern methods output a **distribution** over $SO(3)$ (e.g. Bingham) rather than a single point estimate (see [[RM L17 - Deep Perception and Pose Estimation]]).
- **Coupling with grasping**: pose → grasp pose; or bypass explicit pose and predict grasps directly (GPD / Dex-Net), see [[Grasp Synthesis]].
- **Engineering status quo**: the BOP benchmark is the standard evaluation for this task.

## vs.

- Compared with [[Rigid Body Transforms]]: the latter is the **representation and algebra** of poses; this concept is about **estimating** that pose from perception data.
- Compared with [[Iterative Closest Point (ICP)]]: ICP is one **algorithm** for geometric pose estimation; pose estimation is the broader task (including learning-based and model-free methods).

## Related

- [[Iterative Closest Point (ICP)]] — geometric registration solver
- [[Grasp Synthesis]] — main downstream consumer
- [[Rigid Body Transforms]] — mathematical representation of poses
- [[Ken Goldberg]] — Dex-Net / learning-based grasping
- [[Position-Based Visual Servoing (PBVS)]]
- [[Hand-Eye Calibration]]
- [[Joint Compatibility Branch and Bound (JCBB)]]

## Appears in

- [[RM L07 - Geometric Perception and Depth Sensing]]
- [[RM L08 - Point Cloud Registration and ICP]]
- [[RM L17 - Deep Perception and Pose Estimation]]
- [[RM L16 - Deep Perception and Object Segmentation]]
- [[SurgCast]] — uses a 5-point [[Instrument Skeleton|skeleton]] per instrument simultaneously as input interface, prediction product and control interface; ⚠️ inconsistent with the 7-point definition of SurgPose, and the 7→5 mapping is not explained
SurgPose - Articulated Robotic Surgical Tool Pose Estimation — provides 2D semantic keypoints (which can be lifted to 3D via a calibrated stereo pair); contrast with SurgRIPE's direct 6DoF wrist pose
SurgRIPE Challenge - Surgical Robot Instrument Pose Estimation — ⭐ the first 6DoF benchmark in the surgical domain; ground truth validated by simulation (0.253 mm / 0.302°), with failure modes analyzed across three categories: direct regression / two-stage / candidate hypothesis generation
- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]] — render-and-compare pose estimation for articulated surgical instruments: a 4-DoF "look-at" parameterization reduces the 6D search to a translation-dominated alignment; no external ground truth, only consistency is reported
- [[Efficient Surgical Instrument Pose Reconstruction via Unified Feature Detection]] — a "geometric closed form + minimal optimization" approach to articulated instrument pose: cylinder inversion gives the 4-DoF shaft axis, and keypoints + forward kinematics solve only for the rotation angle about the shaft and the offset along it; about 9000 times faster than differentiable rendering
- [[Real-time Visual Tool Pose Correction via Differentiable Simulation]] — instrument pose correction in a single forward pass (21 Hz); ⚠️ the "norm" errors in the table appear to be differences of norms rather than 3D distances; combining the per-axis values gives translation ≥ 6.85 mm, and per-axis rotation is 9–16°
- [[SurgiPose - Surgical Tool Kinematics from Monocular Video]] — articulated instrument pose tracking from monocular video, without relying on kinematics; multi-hypothesis initialization on the first frame + frame-by-frame propagation. Only the end position is evaluated
- [[SurgCUT3R - Surgical Scene-Aware Continuous Understanding of Temporal 3D Representation|SurgCUT3R]] — endoscope camera pose is regressed directly by a pose head (without PnP); the paper reports only translational ATE/RTE
- [[NRGS-SLAM - Monocular Non-Rigid SLAM for Endoscopy via Deformation-Aware 3D Gaussian Splatting|NRGS-SLAM]] — endoscope camera pose: coarse estimate by deformation-confidence-weighted PnP + weighted photometric/geometric refinement; only ATE is reported
- [[MonST3R - A Simple Approach for Estimating Geometry in the Presence of Motion|MonST3R]] — camera pose is solved from the pointmap by PnP, then smoothed by global optimization
