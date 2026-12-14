---
type: concept
aliases:
  - Hybrid Systems
  - Hybrid Dynamical Systems
domains:
  - Robotics
tags:
  - concept
  - control
  - dynamics
  - locomotion
updated: 2026-06-08
sources: 6
---

**Hybrid Dynamical Systems** exhibit both **continuous flow** and **discrete jumps**: the system switches among a finite number of dynamic modes, is governed by smooth differential equations within each mode, and undergoes a finite jump in state at each switching instant. They are characterized by a triple:

- **Modes** $\{f_i(x,u)\}$: each contact configuration has its own set of smooth dynamics (even the state dimension can differ, e.g., $x,y$ in the SLIP flight phase and $r,\theta$ in the stance phase);
- **Guard functions** $\{\phi_{ij}(x)\}$: the zero level set gives the condition for switching from mode $i$ to $j$ (e.g., touchdown $z_\text{foot}=0$);
- **Reset maps** $\{\Delta_{ij}(x^-)\}$: impact mechanics gives the post-jump state $x^+$, and may change the dimension of the state space.

Contact (between foot and ground, between finger and object, at joint limits) is the typical source of hybrid systems.

## Why It Matters

- **Contact is a constraint rather than an obstacle**: at impact the velocity jumps instantaneously (discontinuous derivative), and the contact-phase equations switch from free flight to the [[Manipulator Equations|manipulator equations]] with constraint forces (including friction cones), so the smooth toolbox (LQR, Lyapunov, trajectory optimization) breaks down.
- **The essential structure of walking/running/jumping**: legged robot gaits, humanoid ZMP, and hopping robots are all hybrid systems; their steady-state behavior is a [[Limit Cycle|limit cycle]] rather than a fixed point.
- **The right coordinates can decompose a hybrid system**: breaking it down into analyzable continuous pieces (Poincaré sections / transverse coordinates) is the core idea of hybrid system control.

## Variants / Lineage

- **Known mode sequence**: multi-phase direct collocation, with one set of smooth dynamics per phase and reset constraints between phases.
- **Contact-implicit optimization**: uses complementarity constraints + time-stepping to optimize modes and trajectory simultaneously, without pre-specifying the contact sequence.
- **Mixed-integer formulation**: discrete mode choices are encoded as integer variables → [[Mixed-Integer Convex Programming]] (obstacle avoidance, footstep selection).

## vs.

- Compared with purely continuous systems: continuous systems are smooth and linearizable everywhere; hybrid systems are non-differentiable at the guards, so jumps and mode sequences must be handled explicitly.

## Related

- [[Limit Cycle]] — periodic steady state of hybrid systems
- [[Contact Mechanics]] — contact forces, friction cones, complementarity constraints
- [[Locomotion]] — the main application in walking/running
- [[Trajectory Optimization]] — hybrid/contact-implicit trajectory optimization
- [[Contact-Implicit Trajectory Optimization (CITO)]]

## Appears in

- [[UR L13 - Walking and Limit Cycles]]
- [[UR L14 - Trajectory Optimization for Hybrid Systems]]
- [[UR L15 - Contact and the SLIP Model]]
- [[UR L16 - Humanoid Robots and ZMP]]
- [[UR L17 - Mixed-Integer Programming and Obstacle Avoidance]]
- [[UR L23 - Feedback Motion Planning and Funnels]]
