---
type: concept
aliases:
  - Instrument Skeleton
  - Surgical Instrument Skeleton
  - Articulated Instrument Skeleton
  - Tool Skeleton
  - Instrument Keypoint Skeleton
domains:
  - Surgery Robotics
  - Robotics
tags: [instrument-pose, keypoint, articulated-structure, control-interface, surgical-video-generation]
updated: 2026-10-15
sources: 3
---

**Instrument Skeleton**: represents an articulated surgical instrument as **a set of keypoints with fixed semantic roles on the image plane + the edges connecting them** (plus a per-point visibility / confidence indicator), rather than as a 6-DoF rigid-body pose or a dense mask. In surgical vision, it is a **low-dimensional, differentiable, image-aligned** representation of instrument state.

## Why It Matters / Motivation

- **What problem it solves / where it comes from**: Surgical instruments are **articulated** (shaft + wrist + two jaws), so the single rigid-body pose of [[6-DoF Pose Estimation]] is not enough to describe their configuration; meanwhile, the dense masks of [[Instance Segmentation]] bury the "configuration" in pixels and cannot be used directly as numerical state. The keypoint skeleton is the landing point between the two: ==it retains the **semantic roles** of "which one is the shaft and which piece is a jaw", while also being a **low-dimensional quantity** that can be regressed, predicted, and fed to downstream models as a conditioning vector==. Datasets such as SurgPose and challenges such as SurgRIPE are organized around "how to obtain its ground truth".
- **What would happen if it disappeared** (counterfactual): (1) all routes that "bypass [[Kinematic Calibration|kinematic calibration]] and instead read instrument state from endoscopic images" would fall back to dense segmentation or full 6-DoF pose estimation; the former yields no usable numerical state, and the latter is harder under occlusion and articulation; (2) on the video generation side, an action-conditioned [[World Model|surgical world model]] would have to leave the "future articulated geometry" for the generator to infer on its own in pixel space — the result measured by [[SurgCast]] is instrument drift, interaction misalignment, and structural artifacts, with FVD differing by 1.6×–3.1× under the same backbone.

## Prerequisites

[[6-DoF Pose Estimation]] → [[Surgical Tool Detection]] → (this concept) → (downstream) [[Forward Kinematics]] / [[Hand-Eye Calibration]]

— Why the order cannot be reversed: **you must first understand the target "pose" itself** (what 6-DoF is, and why it is insufficient for articulated bodies) to see that the skeleton is **a deliberate downgrade and reparameterization of that target**; if you learn the skeleton first, it is easy to mistake it for an "approximate/cheap version of pose", when in fact it **changes the quantity being estimated** (a keypoint configuration on the image plane, not a rigid-body transformation in the camera frame) — this distinction determines that it **does not require** camera intrinsics and also **does not directly** give millimeter-level spatial accuracy.

## Variants / Lineage

| Variant | Keypoint definition | Instance in this vault |
|---|---|---|
| **Dataset/detection convention** | **7** semantic keypoints per instance, with stereo pairs + kinematics + part masks all available | SurgPose - Articulated Robotic Surgical Tool Pose Estimation (UV paint + running the same trajectory twice to obtain ground truth) |
| **Generation-control convention** | **5** keypoints + 4 edges per instrument, rasterized into Gaussian point maps / line-segment distance maps | [[SurgCast]] (⚠️ **different point count** from the row above, see vs. below) |
| **Derived kinematic semantics** | Uses not only point positions but also derives scalar descriptors such as velocity / angular velocity / opening angle from keypoint trajectories | *kinematic semantics* of [[SurgCast]] (9 per instrument) |
| **Projection-based (non-predictive)** | Does not estimate a skeleton; instead projects **known** articulated kinematics with camera parameters into image-aligned control | KVLR (arXiv 2605.08712, not yet in the vault) |
| **Tip/keypoint tracking** | Tracks only the tool tip or a few keypoints, aimed at measurement rather than control | Ghanekar et al. (2025) multi-frame context tracking (SurgCast ref [20]) |

## vs.

| Concept | Difference |
|---|---|
| [[6-DoF Pose Estimation]] | Pose is a **rigid-body transformation in the camera frame** (can give absolute accuracy in mm/degrees); a skeleton is a **point configuration on the image plane** (no scale; needs disparity or a model to be lifted to 3D), but it naturally expresses articulation degrees of freedom |
| [[Surgical Tool Detection]] | Detection answers "is the instrument there, and in which box"; the skeleton answers "what **configuration** is it in" |
| [[Latent Action Model]] | A latent action is a **learned, semantics-free** low-dimensional quantity; every dimension of a skeleton has a **fixed human-readable role** (P1 = shaft base, P2 = wrist…), so it can be directly written and interpreted by external systems |

> ⚠️ **Inconsistent point counts are the first pitfall in practice**: along the same chain, the upstream (SurgPose) defines 7 points while the downstream ([[SurgCast]]) uses 5, and SurgCast only says that the current-frame keypoints come from "offline frame-by-frame SurgPose detection", **without stating the 7→5 mapping rule**. This must be nailed down first when wiring things together.

## Related

- [[World Model]] (aliases include Surgical World Models)
- [[World Action Model (WAM)]]
- [[dVRK (da Vinci Research Kit)]] · [[Kinematic Calibration]] — the wall that the skeleton route is meant to get around
- [[Instance Segmentation]] · [[Segment Anything (SAM)]]

## Appears in

- [[SurgCast]] — ⭐ the first to treat it simultaneously as the **input interface** (the current skeleton is supplied by a detector), the **prediction output** (the future skeleton is predicted from actions), and the **control interface** (rasterized and then injected into the video generator); it also provides separate-path evidence for the two injection paths, "geometry maps vs. derived kinematic descriptors"

## Next

- [[World Action Model (WAM)]] — the largest downstream use of low-dimensional structural representations like the skeleton lies there: read along the four `(Φ,F,B,D)` axes of WAM, the skeleton moves **Φ (predictive substrate)** one notch from pixel-grounded toward geometric primitive. Only after reading that page can you understand why someone would be willing to pay a price for an imperfect skeleton predictor — because the gain measured by [[SurgCast]] comes from "having this interface" rather than from "the structure being accurate to ground truth".
