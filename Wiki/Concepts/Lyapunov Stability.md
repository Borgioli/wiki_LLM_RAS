---
type: concept
aliases:
  - Lyapunov Function
  - Lyapunov Stability
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - stability
updated: 2026-08-03
sources: 9
---

**Lyapunov Stability** uses an "energy-like" function $V(x)$ to prove the stability of a nonlinear system **without solving for its trajectories**. The core of the **direct method (second method)**: if $V(x)$ is positive definite (zero only at the fixed point) and decreases monotonically along trajectories, $\dot V(x)=\frac{\partial V}{\partial x}f(x)\le0$, then the fixed point is stable. The damped pendulum is the textbook example: take the total energy $E$, compute $\dot E=-b\dot\theta^2\le0$, and you can conclude convergence without any analytical integration. It is a tool for stepping back from "optimal" to "good enough (completes the task, doesn't fall over)", and it is much easier than finding the optimal cost function.

## Why It Matters

- **Three kinds of stability**: i.s.L. (does not stray far, $\forall\epsilon\exists\delta$) → asymptotic stability (additionally $x(t)\to0$) → exponential stability ($\dot V\le-\alpha V$, which gives a convergence rate). Global asymptotic stability (GAS) further requires $V$ to be **radially unbounded** ($\|x\|\to\infty\Rightarrow V\to\infty$).
- **LaSalle's invariance principle**: when $\dot V\le0$ is not strict ($\dot V=0$ on some set), trajectories converge to the largest **invariant set** within that set, which makes up for the non-strict decrease.
- **Connection to HJB**: the Lyapunov conditions are a relaxed version of the [[Hamilton-Jacobi-Bellman Equation|HJB]] sufficiency conditions; the optimal cost function itself can often serve as a Lyapunov function.


## Prerequisites

- [[Manipulator Equations]] → [[Dynamic Programming]] → (this concept)

Listing [[Dynamic Programming]] as a prerequisite is deliberate: the Lyapunov conditions are essentially a **relaxed version of the HJB sufficiency conditions** — they do not require $V$ to be optimal, only that it decrease along trajectories. Only after seeing the strict version, the "optimal cost function", can you see clearly that Lyapunov analysis trades optimality for tractability rather than being a separate bag of tricks built from scratch.

## Variants / Lineage

- **Linear systems**: $V=x^TPx$, with $P$ obtained by solving the Lyapunov equation $PA+A^TP=-Q$.
- **Computing Lyapunov functions**: for polynomial systems, use [[Sums-of-Squares Optimization]] to search for $V$ automatically (cast as an SDP).
- **Orbital stability / limit cycles**: periodic orbits require transverse coordinates + time-varying Lyapunov functions; see [[Limit Cycle]].
- **Along trajectories (time-varying)**: combined with TVLQR for trajectory stabilization and "funnel" reachability proofs.

## vs.

- vs. [[Dynamic Programming]]: DP solves for the globally optimal cost function (hard); Lyapunov analysis only needs to find a decreasing $V$ to certify stability (easy), sacrificing optimality for tractability.

## Related

- [[Region of Attraction]] — sublevel sets of $V$ give inner estimates of the region of attraction
- [[Sums-of-Squares Optimization]] — automatically constructs/verifies $V$
- [[Hamilton-Jacobi-Bellman Equation]] — Lyapunov is its relaxation

## Appears in

- [[UR L02 - Nonlinear Dynamics and Phase Portraits]]
- [[UR L07 - Lyapunov Stability]]
- [[UR L08 - Computing Lyapunov Functions (SDP)]]
- [[UR L09 - Computing Lyapunov Functions (Sum of Squares)]]
- [[UR L12 - Trajectory Stabilization and TVLQR]]
- [[UR L23 - Feedback Motion Planning and Funnels]]
- [[UR L21 - Robust Policies]]
- [[QE Control Systems|QE Control Systems (2025)]] —— Problem 3(C) gives certificates in two ways, using $V=x^\top x$ and solving the Lyapunov equation; it also points out that $\|x\|^2$ works only because $A$ is **symmetric**, and that a non-normal Hurwitz matrix can exhibit transient growth.

## Next

- [[Region of Attraction]] —— from "stable" to "how large the stable region is", which is the quantity actually needed in engineering.
- [[Sums-of-Squares Optimization]] —— turns "finding a $V$" from a matter of inspiration into solving an SDP, and is the key to modernizing this line of work.
- [[Feedback Motion Planning]] —— funnel composition: assemble a global policy from a chain of local controllers, each with an ROA certificate.
