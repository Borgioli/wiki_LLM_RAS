---
type: concept
aliases:
  - Kinematic Calibration
  - Kinematics Calibration
  - DH Calibration
  - Link Parameter Calibration
domains:
  - Surgery Robotics
  - Robotics
tags: [calibration, kinematics, dvrk, dh-parameters, compliance, backlash]
updated: 2026-10-28
sources: 10
---

**Kinematic Calibration**: identifying a robot's **link geometry and transmission errors** (actual deviations of the DH parameters, cable compliance, backlash), so that the end-effector pose computed from joint readings via [[Forward Kinematics|forward kinematics]] really matches the physical end-effector. Its division of labor with [[Potentiometer Calibration]] is clean: the latter guarantees that **the joint angle value is correct**, while this concept guarantees that **the step from a correct joint angle to the end-effector pose is correct**.

> ⚠️ **On the [[dVRK (da Vinci Research Kit)|dVRK]], the entire official site has nothing on this class of calibration.** (See dVRK Calibration Atlas.) It is the only category in the four-way taxonomy of Caveats that is neither in the Calibration chapter nor in any other chapter, and does not even have an external link.

## Why It Matters / Motivation

- **What problem it solves**: in **cable-driven** mechanisms like the [[da Vinci]], the encoders are mounted on the **actuator side rather than the joint side**, so they read how far the motor has turned, not how far the joint has actually turned. In between lie cable stretch, pulley friction and backlash. This difference is **invisible to the encoders in principle**; it can only be identified through external measurement (e.g. NDI Polaris) and added back into the model. Disposable instruments add another layer: **the DH parameters change a little with every instrument swap**.
- **When it must be done** (Caveats Table I): it is needed when you require "**accurate encoder readings**" (system simulation and modeling), and also when you require "**accurate end-effector pose in the camera frame**" (autonomous control). Conversely, **human-in-the-loop [[Teleoperation|teleoperation]] does not need it at all**: the human compensates on their own.
- **What happens if it disappears** (counterfactual): this is precisely the current state of the dVRK, so the cost is quantifiable. **Even with perfect hand-eye calibration**, a well-calibrated PSM still has a typical end-effector RMSE of **1.86 mm**. To go lower, there are only two paths: perform kinematic calibration, or use an online scheme to estimate away the time-varying error (On-the-fly Hand-Eye Calibration for the dVRK takes the latter).

## Prerequisites

- [[Forward Kinematics]] → (this concept)

The order cannot be reversed: what this concept calibrates are exactly the parameters in the forward kinematics model; without FK first, "DH deviation" has nothing to attach to.

## Variants / Lineage

- **Geometric parameter identification**: treat the DH parameters as unknowns, collect a set of "joint angles ↔ true end-effector pose" pairs with external measurement equipment (optical tracker, laser tracker), and fit by least squares.
- **Non-geometric error modeling**: compliance and backlash are not constant offsets but are **load/direction dependent**, requiring additional compliance or hysteresis models, which is far harder than pure geometric identification.
- **Routes that sidestep it**: instead of identifying parameters, lump all errors into a supplementary transform to be estimated, and estimate it **online**. This is exactly what On-the-fly Hand-Eye Calibration for the dVRK does. ⭐ The cost is that it only holds when the camera can see the instrument, and it is sensitive to the accuracy of the initial calibration.
- **Cable drift**: static calibration fits the error **at that moment**; cables drift over time, so the validity period of a kinematic calibration is inherently limited.

## vs.

- **vs. [[Potentiometer Calibration]]**: two adjacent links in the same error chain, not substitutes for each other. Potentiometer calibration governs the **sensor ground truth in joint space** ($k_P, b_P$, and hence $b_E$ at each power-up); this concept governs the **geometric mapping from joint → end-effector**. If the potentiometers are miscalibrated, kinematic calibration fits to wrong inputs.
- **vs. [[Hand-Eye Calibration]]**: this concept is a matter **internal to the robot** (joints to end-effector), while hand-eye is a matter **between the robot and the camera**. ⭐ The key point is that the two **cannot absorb each other**: hand-eye can only absorb errors that correspond to a "constant homogeneous transform", and link geometry deviations, which vary with configuration, are not among them.
- **vs. [[Camera Calibration]]**: two completely disjoint segments of error, one in the mechanics and one in the imaging.

## Related

- [[Forward Kinematics]]
- [[Inverse Kinematics]]
- [[Potentiometer Calibration]]
- [[Hand-Eye Calibration]]
- [[Camera Calibration]]
- [[Remote Center of Motion (RCM)]]
- [[dVRK (da Vinci Research Kit)]]
- [[Teleoperation]]: with a human in the loop, this class of calibration can be skipped entirely; this is the most clear-cut cell in Table I

## Appears in

- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]]: **a learning-based route that sidesteps this concept**: instead of identifying parameters, it uses privileged teacher → biased student distillation so that the low-level controller implicitly corrects errors from 5 2D keypoints; however, it only randomizes constant joint offsets and does not model nonlinear errors (compliance/backlash), consistent with this page's point that "non-geometric error modeling is far harder"
- [[Improving the Realism of Robotic Surgery Simulation via Error Injection]]: **uses this concept in reverse**: the learned error model is used not for compensation but to make an ideal simulator "resemble" the real robot; compensation must be accurate point by point, whereas injection only needs the distribution to match. The $A-M$ term is exactly this concept's "kinematic + non-kinematic error"
- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]]: task-level evidence for learning-based non-geometric error modeling: fiducials measure the true joint angles + an LSTM forward model (previous 5 steps of commands) + iterative inversion; on the same system, with calibration as the only difference, success rate goes from 17.7% → 100%. ⚠️ The data was very likely collected with a stop at each point, so it reflects only quasi-static error
- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]]: a systematic ablation of **history-dependent black-box models** for non-geometric error: Linear / FF / LSTM × Cmd / Est × Abs / Delta × history window H; the best is RNN-Cmd-Delta. ⭐ The effect of the training trajectory distribution (2.05 vs 0.65 mm) is larger than that of model choice

## Next

- [[Potentiometer Calibration]]: the upstream link; it determines whether the inputs to this concept can be trusted.
