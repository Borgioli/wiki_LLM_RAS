---
type: concept
aliases:
  - State Observer
  - Observer
  - Luenberger Observer
  - State Estimator
  - Estimator
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - estimation
updated: 2026-11-07
sources: 6
---

**State Observer**: when only the output $y$ can be measured, a model running in parallel is used to reconstruct an estimate $\hat x$ of the full state. The Luenberger observer is

$$\dot{\hat x}=A\hat x+Bu+L\,(y-C\hat x)$$

where $y-C\hat x$ is called the **innovation**. The error $e=x-\hat x$ satisfies

$$\dot e=(A-LC)e$$

so as long as $(A,C)$ satisfies [[Observability]], the poles of the error dynamics can be placed arbitrarily by choosing $L$, making $\hat x\to x$ converge at a specified rate.

## Why it matters / Motivation

- **What problem it solves**: state feedback $u=-Kx$ requires the full state, but in reality only part of the output is measurable. The observer turns "unrealizable full-state feedback" into "realizable output feedback".
- **What would happen if it disappeared** (counterfactual): designs that take the full state as input, such as [[Pole Placement]] and [[Linear Quadratic Regulator (LQR)]], would retain only theoretical value. The alternatives are direct output feedback (restricted structure, poles cannot be placed arbitrarily) or numerically differentiating the output (which amplifies noise). The observer also brings with it the **separation principle**: the controller and observer can be designed independently, and the closed-loop poles are the union of the two sets of poles -- this theorem splits one coupled $2n$-dimensional design problem into two $n$-dimensional problems.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Observability]] → (this concept)

The order cannot be reversed: whether $L$ can place the poles of $A-LC$ arbitrarily is **exactly** equivalent to whether $(A,C)$ is observable. Without first establishing observability, the observer design may have no solution at all -- and this does not reveal itself automatically when you blindly match coefficients.

## Variants / Lineage

- **Full-order vs. reduced-order (Luenberger reduced-order)**: since $y=Cx$ already directly provides information on $p$ states, only the remaining $n-p$ dimensions need to be estimated, which yields a reduced-order observer. The price is greater sensitivity to measurement noise.
- **[[Kalman Filter]]**: the stochastically optimal version of the observer. The structure is exactly the same, but $L$ is solved from the process noise and measurement noise covariances through a Riccati equation, rather than computed from specified poles. **Deterministic pole placement vs. stochastically optimal gain** are two ways of choosing the gain for the same construction.
- **Extended / Unscented Kalman Filter (EKF/UKF)**: nonlinear generalizations.
- **High-gain observer**: pushes the poles extremely far out for fast convergence, at the price of noise amplification -- an observer gain reaching $10^5$ in the qualifying exam is precisely a textbook instance of this phenomenon.

## vs.

- Difference from the [[Kalman Filter]]: the mathematical structure is the same (both are $\dot{\hat x}=A\hat x+Bu+L(y-C\hat x)$); the difference lies in where $L$ comes from. Luenberger solves backward from **specified poles**, while Kalman optimizes from **noise statistics**. Without noise, Luenberger is more direct; with statistical information about the noise, Kalman gives the mean-square optimum.
- Difference from **system identification**: an observer estimates the **state** (the model is known), whereas [[System Identification]] estimates the **model**.

## Related

- [[Observability]] · [[Kalman Filter]] · [[Pole Placement]] · [[Output Feedback Control]] · [[Controllability]] · [[Linear Time-Invariant System]]

## Appears in

- [[QE Control Systems|QE Control Systems (2026)]] -- Problem 4(C) goes through the whole process once: converting 10% overshoot + 0.05 s settling time into poles, the symbolic characteristic polynomial of $A-LC$ (all $\ell_i\ell_j$ cross terms cancel identically, which is a good self-check), and solving a system of three linear equations in three unknowns to get $L\approx[4.8\times10^5,-4.8\times10^5,5.0\times10^5]^\top$; it also discusses why this order of magnitude is an inevitable consequence of an overly fast design.
- [[ECE451 L22 - Full State-Space Example with CCF and OCF]] -- OCF = the transpose of CCF; the lecturer directly annotates it "observer", previewing observer design.
- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]] -- an observable system is transformed to OCF via $Q=(M^T\mathcal O)^{-1}$.
- [[ECE451 L26 - Observers - Error Dynamics A-LC and Solving for L by Duality]] -- this lecture formally covers observers: the error equation $\dot e=(A-LC)e$ (independent of $u$), solving for $L$ by duality, and the 2×2 example $L=(2,-3)^T$. ⚠️ The lecture slides were miscalculated in class (the wrong $L$ makes the observer diverge) and were corrected afterward with red pen + digital annotations; the notes add the shortcut of directly comparing coefficients for $n=2$ and the $CL=\mathrm{tr}A-\sum p_i$ self-check.
- [[QE Control Systems - Syllabus]] -- official qualifying exam syllabus for Control Systems: linear systems (observers and output feedback)

## Next

- [[Kalman Filter]] -- why it is worth continuing: changing $L$ in the same structure from "picking poles by hand" to "optimal according to noise statistics" is the step from classroom design to engineering practice.
- [[Output Feedback Control]] -- why it is worth continuing: the combination of observer + state feedback is precisely output feedback, and the separation principle pays off there.
