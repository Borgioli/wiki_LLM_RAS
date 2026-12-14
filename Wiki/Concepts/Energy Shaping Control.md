---
type: concept
aliases: [Swing-Up, Energy Shaping Control]
domains: [Robotics]
tags: [concept, control, nonlinear, underactuation]
updated: 2026-06-08
sources: 3
---
**Energy Shaping Control** is a class of nonlinear control methods that exploit the energy structure of a system: instead of stabilizing the state directly, the control law **injects or removes mechanical energy** from the system, driving its total energy to a target energy surface (such as the energy level corresponding to an unstable equilibrium point).

## Why It Matters
- It is the standard approach to **swing-up** for underactuated systems: with insufficient actuation, the pendulum / Acrobot / Cart-Pole cannot be swung up over a large range by local linear control, but they can be raised gradually by "pumping energy".
- The control law comes from shaping the energy derivative: for the pendulum $\dot{E} = u\dot\theta$, so choosing the form $u \propto (E - E^*)\dot\theta$ monotonically drives $E \to E^*$.
- Combined with collocated PFL, it forms the classic swing-up pipeline: PFL handles dynamics compensation for the actuated degrees of freedom, energy shaping provides the high-level "energy target", and once near the target energy surface, control switches to [[Linear Quadratic Regulator (LQR)]] for local stabilization (catch).

## vs.
- Division of labor with [[Linear Quadratic Regulator (LQR)]]: energy shaping handles **large-range swing-up** (nonlinear, global), while LQR handles **local balancing** at the top; the two are connected through the region of attraction.

## Related
- [[Feedback Linearization]]
- [[Acrobot and Cart-Pole]]
- [[Underactuation]]
- [[Lyapunov Stability]]

## Appears in
- [[UR L02 - Nonlinear Dynamics and Phase Portraits]]
- [[UR L05 - Acrobot and Cart-Pole]]
- [[UR L07 - Lyapunov Stability]]
