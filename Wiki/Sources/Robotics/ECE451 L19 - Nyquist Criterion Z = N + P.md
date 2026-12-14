---
type: source
domains: [Robotics]
source_path: "[[lecture_19_nyquist_stability_criterion_z_n_p]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 19 (Notes08W)
date: 2026-10-14
aliases: [ECE451 Lecture 19, Notes08W]
tags: [course, control-systems, nyquist-criterion, encirclement, resonant-peak, lecture]
updated: 2026-10-17
---

## TL;DR

ECE 451 Lecture 19 (week 8 Wednesday, 4 handwritten pages). **[[Nyquist Stability Criterion|Criterion]] $Z=N+P$**: $Z$ = number of closed-loop RHP poles, $P$ = number of open-loop RHP poles (**computed separately, not read off the plot**), $N$ = net number of clockwise encirclements of $-1$ by the Nyquist plot (counterclockwise counts as negative); $Z=0$ ⟺ closed loop stable. Worked example $G=\frac{10(s^2+2s+10)}{s^3-3s^2+10s+30}$: the [[Routh-Hurwitz Criterion|Routh]] first column $1,-3,20,30$ has 2 sign changes ⟹ $P=2$, and $N=-2$ on the plot ⟹ $Z=0$ **closed loop stable**. ⭐ **Open loop unstable, closed loop stable** — this is exactly why this criterion exists, and it is also the case where the naive margin reading of [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin|L18]] would give the opposite verdict.

## Key contributions / claims

- **The value of the criterion is that it "can decide even when the open loop is unstable"**: Routh needs the closed-loop polynomial, whereas Nyquist only needs the open-loop frequency response curve (which may be measured) and also gives margins as a bonus.
- ✅ **The worked example checks out consistently by three routes** (recomputed in the notes): the open-loop poles $2.3398\pm3.5193j$, $-1.6797$ ⟹ $P=2$ (consistent with the number of Routh sign changes); the roots $-5.7258$, $-0.6371\pm4.7221j$ of the closed-loop denominator $s^3+7s^2+30s+130$ are all in the left half-plane ⟹ $Z=0$ (consistent with $N+P=-2+2$).
- **To get $Z=0$ you need $N=-P$**: however many RHP poles the open loop has, the curve must encircle $-1$ that many times **counterclockwise**.
- ⚠️ **The sign convention for $N$ can only be inferred backwards from the worked example** (he labels "$N=-2$ anticlockwise" while the definition says "clockwise") ⟹ clockwise is positive. Self-check: when $P=0$ the criterion reduces to "no encirclement means stable".
- **With a gain $K$**: $N$ instead counts encirclements of $-\frac1K$, or equivalently encirclements of $-1$ by Nyquist($KG$); $P$ does not change with $K$. He sweeps $K=\frac12,1,2,4,8$: at $K=\frac12$, $Z=2$ and the system is unstable; for $K\ge1$ it is stable ⟹ **a system with a lower gain bound**.
- **$M_r$ and M-circles**: the resonant peak = the maximum radius of the Nyquist curve; on the vertical line $\operatorname{Re}G=-0.5$ the closed-loop gain is exactly 0 dB (the simplest special case of the [CT] M-circles; he only mentions it in one sentence).
- ⚠️ **He skips the argument principle** and states the conclusion directly; §2.1 of the notes adds a one-sentence version (the zeros of $1+G$ are the closed-loop poles, and its poles are the open-loop poles).

## Related topics

- Concepts: [[Nyquist Stability Criterion]] (primary source for this concept) · [[Routh-Hurwitz Criterion]] (tool for computing $P$) · [[BIBO Stability]] · [[Stability Margins]] (the approach that fails when $P\neq0$)
- Not covered: derivation of the argument principle · whether imaginary-axis poles count toward $P$ · general M-circles.

## Related sources

- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] — the previous lecture; this lecture supplies the premise it was missing ($P=0$).
- [[ECE451 L20 - Drawing Nyquist Plots - Bode Translation and Imaginary-Axis Pole Detours]] — how to draw the curve whose encirclements the criterion counts.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] — Routh is demoted here to a "tool for computing $P$".
- [[QE Control Systems|QE Control Systems (2024)]] — the QE may require **deriving** the criterion rather than just applying it.

> For details see the original: [[lecture_19_nyquist_stability_criterion_z_n_p]] in the vault (page-by-page transcription, independent recomputation of the worked example by three routes, a self-check method for the sign direction, the M-circle special case, six free checks).
