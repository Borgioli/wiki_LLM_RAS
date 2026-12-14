---
type: source
domains: [Robotics]
source_path: "[[lecture_18_nyquist_plot_gain_phase_margin]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 18 (Notes08M)
date: 2026-10-12
aliases: [ECE451 Lecture 18, Notes08M]
tags: [course, control-systems, nyquist-plot, gain-margin, phase-margin, lecture]
updated: 2026-10-17
---

## TL;DR

ECE 451 Lecture 18 (week 8, Monday, 5 handwritten pages). The [[Nyquist Stability Criterion|Nyquist plot]] = the two [[Bode Plot|Bode]] plots merged into one ($|G|$ as radius, $\angle G$ as argument), and **the only extra capability is counting encirclements**. This lecture only covers "how to measure" the two [[Stability Margins|margins]]: **gain margin** $K_1=\frac{1}{|G(j\omega_{180})|}$ ($1+K_1G=0\Rightarrow G=-\frac{1}{K_1}$ is a negative real number ⟹ $\angle G=180°$ fixes the frequency, the magnitude fixes the gain; for the intersection point $P$ on the Nyquist plot $\Rightarrow K_1=-\frac1P$); **phase margin** $A$ = the angle subtended from the unit-circle intersection to $-1$; $K$ scales up the curve, and $A$ shrinking to 0 is the critical case. ⭐ p.3 draws **the same critical $K$ in the three plots rlocus / bode / nyquist** side by side on one page.

## Key contributions / claims

- ⭐ **Three plots, one number**: the $K$ at which the root locus crosses the imaginary axis ($KK_0=210$ in §4 of [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points|L11]]) = the reciprocal of the magnitude where $\angle G=-180°$ on the Bode plot = $-\frac1P$ at the negative-real-axis intersection of the Nyquist plot. **The strongest cross-check in this course so far.**
- **$K_1<1$ does not mean "the margin is small" but "already unstable"**: his numerical examples $P=-3\Rightarrow K_1=\frac13$ (the gain must be reduced to one third), $P=-0.2\Rightarrow K_1=5$.
- **The two margins are measured at different frequencies**: gain margin where $\angle G=-180°$, phase margin where $|G|=1$ — not the same $\omega$.
- ⚠️ **This lecture assumes $P=0$ (open-loop stable) by default, and he does not say so**. The worked example in [[ECE451 L19 - Nyquist Criterion Z = N + P|the next lecture]] happens to have $P=2$, where the naive "safe as long as $-1$ is not encircled" gives the **opposite** conclusion. **This is the seam between the two lectures; think it through yourself before the exam.**
- **Relation to [[PID Control|Z–N]]** (added in notes): the $K_u$ obtained in method two of [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning|L09]], "tune $K$ to critical oscillation", **is the gain margin** — the physical operation there becomes a single reading off the plot here.
- When there is a pole on the imaginary axis, the path must bulge in a small semicircle to go around it (⚠️ he gives no criterion for which side to go around, see L19/L20).

## Involves

- Concepts: [[Stability Margins]] (the primary source for this concept) · [[Nyquist Stability Criterion]] (the plotting part) · [[Frequency Response]] · [[Root Locus]] (three-plot comparison)
- Not covered: the formula for phase margin (added in notes: $A=180°+\angle G(j\omega_c)$) · how to interpret the margins when $P\neq0$ · how much margin is considered good in engineering practice.

## Related sources

- [[ECE451 L19 - Nyquist Criterion Z = N + P]] —— **the next lecture supplies the premise missing from this one**; the margins in this lecture are its special case at $P=0$.
- [[ECE451 L20 - Drawing Nyquist Plots - Bode Translation and Imaginary-Axis Pole Detours]] —— the intersection $-0.5$ in Example 1 ⟹ $K_1=2$, which matches the closed-loop critical gain.
- [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points]] —— the root locus plot in the three-plot comparison.
- [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] —— $K_u$ = gain margin.

> For details see the original: [[lecture_18_nyquist_plot_gain_phase_margin]] in the vault (page-by-page transcription, written-out definitions of the margins, three-plot comparison table, six free sanity checks).
