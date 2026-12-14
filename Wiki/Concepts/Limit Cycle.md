---
type: concept
aliases:
  - Limit Cycle
  - Periodic Orbit
  - Orbital Stability
  - Poincaré Map
domains:
  - Robotics
tags:
  - concept
  - control
  - stability
  - locomotion
updated: 2026-06-08
sources: 5
---

A **limit cycle** is an **asymptotically orbitally stable (or unstable) periodic solution** $x^*(t)=x^*(t+T)$ of a dynamical system. When analyzing periodic orbits, one cannot carry over the fixed-point criterion $\|x(t)-x^*(t)\|\to0$ (the distance between two points at different phases on the cycle does not converge). Instead, one uses **orbital stability**: measure the distance from the trajectory to the entire orbit, $\min_\tau\|x(t)-x^*(\tau)\|\to0$. The steady-state gait of a walking robot is precisely a limit cycle, so the language of stability is thereby generalized from fixed points to periodic orbits.

## Why It Matters

- **The correct notion of stability for walking/running**: passive dynamic walkers (McGeer, Collins-Ruina) have no motors and no controller, yet maintain a stable limit cycle gait on a gentle slope using gravity alone, revealing that walking is essentially passive dynamics dominated by gravity and inertia.
- **Dimension-reduced analysis with the Poincaré map**: take an $(n{-}1)$-dimensional section $S$ transverse to the flow and define the return map $x_p[n{+}1]=P(x_p[n])$, which converts the orbital stability of the limit cycle into the stability of a **discrete-time fixed point** (it is stable if the eigenvalues of the Jacobian of $P$ at the fixed point lie inside the unit circle).
- **Control can be designed directly on the Poincaré map**: design an [[Linear Quadratic Regulator (LQR)|LQR]] or deadbeat controller for the apex map of SLIP, stabilizing the gait with one discrete decision per step.

## Variants / Taxonomy

- **Stable / unstable / neutral**: the constant-energy curves of a conservative pendulum are neutral periodic orbits and are usually **not** called limit cycles.
- **Van der Pol oscillator**: the classic example with no analytical expression for its limit cycle, analyzed numerically via the Poincaré map.
- **Transverse coordinates**: generalize the single-point section to a section that moves continuously along the cycle, so that Lyapunov analysis and transverse LQR can distinguish trajectory stability from orbital stability.
- **Existence**: the Poincaré-Bendixson theorem gives a sufficient condition (a compact invariant set containing no fixed points must contain a closed orbit).

## vs.

- Versus fixed-point stability ([[Lyapunov Stability]]): for a fixed point one measures the distance to a point; for a limit cycle one measures the distance to the orbit, where the phase degree of freedom requires taking $\min_\tau$.

## Related

- [[Hybrid Dynamical Systems]] — walking limit cycles often include collision jumps
- [[Locomotion]] — a gait is a limit cycle
- [[Lyapunov Stability]] — stability analysis, orbital version
- [[Contact-Implicit Trajectory Optimization (CITO)]]

## Appears in

- [[UR L13 - Walking and Limit Cycles]]
- [[UR L14 - Trajectory Optimization for Hybrid Systems]]
- [[UR L15 - Contact and the SLIP Model]]
- [[UR L19 - Stochastic Dynamics]]
- [[UR L23 - Feedback Motion Planning and Funnels]]
