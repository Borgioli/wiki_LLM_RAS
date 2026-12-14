---
type: concept
aliases: [Camera-Frame Action Representation, Camera-Frame Delta Pose, CaPE]
domains: [Robotics, Surgery Robotics]
tags: [concept, vla, cross-embodiment, action-representation, manipulation]
updated: 2026-11-08
sources: 5
---

Definition: a representation of the robot end-effector (EEF) action as a delta pose in the **camera coordinate frame**, rather than as a base-frame absolute pose, an EEF-local relative pose, or a world-frame increment. Core property: **actions that look visually similar in the image → numerically close values in action space**, which anchors the action space to the visual observation space.

## Why it matters
- **A key alignment technique for cross-embodiment transfer**: different robots have different base frames and joint spaces, so the same physical action takes inconsistent numerical values; after projection into the camera frame, physically similar motions have close values, so that a single policy can control morphologically different robots. In [[Qwen-RobotManip]], zero-shot cross-embodiment EEF on RoboTwin-XE is higher than joint-space overall (mean 23.9 vs 14.5) and 3.2× higher than π₀.₅.
- It is one way for a [[Vision-Language-Action Model (VLA)|VLA]] to unify "action" and "visual observation" in the same geometric space, distinct from the [[Action Tokenization]] (discretized actions) route.
- **Cross-embodiment is possible even without large-scale cross-embodiment data**: [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation|Instant-Fold]] is trained only in simulation, with both state and action expressed in the camera frame and the robot arm excluded from the visual input; camera-frame xyz increments + gripper open/close run directly on dual Frankas in Isaac Lab and on a real Dobot (with an additional occlusion template on the real robot). The cost is that the end-effector orientation is fixed.

## Variants / Lineage
- **CaPE (Camera Positional Encoding)**: injects camera intrinsics and extrinsics as a rotary positional encoding into [[Diffusion Transformer (DiT)|DiT]] cross-attention (the world origin cancels algebraically in dot-product attention, leaving only relative poses); [[Qwen-RobotManip]] also applies CaPE to value/output following GTA/PRoPE.
- In terms of formulation: camera-frame delta pose (projecting the relative EEF rotation/translation into the camera frame via the extrinsics) vs the more compact ce*T·ec·T (removes inconsistencies in EEF definitions but is more sensitive to calibration).
- Cost: requires calibrated camera intrinsics and extrinsics at both training and inference.
- **Close surgical relative: SRT's hybrid-relative** ([[Surgical Robot Transformer (SRT)]]): translation increments are expressed in the endoscope (camera) frame and rotation increments in the current end-effector frame, and **no calibration is needed**, because a constant translation-type offset cancels in the subtraction (the reference frame orientation error does not cancel). The motivation is not cross-embodiment transfer but working around the inaccurate absolute kinematics of the [[dVRK (da Vinci Research Kit)|dVRK]]; it differs from a fully camera-frame representation in the rotation reference frame.

## vs.
- Compared with [[Action Tokenization]]: the latter discretizes actions into tokens and hands them to an LLM for autoregression; camera-frame is continuous actions + geometric alignment, decoded with [[Flow Matching]].
- Compared with joint-space / base-frame actions: those are robot-specific and barely transfer across embodiments (UR5/Franka joint-space <5% on RoboTwin-XE).

## Related
- [[Vision-Language-Action Model (VLA)]] · [[Cross-Embodiment Generalization]] · [[Diffusion Transformer (DiT)]] · [[Flow Matching]] · [[Rigid Body Transforms]] · [[Relative Action Formulation]] (parent concept: which reference frame the increment is expressed in; the camera frame is just one option)

## Appears in
- [[Qwen-RobotManip (paper)]]
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]]
- [[Surgical Robot Transformer (SRT)]] — hybrid-relative: translation increments in the endoscope (camera) frame and rotation increments in the end-effector frame, a close surgical relative of camera-frame increments
- [[UniAction - Unified Action Conditioning for World Models|UniAction]] -- another approach: actions such as camera control do not go into a numerical vector but are represented as sparse elements in the video coordinate frame
