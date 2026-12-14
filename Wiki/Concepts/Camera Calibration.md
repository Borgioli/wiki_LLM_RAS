---
type: concept
aliases:
  - Camera Calibration
  - Intrinsic Calibration
domains:
  - Surgery Robotics
  - Robotics
tags: [calibration, camera, perception, dvrk, endoscope]
updated: 2026-08-30
sources: 7
---

**Camera Calibration**: solving for a camera's **intrinsics** (focal length, principal point, distortion coefficients) and, in a stereo system, the **extrinsics** between the two views, so that pixel coordinates can be mapped to 3D rays in the camera frame. In surgical settings, the camera in question is the **endoscope**: only once a stereo endoscope is calibrated can one meaningfully talk about depth estimation, 3D tracking, and AR overlay.

> ⚠️ This and [[Hand-Eye Calibration]] are **two different things**: this concept answers "what the camera looks like internally", while hand-eye answers "how the camera frame is aligned with the robot base frame". In terms of order, the former must come first: as soon as the intrinsics change, the hand-eye result is invalidated with them.

## Why it matters / Motivation

- **What problem it solves**: among the four types of calibration in Caveats, it is the **only mandatory one** for "**extracting 3D information from images**" (AR, depth estimation, 3D tracking); and for accurate end-effector pose in the camera frame (autonomous control), it is one of the four that must all hold simultaneously.
- **What would happen if it disappeared** (counterfactual): there would be no common metric between images and kinematics, and every verification method that "projects the end-effector back into the image to check it" would fail, which happens to be the only practical self-check for [[Hand-Eye Calibration]] (reprojection error). In other words, **when camera calibration is broken, hand-eye calibration does not even have the ability to "know that it is wrong"**.
- **How widespread the errors are**: a dVRK community survey showed that **83% reported inaccurate camera calibration**, and **40% did not know that intrinsics can change** (see dVRK Calibration Atlas). This is not a fringe problem.

## Three pitfalls (and the official documentation guards against only the first)

| Pitfall | Official dVRK documentation |
|---|---|
| Wrong print scale / inaccurate calibration board | ✅ **Guarded against**: it states explicitly to "measure 10 consecutive squares", and that 12×10 counts corners (i.e., 13×11 squares) |
| **The calibration board is moving during capture**: endoscope interlacing means odd and even rows belong to **different instants** | ❌ Not mentioned |
| **Intrinsics are not constants**: focusing, self-heating, and vibration all change them | ❌ Not mentioned |

- The best practice for the interlacing issue is very simple: **hold the board completely still**. Once it is still, the raw images can be used directly: no deinterlacing is needed, there is no motion blur, and stereo synchronization error no longer affects the result.
- **Three routes for dealing with intrinsic drift**: **(a)** build a "focus position → parameters" model in advance (Pratt; Kalia went further and inferred the focus from the instrument-to-camera distance, thereby **eliminating the need for intraoperative calibration objects**) · **(b)** self-calibration (the surgical scene is non-rigid, so this is hard) · **(c)** fixed-focus endoscopes (used in newer generations of [[da Vinci]], but **not available for [[dVRK (da Vinci Research Kit)|dVRK]]**, and there is no literature on their long-term stability).

## Prerequisites

- (This concept) → [[Hand-Eye Calibration]]

This concept barely depends on other pages in the wiki, but it is a **hard prerequisite** for hand-eye: the first of the validity conditions given in dVRK Calibration Atlas is that "the order must be camera calibration → hand-eye → lock the focus".

## vs.

- **vs. [[Hand-Eye Calibration]]**: intrinsics vs. camera↔robot extrinsics. The former looks only at the camera itself, while the latter spans two frames.
- **vs. [[Potentiometer Calibration]] / [[Kinematic Calibration]]**: those two seek the ground truth in **joint space and link geometry**, while this concept seeks it in **image formation**. The four types of calibration each cover one segment of the error chain and cannot substitute for one another, which is precisely the point of the four-way classification in Caveats.
- **vs. [[Calibration]] (ML confidence calibration)**: same name in Chinese, technically unrelated.

## Related

- [[Hand-Eye Calibration]]
- [[Kinematic Calibration]]
- [[Potentiometer Calibration]]
- [[dVRK (da Vinci Research Kit)]]
- [[da Vinci]]
- [[Position-Based Visual Servoing (PBVS)]] - a downstream consumer: PBVS pose estimation is built directly on the intrinsics

## Appears in


## Next

- [[Hand-Eye Calibration]] - the direct downstream step, and a hard ordering dependency: if the intrinsics are not locked down, the hand-eye calibration is wasted effort.
- [[Kinematic Calibration]] - the other item among the four that is "not covered by the documentation"; only by reading the two pages together can one see clearly where the boundaries of the official dVRK documentation lie.
