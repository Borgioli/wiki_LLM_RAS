---
type: source
domains: [Robotics]
source_path: "[[lecture_12_departure_angle_jw_crossing_breakaway]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, Fall 2026 — Lecture 12 (Notes05F)
date: 2026-09-25
aliases: [ECE451 Lecture 12, ECE 451 Lecture 12, Notes05F]
tags: [course, control-systems, root-locus, departure-angle, marginal-points, breakaway-point, complex-poles, lecture]
updated: 2026-09-28
---

## TL;DR

ECE 451 Lecture 12 (Friday of week 5, 4-page handwritten scan). It supplies the angle missing from [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points|the previous lecture]]: the **departure angle of a complex pole**, $\angle(s-p_0)=\sum\psi-\sum\phi+180°+\frac{360°(\ell-1)}{q}$ ([CT] RULE 4), which comes simply from taking the limit $s\to p_0$ of the angle condition — the other zeros and poles are a finite distance from $p_0$, so the angles at which they see $s$ reduce to the angles at which they see $p_0$, leaving only one unknown. The lecture then uses $G=\frac{s^2+4s+8}{s(s^2+2s+101)}$ (zeros $-2\pm2j$, poles $0,-1\pm10j$) to run through both of the L11 procedures once more. **The open loop is a pair of almost undamped resonant poles ($\zeta=0.0995$) plus one integrator, and the whole lecture is about watching the zeros drag them to $\zeta=0.707$.**

## Key contributions / claims

- **$\psi$ always belongs to the zeros and $\phi$ always to the other poles**, where "other" applies only to the poles — these are the two symbols he annotated in blue on the handout, decoded in [[Table]] §7.3.
- ✅ **Imaginary-axis crossings: every $K$ obtained is negative** ($\omega^2=92.2403/8.7597\Rightarrow K=-2.1899/-23.0601$) ⟹ **the imaginary axis is not crossed for $K>0$**. This is not a calculation error but a proof of "stable for any positive gain". The note verifies this independently with [[Routh-Hurwitz Criterion|Routh]]: the two roots of the discriminant $4K^2+101K+202$ are exactly those same two negative numbers, and the parabola opens upward ⟹ it holds for all $K>0$. **The two routes meet at the same quadratic.**
- ⚠️ **The quartic equation and its four roots on p.4 are entirely struck out in red pen, and the page offers no replacement answer.** He took $2-3=-1$ to be $2+3=5$ (writing $5s^4+24s^3+260s^2+476s+80$). The correct equation is $s^4+8s^3-69s^2+32s+808=0$, with valid solutions **$s=-13.0957$ ($K=25.375$, where the complex branches break in) and $s=-2.9196$ ($K=62.472$, where they break away again)**; the $K$ values for the other two complex candidates have imaginary parts, so discard them outright — **"$K$ must be real" is a much faster check than the angle condition**.
- **Break-in and breakaway can both occur on a single locus**: the complex branches descend → reach the real axis at $K=25.375$ → all three roots are real (overdamped) → become complex again at $K=62.472$ → are drawn into the zeros. This is a pattern that neither of the L10/L11 examples shows.
- ⚠️ Two slips of the pen: the angle condition on p.1 is off by an overall minus sign (equivalent $\bmod 360°$, but the two forms must not be mixed within the same paper); the subscript in $\angle(s-p_2)\approx\angle(p_0-p_1)$ should be $p_2$.
- ✅ Additional calculation in the note: **the original never computes the departure angle for the worked example** — departing from $-1+10j$ it is $162.40°$ (verified using the direction angle of the closed-loop root at $K=0.5$); the arrival angle at the zero $-2+2j$ is $-137.36°$ (verified with $K=10^4$).

## Topics covered

- Concepts: [[Root Locus]] (departure / arrival angles, break-in and breakaway) · [[Routh-Hurwitz Criterion]] (the discriminant gives the same solution as the imaginary-axis crossing) · [[Second-Order System]] ($\zeta$ is pulled from 0.0995 to 0.707) · [[BIBO Stability]]
- Not covered: the arrival angle formula ([CT] 5.45, added in the note), examples with repeated poles $q>1$, the effect of the closed-loop zeros in this example on overshoot.

## Related sources

- [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points]] — **previous lecture**: this lecture is a second run-through of those three rules for a case with complex zeros and poles, and the departure angle is the limiting form of its angle condition.
- [[ECE451 L10 - Intro to Root Locus - Closed-Loop Pole Migration with K and Open-Loop Zero Attraction]] — the minimal example of zero attraction (a circle centered at the zero); this lecture is a more complex version of the same mechanism.
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] — the variation of $\zeta$ along the locus ($0.0995\to0.83\to$ overdamped $\to0.707$) is an exercise in reading damping on the $s$-plane.
- [[QE Control Systems|QE Control Systems (2024)]] — Problem 1(D) asks precisely for the departure angle of a complex pole (answer: $-26.6°$), using the same formula as this lecture.

> For details see the original: [[lecture_12_departure_angle_jw_crossing_breakaway]] in the vault (page-by-page transcription, derivation of the departure angle as a limit, zeros, poles and real-axis segments of the example, imaginary-axis crossings via both methods including Routh, correction of the struck-out step and the two breakaway/break-in points, root table for ten values of $K$ and the $\zeta$ trajectory, six free sanity checks).
