---
type: source
domains: [Robotics]
source_path: "[[lecture_13_break_points_departure_arrival_angles]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, Fall 2026 — Lecture 13 (Notes06M)
date: 2026-09-28
aliases: [ECE451 Lecture 13, ECE 451 Lecture 13, Notes06M]
tags: [course, control-systems, root-locus, departure-angle, arrival-angle, breakaway-point, lecture]
updated: 2026-09-28
---

## TL;DR

ECE 451 Lecture 13 (Monday of week 6, 5-page handwritten scan). **No new rules**; the whole class does just one thing: it works the example $G=\frac{s^2+4s+8}{s(s^2+2s+101)}$ from [[ECE451 L12 - Pole Departure Angles and Complex Pole Examples|the previous lecture]] all the way through — ① redoes the breakaway points, giving "real root: $-13.0957$, $-2.9196$"; ② computes the departure angle by hand, angle by angle, to get $162.4008°$, then takes a nearby point $-1.21+10.1j$ on the locus and measures the angle as a numerical check ("error < 5%"); ③ covers the **arrival angle**, which the previous lecture did not mention at all, obtaining $-137.3614°$. **This is the first time the course has computed a third-order example with complex poles and zeros from start to finish**; it is manual grind rather than concept.

## Key contributions / claims

- ⭐ **All three numbers agree digit for digit with the supplementary calculations in the [[ECE451 L12 - Pole Departure Angles and Complex Pole Examples|L12]] note**. In that lecture's handout, the breakaway-point expression was crossed out in red with no replacement answer, the departure angle was given only as a formula without evaluating this example, and the arrival angle was not covered at all; the values $-13.0957/-2.9196$, $162.40°$, and $-137.36°$ that the vault note filled in independently have now been **confirmed by the lecturer himself**, and L12's three open items have been backfilled and closed.
- **The real difficulty with departure / arrival angles is two mechanical errors**, not the concept: **the quadrant of atan** ($\angle(-1+10j)=+95.7106°$, not the $-84.29°$ that a calculator gives directly) and **the sign of the last term** ($+180°$ for departure, $-180°$ for arrival; on p.5 he first wrote "+18", then crossed it out and changed it to $-180$).
- ⚠️ **On p.4, $\phi_1$ is written as $-95.7106°$** (it should be $+95.7106°$), but the positive value is used in the sum, so $162.4008°$ is correct — that minus sign comes from copying down the term "$-\phi_1$", sign and all. He himself drew a small diagram beside it as a reminder of the quadrant trap ("$\frac{10}{-1}$ or $\frac{-10}{1}$").
- **His self-check method is worth stealing**: take a point on the locus right next to $p_0$, measure $\angle(s-p_0)$ directly, and compare it with the formula's answer; agreement within 5% passes. Recomputing gives $154.54°$ vs $162.4008°$, a difference of $4.8\%$ — **his tolerance judgment is accurate**. This is the only independent test available in an exam that does not rely on the original calculation.
- **Sign symmetry between arrival and departure angles**: $\angle_{\text{arr}}=\sum\phi-\sum\psi_{\text{other}}-180°$. Both come from the [[Root Locus|angle condition]]; the unknown term carries a negative sign on the pole side (moving it across flips the sign ⟹ $+180$) and a positive sign on the zero side (⟹ $-180$).
- **Exam signal**: [[HW4]] did not test departure angles, yet this lecture spent a whole session on them again ⟹ **the departure angle is the only algorithm in this course that was "taught over two lectures, given an entire session of computation, and never practiced in homework"**, making it the highest risk for Exam 2.

## Coverage

- Concepts: [[Root Locus]] (complete worked example of departure / arrival angles, breakaway-point correction) · [[Second-Order System]] (the locus branch along which the resonant pole with $\zeta=0.0995$ is pulled away by the zero)
- Not covered: the magnitude condition $|K|=1/|G(s_1)|$ (missing since L11) · departure-angle examples for repeated poles with $q>1$ · root-locus design (adding a compensator).

## Related sources

- [[ECE451 L12 - Pole Departure Angles and Complex Pole Examples]] — **the previous lecture; this one is its continuation and correction**: same example, same set of formulas, filling in the crossed-out breakaway points and the uncovered arrival angle.
- [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points]] — both angle formulas in this lecture are limiting forms of that lecture's angle condition; solving the two simultaneous equations for the breakaway points is a direct application of the proof on its last page.
- [[ECE451 L10 - Intro to Root Locus - Closed-Loop Pole Migration with K and Open-Loop Zero Attraction]] — the minimal example of zero attraction; this lecture is the version of the same mechanism with all the angles worked out.
- [[QE Control Systems|QE Control Systems (2024)]] — Problem 1(D) asks for the departure angle of a complex pole (answer $-26.6°$), using the same four-angle addition and subtraction as this lecture.

> For details, see the original: [[lecture_13_break_points_departure_arrival_angles]] in the vault (page-by-page transcription, item-by-item reconciliation table against L12, independent recomputation of the eight angles, the quadrant trap and sign notation, verification of his 5% check method, six free checks, and an exam risk table).
