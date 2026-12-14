---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_02_nonlinear_dynamics_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Using the simple pendulum as the minimal nonlinear system, this lecture introduces the phase portrait as a graphical tool: nonlinear systems have no closed-form time-domain solution ($\sin\theta$ requires elliptic integrals), but "where does it go as $t\to\infty$" is a good question that can be answered precisely. It systematically presents the multi-level definitions of stability, regions of attraction, bifurcations, and energy-shaping swing-up, paving the way for [[Lyapunov Stability]] and [[Region of Attraction]].

## Key Contributions / Claims
- Lagrangian derivation of the simple pendulum: $ml^2\ddot\theta+b\dot\theta+mgl\sin\theta=u$, with state space $S^1\times\mathbb R$.
- The overdamped limit reduces to a one-dimensional flow diagram: the zeros of the sinusoid alternate between stable and unstable fixed points; the boundary (separatrix) of the [[Region of Attraction]] consists of unstable fixed points.
- Hierarchy of stability: stability in the sense of Lyapunov (i.s.L., convergence not required) ⊂ asymptotic stability ⊂ exponential stability; there is also the anomalous case of "attractive but not i.s.L."
- Two-dimensional phase portrait: the bottom of the undamped pendulum is a center (closed ellipses) and the top is a saddle point; the **homoclinic orbit** (energy $=mgl$) separates oscillation from rotation.
- Linearization at fixed points: stability is determined by the Jacobian eigenvalues, together with the Hartman–Grobman theorem (local homeomorphism at hyperbolic fixed points).
- Core identity of energy control: $\dot E=u\dot\theta$; the swing-up law $u=-k\dot\theta\tilde E$ turns the homoclinic orbit into an attracting set and is robust to mass errors.

## Related Topics
- Entities: [[Russ Tedrake]]
- Concepts: [[Lyapunov Stability]] · [[Region of Attraction]] · [[Underactuation]] · [[Energy Shaping Control]]

## Related sources
- Previous lecture: [[UR L01 - Underactuation and Manipulator Equations]]
- Next lecture: [[UR L03 - Dynamic Programming and Continuous Optimal Control]]

> For details, see the original: `source_path`.
