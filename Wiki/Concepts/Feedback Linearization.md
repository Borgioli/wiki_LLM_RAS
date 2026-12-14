---
type: concept
aliases: [Partial Feedback Linearization, PFL, Feedback Linearization]
domains: [Robotics]
tags: [concept, control, nonlinear, underactuation]
updated: 2026-06-08
sources: 2
---
**Feedback Linearization** is a method that uses a carefully designed feedback law to **cancel the nonlinear terms in a system**, so that the closed-loop dynamics become linear (or even a double integrator) in new coordinates, allowing linear control tools to be applied directly.

## Why It Matters
- It reduces a difficult nonlinear control problem to a standard linear one, and is a basic tool for swing-up design in systems such as the Acrobot / Cart-Pole.
- **Fully actuated** systems admit full feedback linearization; **underactuated** systems lack sufficient actuators, so only **Partial Feedback Linearization (PFL)** is possible: one selects a set of degrees of freedom to linearize exactly, and the dynamics of the remaining passive degrees of freedom are "squeezed out".
- PFL comes in two types: **collocated** (linearizes the actuated degrees of freedom; always feasible) and **non-collocated** (linearizes the unactuated degrees of freedom; requires the coupling term to be nonsingular). Collocated PFL is often combined with energy shaping to achieve swing-up.

## vs.
- Difference from the Taylor [[Linear Quadratic Regulator (LQR)]] linearization about an equilibrium point: feedback linearization is a **globally exact** coordinate + feedback transformation (no approximation error within its domain of validity), whereas Taylor linearization is only a local approximation.

## Related
- [[Energy Shaping Control]]
- [[Acrobot and Cart-Pole]]
- [[Underactuation]]
- [[Manipulator Equations]]

## Appears in
- [[UR L05 - Acrobot and Cart-Pole]]
- [[UR L01 - Underactuation and Manipulator Equations]]
