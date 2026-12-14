---
type: concept
aliases: [Output Feedback, Dynamic Compensator, Observer, Output Feedback Control]
domains: [Robotics, Qualifying Exam]
tags: [concept, control, estimation, observer]
updated: 2026-06-08
sources: 2
---
**Output Feedback Control** deals with the practical problem of performing control when "only the sensor output $\mathbf{y}=\mathbf{g}(\mathbf{x},\mathbf{u},\mathbf{v})$ can be used, rather than the full state $\mathbf{x}$". Tedrake playfully calls it "pixels to torques".

## Why It Matters
- What a real robot perceives is never the full state: cameras give RGB pixels and encoders give joint positions, all of which are incomplete, noisy functions of the state.
- **Static output feedback** ($\mathbf{u}=\pi(\mathbf{y})$) lacks expressive power and is hard to solve: even for linear systems, finding a stabilizing gain $\mathbf{K}$ is **NP-hard**, and the set of stabilizing gains may even be disconnected.
- One therefore needs a **dynamic controller / dynamic compensator** -- an observer that introduces internal state (memory) and reconstructs state information from the history of observations.
- The linear-Gaussian case has a perfect answer, **LQG = Kalman filter + LQR**, where the **separation principle** guarantees that the two can be designed independently. However, the separation principle does **not** generalize to general nonlinear / multimodal distribution settings (estimating with the mean alone is dangerous), and reduced-order output feedback degenerates from an SDP into a nonconvex problem because of rank constraints.

## vs.
- Difference from state feedback with the [[Linear Quadratic Regulator (LQR)]]: LQR assumes the full state is measurable; output feedback must first estimate the state or build a policy directly on the observations.
- Relationship with the [[Partially Observable MDP (POMDP)]]: the POMDP is a more general (stochastic, discrete) framework for output feedback, in which the belief state plays the role of the observer.

## Related
- [[Partially Observable MDP (POMDP)]]
- [[Linear Quadratic Regulator (LQR)]]
- [[Stochastic Optimal Control]]
- [[Kalman Filter]]

## Appears in
- [[UR L22 - Output Feedback and POMDPs]]
- [[QE Control Systems|QE Control Systems (2026)]] -- Problem 4 designs an observer; combining it with the state feedback of [[QE Control Systems|QE Control Systems (2024)]] Problem 3 via the **separation principle** yields output feedback.
