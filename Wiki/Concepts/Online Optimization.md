---
type: concept
aliases:
  - Online Optimization
  - Online Adaptation
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-06-08
sources: 1
---

**Online Optimization** refers to updating parameters/states incrementally from the observation stream **while the system is running**, rather than fitting them once offline. Each time a new batch of observations arrives, one (or a few) gradient/iterative update steps are performed, so that the model keeps tracking the current environment. It suits non-stationary scenarios that require real-time adaptation.

## Why It Matters

In robotics and surgical robotics, tissue material properties, calibration errors, and contact conditions drift over time, and offline models quickly become mismatched. In [[Real-to-Sim Deformable Object Manipulation]], online optimization is the core mechanism: a differentiable residual mapping is embedded in the [[Position-Based Dynamics (PBD)]] simulation loop, point cloud observations are used at **every step** to estimate the sim-real discrepancy, and the spatially varying local stiffness k is updated online via gradient descent while the state (residual) and parameters (stiffness) are calibrated, reducing the Chamfer distance from about 2.5 mm to about 1.3 mm. This differs from end-to-end world models, where training and deployment are separated.

## Key Variants/Lineage

- **Online parameter identification ([[System Identification]])**: estimating physical parameters (such as local stiffness) in real time.
- **Joint online update of states + parameters**: simultaneously correcting instantaneous state deviations and the underlying parameters (residual mapping framework).
- **Receding horizon optimization ([[Model Predictive Control (MPC)]])**: re-solving a finite-horizon optimal control problem at every step; this is how online optimization manifests in control.

## vs.

- **vs. offline/batch optimization**: batch optimization fits static parameters once using all the data; online optimization updates incrementally with the data stream, and can track drift but is more sensitive to noise/step size.
- **vs. end-to-end learned world models**: the latter train neural dynamics offline; online optimization performs real-time calibration on a known physics engine (PBD), and is sample-efficient and interpretable.

## Related

- [[System Identification]]
- [[Position-Based Dynamics (PBD)]]
- [[Model Predictive Control (MPC)]]
- [[Sim-to-Real Transfer]]
- [[Deformable Object Dynamics]]
- [[Stochastic Optimal Control]]

## Appears in

- [[Real-to-Sim Deformable Object Manipulation]]
