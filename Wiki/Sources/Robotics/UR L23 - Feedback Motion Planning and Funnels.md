---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_23_fb_planning_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Feedback motion planning: elevating local feedback controllers (together with their Lyapunov functions and regions of attraction) into "skill" abstractions that can interact with a high-level task planner. The core metaphor — **a Lyapunov function is a funnel** — and funnels can be composed sequentially; from Koditschek's juggling robots to LQR-Trees to the Spot control architecture, one idea spans 25 years.

## Key contributions / claims
- **The historical divide between planning and control**: feedback control (LQR/SOS, robust but local) and motion planning (trajectory optimization/RRT, scalable but with no robustness guarantees) were long separate; the central tension — **a single trajectory cannot be robust, but a certified invariant set (funnel) can**.
- **Lyapunov functions as funnels + the STRIPS analogy**: the sublevel set $\mathcal{F}_i=\{V_i\le\rho_i\}$ is a geometric representation of the region of attraction; it maps naturally onto the preconditions (region of attraction) and postconditions (inner convergence set) of STRIPS/PDDL skills, connecting continuous control to discrete high-level planning (including LLMs / Code as Policies).
- **Raibert → Koditschek**: intellectual lineage (Raibert's hopping, Mason's manipulation, Koditschek's funnel composition); Burridge-Rizzi-Koditschek 1999 first systematized "sequential composition of Lyapunov funnels".
- **Juggling systems / mirror law**: one-dimensional paddle-ball juggling, where the mirror law $r=-\kappa b$ makes impacts always occur at the origin, reducing to a one-dimensional Poincaré map; the energy regulation law $u=\kappa_0+\kappa_1(E-E_\text{des})$ gives the unimodal map a stable fixed point; extensible to two dimensions, three dimensions and multiple balls.
- **Funnel nesting / sequential composition condition**: $\{V_i\le\bar\rho_i\}\subseteq\{V_j\le\rho_j\}$ (inner convergence set ⊆ region of attraction of the next skill), certified with SOS + the S-procedure (for quadratic forms this reduces to ellipsoid containment); time-varying Lyapunov funnels can be joined at any time along a trajectory.
- **LQR-Trees** (Tedrake et al. 2010): RRT-style sampling + time-varying LQR + SOS funnel certification, yielding **probabilistic feedback coverage** (stronger than probabilistic completeness); a total ordering prevents chattering, and the algorithm terminates after N consecutive hits.
- **Swing-up to balance transition + online funnel libraries**: the end of the time-varying funnel for pendulum swing-up ⊆ region of attraction of the balancing LQR; offline parameterized funnel libraries (translation/rotation equivariance) + online composition/pruning (Majumdar's flight corridors, Spot); the perception bottleneck — depth perception errors do not conform to polytopic uncertainty.

## Involves
- Entities: [[Russ Tedrake]] · [[MIT]] · [[Toyota Research Institute]]
- Concepts: [[Region of Attraction]] · [[Lyapunov Stability]] · [[Feedback Motion Planning]] · [[LQR-Trees]] · [[Sums-of-Squares Optimization]] · [[Linear Quadratic Regulator (LQR)]] · [[Poincaré Map]] · [[Hybrid Dynamical Systems]]

## Related sources
- Previous lecture: [[UR L22 - Output Feedback and POMDPs]]
- Next lecture: [[UR L24 - Imitation Learning Wrap-Up]]

> For details, see the original text: `source_path`.
