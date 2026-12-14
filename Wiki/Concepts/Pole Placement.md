---
type: concept
aliases:
  - State Feedback
  - Pole Assignment
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - design
updated: 2026-11-07
sources: 11
---

**Pole Placement**: for $\dot x=Ax+Bu$, apply state feedback $u=-Kx$, and the closed loop becomes $\dot x=(A-BK)x$. If $(A,B)$ satisfies [[Controllability]], then there exists a $K$ such that the eigenvalues of $A-BK$ equal **any** prescribed set of values (symmetric about the real axis). The design procedure is to match $\det[sI-(A-BK)]$ coefficient by coefficient with the desired characteristic polynomial.

## Why it matters / Motivation

- **What problem it solves**: it translates **time-domain specifications** such as "I want 10% overshoot and a 0.5 s settling time" directly into pole locations, and then into a gain matrix. This is the shortest path from specification to implementation.
- **What would happen if it disappeared** (counterfactual): one would have to rely on trial-and-error gain tuning or frequency-domain loop shaping (lead/lag networks), and the latter quickly gets out of hand for MIMO systems. The pole placement theorem also shows, in the reverse direction, why [[Controllability]] matters: it is the **necessary and sufficient** condition for this capability, and the eigenvalues of uncontrollable modes remain completely unchanged in $A-BK$.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Controllability]] → (this concept)

The order cannot be reversed: the poles can be placed arbitrarily **if and only if** the system is controllable. Perform the controllability test before designing; otherwise coefficient matching yields a system of equations with no solution or an underdetermined one, and the reason for this failure cannot be seen from the algebra itself.

## Variants / Lineage

- **Ackermann's formula**: the closed form for the SISO case, $K=[0\ \cdots\ 0\ 1]\mathcal{C}^{-1}\alpha_d(A)$.
- **[[Linear Quadratic Regulator (LQR)]]**: instead of specifying the poles, it minimizes a quadratic cost, and the pole locations emerge as a result. When there is no obvious answer to "where should the poles go" (especially for MIMO), LQR replaces the design freedom of $n$ poles with two weighting matrices, which are usually easier to tune.
- **The dual on the observer side**: [[State Observer]] design is pole placement on $(A^\top,C^\top)$, with $L=[\text{place}(A^\top,C^\top,\text{poles})]^\top$.
- **Augmentation with integral action**: to eliminate steady-state error, augment the state with $\dot x_I=r-Cx$ and then perform $(n+1)$-th order placement. This is the practical realization of the internal model principle.

## vs.

- Difference from [[Linear Quadratic Regulator (LQR)]]: pole placement **specifies** the closed-loop poles, whereas LQR **derives** them. The former maps directly to time-domain specifications, but in the MIMO case $K$ is not unique and may come out with huge gains; the latter automatically trades off performance against control effort and comes with built-in gain margin guarantees.
- Difference from **steady-state accuracy** (the most easily confused point): pole placement shapes only the **transient** and **does not set the DC gain**, so in general $y(\infty)\ne r$. To achieve zero steady-state error, an integrator or a precompensation gain $\bar N$ must be added separately. The former is robust; the latter depends on the nominal model.

## Related

- [[Controllability]] · [[State Observer]] · [[Linear Quadratic Regulator (LQR)]] · [[Output Feedback Control]] · [[Routh-Hurwitz Criterion]] · [[Root Locus]] · [[Transient Response Specifications]] (the source of the specifications for "where the poles should go") · [[Second-Order System]] · [[Lead-Lag Compensation]] (series compensation: does not require the full state, but the poles are still restricted to the new locus)

## Appears in

- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]]: the three inequalities for design synthesis ($\omega_n\ge1.8/t_r$, $\zeta\ge\zeta(M_p)$, $\sigma\ge4.6/t_s$) are precisely the basis for choosing target poles in weeks 10–12.
- [[QE Control Systems|QE Control Systems (2024)]]: Problem 3(A) places $K=[155.1\ \ 9]$ from a 10% overshoot and a 0.5 s settling time, and checks it against the desired characteristic polynomial using $\mathrm{tr}$ and $\det$; (B) specifically tests "pole placement $\ne$ zero steady-state error", giving two remedies, integral augmentation and precompensation, and the difference in their robustness.
- [[QE Control Systems|QE Control Systems (2026)]]: Problem 4(C) does the same thing on the dual side (observer pole placement).
- [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters]]: the upper limit of what classical methods can achieve: a two-parameter design (denominator $s^2+(c_1+P)s+(c_0+K)$, two adjustable quantities for two coefficients) can place **exactly** one pair of poles, $P=2\zeta\omega_n-c_1$, $K=\omega_n^2-c_0$. This is the cheap special case where "number of tunable parameters = number of coefficients to be placed"; one more pole would require full-state feedback.
- [[ECE451 L22 - Full State-Space Example with CCF and OCF]]: the first row of CCF consists of the characteristic polynomial coefficients, which is the preparatory form for placing poles with state feedback.
- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]]: any controllable system can be transformed to CCF via $P=\mathcal CM$; "place the poles in CCF and then transform back" is where Ackermann's formula comes from.
- [[ECE451 L24 - Reference Input Gain N and Pole Placement in CCF]]: the first time the course performs pole placement: in CCF, $A-BK$ is still in CCF, with $K_i=\beta_i-a_i$; the same lecture gives the reference input gain $N=1/G(0)$ (i.e., the precompensation $\bar N$ mentioned under "vs." on this page). Note addendum: state feedback does not move the zeros ($K$ cancels out entirely in the closed-loop numerator); the in-class MATLAB code wrote $\beta-a$ as $\beta+a$, so the poles were placed incorrectly yet the system remained stable.
- [[ECE451 L25 - State Feedback for Non-CCF Systems - Transform to CCF and Back]]: non-CCF case: transform to CCF with $P=\mathcal CM$, place $K_c$, then $K=K_cP^-1$; the 3×3 worked example agrees digit for digit with Ackermann's formula.
- [[ECE451 L26 - Observers - Error Dynamics A-LC and Solving for L by Duality]]: the dual side: the observer gain $L$ is the transpose of the $K$ placed on $(A^T,C^T)$.
- [[QE Control Systems - Syllabus]]: official syllabus for the Control Systems qualifying exam: linear systems (state feedback)

## Next

- [[Linear Quadratic Regulator (LQR)]]: why it is worth continuing: when "where should the poles go" no longer has an obvious answer, it offers a principled alternative.
- [[State Observer]]: why it is worth continuing: the $x$ required by state feedback usually cannot be measured, and the observer fills this gap.
