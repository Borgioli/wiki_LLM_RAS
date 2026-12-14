---
type: concept
aliases: [Acrobot, Cart-Pole, Double Pendulum, Inverted Pendulum Cart, Canonical Underactuated Systems, Acrobot and Cart-Pole]
domains: [Robotics]
tags: [concept, control, underactuation, benchmark]
updated: 2026-06-08
sources: 2
---
**Acrobot and Cart-Pole** are the two standard **underactuated test systems** used throughout the 6.8210 course; almost every control method is first validated on them.

## Why It Matters
- **Acrobot**: a two-link arm in the vertical plane with an **unactuated shoulder joint and an actuated elbow joint** (the name comes from the acrobat, whose power comes from the waist rather than the wrists). The goal is to swing both links up from the hanging position and balance them at the upright unstable equilibrium. Its companion system, the Pendubot, is exactly the reverse (actuated shoulder, passive elbow).
- **Cart-Pole**: a **passive pole** hinged on a cart that moves horizontally, where **only the cart is actuated**. The task is likewise to swing up the pole and balance it at the top.
- Both have a 4-dimensional state, are underactuated and nonlinear, and serve as a unified touchstone for **modeling (Lagrange → [[Manipulator Equations]]), linearization about equilibria, [[Linear Quadratic Regulator (LQR)]] stabilization, controllability/stabilizability analysis, and [[Feedback Linearization]] (PFL) with [[Energy Shaping Control]] swing-up**.
- They are also classic benchmarks in the ML community (OpenAI Gym, DeepMind Control Suite), connecting control theory with reinforcement learning.

## vs.
- Difference from fully actuated manipulators: the number of actuators < the number of degrees of freedom, so arbitrary generalized accelerations cannot be commanded instantaneously, and the coupling of the passive degrees of freedom must be exploited (see [[Underactuation]]).

## Related
- [[Underactuation]]
- [[Feedback Linearization]]
- [[Energy Shaping Control]]
- [[Linear Quadratic Regulator (LQR)]]
- [[Manipulator Equations]]

## Appears in
- [[UR L05 - Acrobot and Cart-Pole]]
- [[UR L01 - Underactuation and Manipulator Equations]]
