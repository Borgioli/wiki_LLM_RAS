---
type: concept
aliases: [Parameter Identification, Parameter Estimation, System Identification]
domains: [Robotics, Qualifying Exam]
tags: [concept, control, estimation, identification]
updated: 2026-10-28
sources: 10
---
**System Identification** is the process of estimating the parameters of a dynamics model from measured data. For robots, the core task is identifying the **inertial parameters** of each link (mass, first moment/center of mass, second moment/inertia tensor).

## Why It Matters
- Identification of multibody robots has an advantage over general function fitting: the [[Manipulator Equations]] are **affine (linear)** in the inertial parameters, so they can be written as a linear regression $W\boldsymbol{\alpha}=\boldsymbol{\tau}$ ($W$ is built from kinematics and trajectory data, and $\boldsymbol{\alpha}$ is the parameter vector) and solved by least squares.
- **Inverse dynamics is preferable to forward dynamics**: formulating the problem with inverse dynamics (computing torques from known motion) keeps it convex (the trade-off between equation error and simulation error).
- **Physical feasibility constraints**: the parameters cannot take arbitrary values — the pseudo-inertia matrix must be positive semidefinite, so identification becomes an **SDP (semidefinite program)**, which guarantees that the estimated inertia is physically realizable.
- It also involves identifiability (the data cannot distinguish between certain parameter combinations) and the design of **optimal excitation trajectories** (minimizing the condition number of the regression matrix).

## vs.
- Relationship to online adaptive control: offline identification estimates the parameters once; adaptive control methods such as Slotine–Li update the parameters recursively at runtime while guaranteeing stability.

## Related
- [[Manipulator Equations]]
- [[Trajectory Optimization]]
- [[Model Predictive Control (MPC)]]
- [[Online Optimization]] — online adaptive identification / recursive parameter updates

## Appears in
- [[RM L21 - Parameter Estimation]]
- [[QE Signal Processing|QE Signal Processing (2024)]] — Problem 3(2)(3) tests excitation signal design: white noise is optimal because $S_{xx}$ is uniform (the cross-correlation directly gives the impulse response), and a two-tone signal is the worst (it probes only two frequencies); this leads to the **persistent excitation** condition.
- [[QE Control Systems|QE Control Systems (2026)]] — Problem 1(A) reads $G_B(s)=1000/(s+10)$ back from a first-order step response, which is identification in its most minimal form.
- [[Automating Surgical Peg Transfer - Calibration with Deep Learning]] — black-box identification of a cable-driven surgical arm: external fiducials measure the ground-truth joint values, an LSTM learns a forward model from "command history → actual joint angles", and fixed-point iteration then approximately inverts it for control
- [[Efficiently Calibrating Cable-Driven Surgical Robots with RGBD Fiducials and RNNs]] — a systematic comparison of the design space of history-based forward / inverse models (input format, output format, history window); the Est format is trained with teacher forcing, which exposes the problem of autoregressive error accumulation; the training data distribution matters more than the model architecture
- [[PhysCoRe - Physics-Corrected Residual World Models|PhysCoRe]] — replaces per-instance optimization with a feedforward network pretrained on synthetic material fields, inferring per-particle Young's modulus / Poisson's ratio from a segment of RGB-D motion
