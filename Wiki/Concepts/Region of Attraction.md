---
type: concept
aliases:
  - Convergence Region
  - RoA
  - Basin of Attraction
  - Region of Attraction
domains:
  - Robotics
tags:
  - concept
  - control
  - stability
updated: 2026-08-03
sources: 7
---

The **Region of Attraction (RoA)** of an asymptotically stable fixed point is the **set of all initial states** from which trajectories eventually converge to that fixed point. Since the exact RoA boundary generally cannot be obtained analytically, in practice one uses a **sublevel set** $\{x: V(x)\le\rho\}$ of a [[Lyapunov Stability|Lyapunov function]] as an **inner estimate**: as long as $\dot V<0$ everywhere within that sublevel set, it is an invariant set and lies entirely inside the true RoA.

## Why It Matters

- **From "is it stable" to "how large a region is it stable over"**: local controllers such as LQR are only effective in a neighborhood of the fixed point. The RoA quantifies "how large that neighborhood is", which is key to the trustworthy deployment of underactuated systems.
- **SOS certification**: for polynomial systems, RoA verification can be written as an [[Sums-of-Squares Optimization|SOS]] program. The basic formula is $-\dot V(x)+\lambda(x)(V(x)-\rho)$ is SOS ($\lambda$ is the S-procedure multiplier). The problem is convex when $\rho$ is fixed; when $\rho$ is a decision variable, it is bilinear and nonconvex, and the maximum $\rho$ is found by **bilinear alternation** or line search.
- **"Funnels" in feedback motion planning**: time-varying RoAs along a trajectory form a series of "funnels", which are chained together to cover the state space, achieving provable [[Feedback Motion Planning]].


## Prerequisites

- [[Lyapunov Stability]] → [[Sums-of-Squares Optimization]] → (this concept)

[[Lyapunov Stability]] answers "is it stable", while this page answers "over how large a region is it stable"; [[Sums-of-Squares Optimization]] provides the tool that turns the latter into a computable problem. **The order cannot be reversed**: the $V$ in the criterion $-\dot V(x)+\lambda(x)(V(x)-\rho)$ is SOS is precisely the Lyapunov function, and without it there is no way to even write down the SOS program.

## Variants / Lineage

- **Convex verification with fixed $\rho$** vs. **bilinear alternation** to search for the maximum RoA (alternately optimizing $V$ and $\rho$).
- **Time-varying RoA / funnels**: reachable sets along a trajectory, a dynamic generalization of the static RoA (L23).
- **Robust RoA**: construct a **common Lyapunov function** under parameter uncertainty, giving an inner estimate that holds for an entire family of systems.
- **Van der Pol time reversal**: a classic benchmark; after reversing time, the limit cycle boundary is the true RoA boundary.

## vs.

- Versus the **region of attraction of a limit cycle**: the RoA of a fixed point measures "distance to a point", whereas the region of attraction of a [[Limit Cycle|limit cycle]] measures "distance to an orbit" (orbital stability) and requires Poincaré map analysis.

## Related

- [[Lyapunov Stability]] — sublevel sets serve as inner estimates of the RoA
- [[Sums-of-Squares Optimization]] — SOS certification of the RoA
- [[Feedback Motion Planning]] — chaining funnels

## Appears in

- [[UR L02 - Nonlinear Dynamics and Phase Portraits]]
- [[UR L07 - Lyapunov Stability]]
- [[UR L09 - Computing Lyapunov Functions (Sum of Squares)]]
- [[UR L23 - Feedback Motion Planning and Funnels]]
- [[UR L08 - Computing Lyapunov Functions (SDP)]]
- [[UR L12 - Trajectory Stabilization and TVLQR]]
- [[UR L13 - Walking and Limit Cycles]]

## Next

- [[Linear Quadratic Regulator (LQR)]] — the most common object of application: LQR is only effective in a neighborhood of the fixed point, and this page quantifies that neighborhood.
- [[Feedback Motion Planning]] — "funnels": time-varying RoAs along trajectories are chained to cover the state space, yielding a provable global policy.
- [[Trajectory Optimization]] — funnels are laid along the nominal trajectories it produces.
