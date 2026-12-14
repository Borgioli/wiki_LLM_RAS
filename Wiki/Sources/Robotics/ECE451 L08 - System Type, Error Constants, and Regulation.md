---
type: source
domains: [Robotics]
source_path: "[[lecture_08_tracking_type_error_constant_regulation]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 08 (Notes04W)
date: 2026-09-16
aliases: [ECE451 Lecture 08, ECE 451 Lecture 8, Notes04W]
tags: [course, control-systems, system-type, error-constants, steady-state-error, regulation, disturbance-rejection, lecture]
updated: 2026-09-19
---

## TL;DR

ECE 451 Lecture 8 (Wednesday of week 4). It recasts the $e_{ss}$ of the [[ECE451 L07 - Sensitivity, Tracking, and System Type|previous lecture]] as a **structural statement**: unity feedback with open loop $G=\frac{N_1}{s^qD_1}$ ⟹ [[System Type|tracking type]] $=q$, error constant $K=N_1(0)/D_1(0)$, $e_{ss}=1/K$ ($q\ge1$) or $1/(1+K)$ ($q=0$) -- identical cell by cell to [CT] Table 4.1, except that $K_p/K_v/K_a$ are merged into a single $K$. The last two pages move the same machinery over to **disturbances**: regulation type $=\max(w,p)$ ($w$ = number of controller poles at the origin, $p$ = number of plant zeros at the origin), and **integrators built into the plant do not count**. Traced to the second half of [CT] §4.2.1 + §4.2.2 (book pages 189–195).

## Key Contributions / Claims

- ⚠️ **Notation flips**: in L07, $G$ is the closed loop $y/x$; from this lecture on, $G$ is the open-loop forward path and the closed loop is written $M=G/(1+G)$. The $e_{ss}$ formulas of the two lectures ($\lim sX(1-G)$ vs $\lim sX/(1+G)$) take different objects as input, so check whether the problem statement has a feedback loop.
- ⚠️ **The closed loop of the p.5 worked example $G=\frac{s+10}{s^3(s+7)}$ is unstable** (the characteristic polynomial $s^4+7s^3+s+10$ is missing the $s^2$ term; two sign changes in the Routh array; poles at $0.57\pm0.96j$; the RK4 time-domain response diverges). The "$e_{ss}=7/10$" he obtained is a purely algebraic result -- in the previous lecture he crossed out an unstable example on the spot using Routh, but not in this one. **Conclusion: the type / $e_{ss}$ he teaches is an algebraic definition, so answer algebraically on the exam**. The note also proves that this plant cannot be stabilized with either P or PD (the $s^2$ coefficient is independent of the gains).
- ✅ **The numerical annotations in red pen** (PDF modified one day after class, 102 Ink annotations, author unconfirmed) change "regulation type is $p$" to $\max(w,p)$ and add the $p<w$ case; the derivation in the note + six sets of sympy checks all hold, and once $p<0$ is allowed (the plant has integrators), everything unifies into **"type = total number of integrators in the loop − number of integrators between the injection point and the output"**.
- ✅ Three cross-checks: [CT] Example 4.4 (motor, P control is Type 1 for the reference and Type 0 for the disturbance) · HW3 Q5 (PI + step disturbance → 0, ramp → $1/k_i$) · [[QE Control Systems|QE A-2 (B)]] ("integrator lies upstream of the injection point").
- ⚠️ The final boxed result on p.7 **drops a minus sign** ($-y_{ss}$ is written as a positive $N_1(0)/D_1(0)$); [CT] keeps it ($e_{ss}=-B/Ak_P$). The magnitude is correct.
- Closes one open item from L07: he **uses only one error constant $K$** and does not distinguish $K_p/K_v/K_a$.

## Related Topics

- Concepts: [[System Type]] (this lecture is its structural definition + the canonical source for the regulation side) · [[Sensitivity Function]] ($1/(1+G)=S$, used directly in this lecture) · [[Routh-Hurwitz Criterion]] / [[BIBO Stability]] (p.5 counterexample) · [[PID Control]] (I term = $w+1$, D term fills in the missing term; the entry point to the next lecture) · [[Block Diagram]] (the disturbance transfer function $G/(1+DG)$ is a direct application of Mason)
- The lecture notes do not explicitly cover non-unity feedback or $p<0$; the note fills these in.

## Related sources

- [[ECE451 L07 - Sensitivity, Tracking, and System Type]] -- this lecture is its structured restatement; the bridge built by hand in L07 §6.2 = p.3 of this lecture.
- [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] -- **the next lecture**: the I term raises both types by 1, and the D term is what the missing-term counterexample on p.5 needs.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] -- the necessary condition "a missing term means instability" appears repeatedly in this lecture and in HW3.
- [[QE Control Systems|QE Control Systems (2025)]] -- Problem 1 (A)(B)(C) correspond respectively to this lecture's determining type by counting poles, the injection-point rule, and solving backward from $K_a$.

> For details, see the original: [[lecture_08_tracking_type_error_constant_regulation]] in the vault (includes a page-by-page transcription, triple confirmation of the unstable example via Routh / root finding / RK4, the derivation of $\max(w,p)$ with sympy verification, a side-by-side table of the formula skeletons for the two halves, free sanity checks, and five open questions).
