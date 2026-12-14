---
type: concept
aliases:
  - Remote-Center Motion
  - Remote Center Fixed Point
  - RCM
  - Remote Center of Motion
domains:
  - Surgery Robotics
  - Robotics
tags: [concept, kinematics, constraint, mis, autonomous-surgery]
updated: 2026-11-13
sources: 8
---

**Remote Center of Motion (RCM, the remote center of motion constraint)** means that the instrument shaft must always pass through **the stationary entry point on the body wall** (the trocar port). It is the **structural constraint** that distinguishes minimally invasive surgical robots from ordinary manipulators: the robot can freely rotate the instrument inside the body, but the shaft is not allowed to translate at this one point on the skin, or it will tear the incision.

## Why It Matters

**It is at once a constraint, a resource, and the forgotten equation.**

- **As a constraint**: RCM substantially **reduces the number of joint configurations available to the patient-side robot**, which is one of the reasons general [[Hand-Eye Calibration|hand-eye calibration]] methods are hard to transfer directly to MIS — many methods require the robot to assume sufficiently diverse poses for the solution, and RCM does not permit that.
- **As the forgotten equation**: when the error is lumped into a free 6-parameter rigid-body transform, that transform **does not know that RCM exists**. The optimizer can therefore perfectly well find a solution that aligns all keypoint pixels nicely but moves the RCM to the wrong place — visually, this appears as **mirrored tool-skeleton overlays**. This is the main self-reported shortcoming of On-the-fly Hand-Eye Calibration for the dVRK, and its proposed remedy is precisely to add the reconstructed 3D RCM position to the estimation as a **pseudo-observation**, with a dynamic weighting factor to balance the difference in units between the pixel observations (px) and the 3D observation (mm).
- **As a resource**: the "stationary" property of RCM can be turned around and used as a **calibration criterion**. This is how the dVRK community's technique for calibrating the third potentiometer offset $b_{P3}$ of the PSM works: place a point on the kinematic chain that is easy to track visually (the axis between joint 4 and joint 5, i.e., the start of the instrument wrist) at the RCM — **if $b_{P3}$ is correctly calibrated, this point should not move in the image no matter how joints 1 and 2 move**. See Caveats on the First-Generation dVRK.

## Related

- [[Hand-Eye Calibration]]
- [[Potentiometer Calibration]] — the "fixed point" property of RCM is turned around and used as the calibration criterion for $b_{P3}$
- [[dVRK (da Vinci Research Kit)]]
- [[da Vinci]]
- [[Forward Kinematics]] · [[Inverse Kinematics]]
- [[Position-Based Visual Servoing (PBVS)]]
- [[Teleoperation]]

## Appears in

- [[Differentiable Rendering-based Pose Estimation for Surgical Instruments]] — RCM is used as a **ground-truth-free consistency self-check**: the shaft lines estimated from the individual frames should converge at one point, with dispersion σ 0.46–2.53 mm (PnP 54–68 mm). ⚠️ This is only a necessary condition and is ineffective for the wrist; the residual from each line to the convergence point should be reported rather than a scalar σ
- [[Efficient Surgical Instrument Pose Reconstruction via Unified Feature Detection]] — follows the use of RCM convergence as a ground-truth-free consistency metric: σ 0.32 / 1.32 / 0.95 mm (prior differentiable rendering work 0.46–2.53 mm). ⚠️ The hard group outperforms the medium group, so the metric is not monotonic with the difficulty grouping; it remains only a necessary condition
- [[Semantic-Coupled Perception for Autonomous Laparoscope Control|Semantically coupled autonomous laparoscope holding]] — an event-triggered laparoscope-holding controller under the RCM constraint (two-layer field-of-view zones)

## Next

- [[Hand-Eye Calibration]] — RCM is the physical anchor it is missing; the two pages are each other's "why it goes wrong".
