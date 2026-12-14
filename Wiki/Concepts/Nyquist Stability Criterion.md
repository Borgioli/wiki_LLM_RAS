---
type: concept
aliases:
  - Nyquist Plot
  - Nyquist Criterion
  - Nyquist Stability Criterion
  - D Contour
  - Nyquist Contour
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - stability
  - frequency-domain
updated: 2026-11-01
sources: 7
---

**Nyquist Stability Criterion**: determines **closed-loop** stability from the **open-loop** frequency response curve. Plot $G(j\omega)$ in the complex plane (with $\omega$ as a parameter; this curve is called the **Nyquist plot**), then

$$\boxed{Z=N+P}$$

$Z$ = number of right-half-plane poles of the closed loop $T=\frac{G}{1+G}$ ($Z=0$ ⟺ closed loop stable) · $P$ = number of right-half-plane poles of the **open loop** $G$ (computed separately using [[Routh-Hurwitz Criterion|Routh]] or root finding, **not read off the plot**) · $N$ = net number of **clockwise** encirclements of $-1$ by the curve (counterclockwise counted as negative).

To get $Z=0$, we need $N=-P$: **however many unstable poles the open loop has, the curve must encircle $-1$ that many times counterclockwise.**

## Why It Matters / Motivation

- **What problem it solves**: [[Routh-Hurwitz Criterion|Routh]] requires the closed-loop characteristic polynomial, and [[Root Locus]] requires an analytical model; Nyquist **only needs the open-loop frequency response curve**, and that curve can be **measured experimentally**. It is also the only graphical criterion that naturally handles **open-loop unstable** plants -- for such systems (magnetic levitation, inverted pendulum, this course's $\frac{10(s^2+2s+10)}{s^3-3s^2+10s+30}$), the intuition "keep the curve away from $-1$" gives the wrong verdict.
- **What would happen if it disappeared** (counterfactual): [[Stability Margins|gain/phase margins]] would lose their rigorous basis (the naive reading of the margins is only the special case $P=0$); the whole line of argument in robust control about the neighborhood of the $-1$ point, "how much uncertainty can there be while remaining stable," would have no starting point.

## Prerequisites

- [[Frequency Response]] → [[Bode Plot]] → (this concept); [[Routh-Hurwitz Criterion]] is also needed to supply $P$

The order cannot be reversed: $N$ is counted from the plot, and **the plot is usually first built from the Bode magnitude/phase asymptotes and then translated**; more importantly, $P$ is **not in the plot** -- without first having an independent algebraic stability tool, one of the three symbols in the criterion cannot be filled in, which is the most common sticking point for beginners.

## Variants / Lineage

- **D contour (Nyquist contour)**: strictly speaking, what is mapped is not the imaginary axis but the closed contour enclosing the entire right half-plane -- the imaginary axis + an infinite semicircle. When $G$ **has poles** on the imaginary axis (e.g., the $\pm3j$ of $\frac{s+10}{s^2+9}$), the contour must detour around them with small semicircles, otherwise $G=\infty$.
- **With gain $K$**: counting encirclements of $-\frac1K$ is equivalent to counting encirclements of $-1$ by Nyquist($KG$); $P$ does not change with $K$.
- **M circles / N circles**: contours of constant $|T|$ and $\angle T$ in the complex plane, which let closed-loop metrics be read directly from the open-loop plot; the vertical line $\operatorname{Re}G=-\frac12$ is the special case $|T|=1$.
- **Discrete version**: the contour is replaced by the region outside the unit circle; everything else is unchanged.

## vs.

- Difference from [[Bode Plot]]: the same information. Bode keeps $\omega$ explicit (convenient for hand sketching and for diagnosis by frequency band), while Nyquist hides $\omega$ in exchange for the ability to **count encirclements** -- and counting encirclements is the entire content of this criterion.
- Difference from [[Routh-Hurwitz Criterion]]: Routh is algebraic, exact, requires a model, and only answers "stable or not"; Nyquist is graphical, can use measured data, and also tells you **how far you are from instability** ([[Stability Margins]]).
- Difference from [[Root Locus]]: the root locus plots the trajectory of closed-loop poles as $K$ varies ($s$ plane); Nyquist plots the open-loop response at fixed $K$ ($G$ plane). **Root locus crossing the imaginary axis ⟺ Nyquist passing through $-1$ ⟺ a row of the Routh array vanishing -- three faces of the same critical gain.**

## Related

- [[Frequency Response]] · [[Bode Plot]] · [[Stability Margins]] · [[Routh-Hurwitz Criterion]] · [[BIBO Stability]] · [[Root Locus]] · [[Linear Time-Invariant System]]

## Appears in

- [[ECE451 L19 - Nyquist Criterion Z = N + P]] -- **the main source for this concept**: the criterion itself + the worked example $\frac{10(s^2+2s+10)}{s^3-3s^2+10s+30}$ (Routh gives $P=2$, the plot gives $N=-2$ ⟹ $Z=0$, closed loop stable, ✅ independently verified in the note by solving for the closed-loop roots); then sweeps $K=\frac12\dots8$ to show that this is a system with a **lower bound on gain**. ⚠️ The argument principle is skipped; ⚠️ the sign convention for $N$ can only be inferred backwards from the example.
- [[ECE451 L20 - Drawing Nyquist Plots - Bode Translation and Imaginary-Axis Pole Detours]] -- **plotting**: the Bode translation route, solving the equation for the negative real axis crossing ($-0.5$ @ $\omega=\sqrt{33}$), and the **D contour for imaginary-axis poles** (the accompanying MATLAB assembles it segment by segment; the note reruns it with 20921 points and counts the encirclements to supply the conclusion he did not state).
- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] -- the definition of the plot and the first appearance of the detour around imaginary-axis poles; ⚠️ that lecture assumes $P=0$ by default, and this criterion is its generalization.
- [[ECE451 Exam 2 - Review Outline (Notes09M)]] -- with a gain, $1+KG=0\Leftrightarrow G=-\frac1K$, so **count encirclements of $-\frac1K$**; the outline's figure, "upper semicircle going right = (+)", is consistent with clockwise being positive. ⚠️ The outline writes "$M_r$ of $\frac1{1+G}$" paired with `nyquist(G) grid on` (M circles = $|\frac{G}{1+G}|$), so the numerator was most likely omitted.
- [[ECE451 Exam 2 - Instructor Solutions (Notes09F)]] -- Midterm 2 P2 reads a gain margin of 4.1522 dB from the negative real axis crossing at $-0.62$; P3 counts encirclements of $-\frac1K$, $N=1,P=1\Rightarrow Z=2$, unstable.
- [[QE Control Systems - Syllabus]] -- official qualifying exam syllabus for Control Systems: frequency-domain methods (not tested in the past three exams)

## Next

- [[Stability Margins]] -- why it is worth continuing: the criterion answers "stable or not," while the margins answer "how far from instability," and the latter is the quantity actually used in design.
