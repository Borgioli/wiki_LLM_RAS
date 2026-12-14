---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.8210-Underactuated Robotics/lecture_13_walking_claude]]"
authors: Russ Tedrake
venue: MIT 6.8210 Underactuated Robotics (Spring 2024)
date: 2024
tags: [course, robotics, control]
updated: 2026-06-08
---
## TL;DR
Enters contact dynamics, using simple walking models as the point of entry. Introduces two major frameworks: **limit cycle stability + Poincaré maps** (which reduce the stability of a periodic orbit to the stability of a discrete fixed point) and **hybrid systems + impact contact models** (continuous phases + velocity jumps at collisions). Starting from passive dynamic walkers (McGeer), it covers the rimless wheel, the compass gait, and the kneed walker.

## Key contributions / claims
- **Orbital stability**: The correct stability measure for a periodic orbit $\bx^*(t)$ is the shortest distance from the trajectory to the limit cycle, $\min_\tau\|\bx(t)-\bx^*(\tau)\|\to0$, rather than the distance to a time-varying reference point.
- **Poincaré (return) map** $P:S\to S$: take a section transverse to the flow and iterate discretely, $\bx_p[n+1]=P(\bx_p[n])$; eigenvalue magnitudes of the linearization at the fixed point $<1\Leftrightarrow$ the limit cycle is locally exponentially stable. One-dimensional maps are analyzed with a staircase diagram. **Van der Pol** is the classic example.
- **Two routes to contact modeling**: spring-damper soft contact (continuously differentiable but a stiff ODE) vs. **hybrid/impact contact** (continuous phases + inelastic impulsive collisions, reset map $\bx^+=\Delta(\bx^-)$, guard $\mathcal G$); the latter is better suited to trajectory optimization.
- **Hierarchy of simple walking machines**: rimless wheel (1 DoF, collision law $\dot\theta^+=\cos(2\alpha)\dot\theta^-$, analytical **return map** and fixed point $\omega^*_{\rm roll}$) → compass gait (4 DoF, small region of attraction) → kneed walker (more fragile, 4 velocity jumps).
- Stable gait = an exact balance between collision dissipation and gravitational (downhill) input; the region of attraction can be inner-approximated with SOS.
- Active propulsion (impulsive push-off, ground speed matching, SLIP one-step deadbeat control) can greatly improve efficiency and enlarge the region of attraction.

## Involves
- Entities: [[Russ Tedrake]] · [[MIT]]
- Concepts: [[Limit Cycle]] · [[Locomotion]] · [[Hybrid Dynamical Systems]] · [[Poincaré Map]] · [[Region of Attraction]]

## Related sources
- Previous lecture: [[UR L12 - Trajectory Stabilization and TVLQR]] · Next lecture: [[UR L14 - Trajectory Optimization for Hybrid Systems]]
- Related: [[RM L09 - Contact Simulation and Spatial Forces]]

> For details, see the original: `source_path`.
