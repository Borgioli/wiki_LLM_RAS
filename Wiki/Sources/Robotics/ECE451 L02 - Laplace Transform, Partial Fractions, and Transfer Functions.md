---
type: source
domains: [Robotics]
source_path: "[[lecture_02_laplace_transfer_function]]"
authors: UIC ECE 451 in-class handwritten notes (author unconfirmed, not Ning Jin's LaTeX lecture notes)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 02 (Notes01W)
date: 2026-08-26
aliases: [ECE451 Lecture 02, ECE 451 Second Lecture, Notes01W]
tags: [course, control-systems, laplace-transform, partial-fractions, transfer-function, lecture]
updated: 2026-08-30
---

## TL;DR

Second lecture of ECE 451 (Wednesday of week 1). It takes the differential equations left over from [[ECE451 L01 - Describing Systems with Differential and Difference Equations|Lecture 1]] **into the $s$-domain and back again**, walking through the whole chain `differential equation → algebraic equation → partial fractions → $y(t)$`, and carves out the transfer function and impulse response under zero initial conditions. The last two pages introduce the [[z-Transform|z-transform]] as the key to [[ECE451 L03 - Solving Difference Equations with the z-Transform and Initial Conditions|Lecture 3]]. **This lecture is the core of Exam 1** (five of the six homework problems fall here).

## Key Contributions / Claims

- **The differentiation property is the whole engine**: $\mathcal{L}\{f^{(n)}\}$ replaces $d/dt$ with multiplication by $s$ **and puts the initial conditions into the right-hand side of the equation**, so nonzero initial conditions and forced inputs are solved in one pass, with no need to find the homogeneous and particular solutions separately. The second-order example $y''+5y'+4y=x$, $y(0)=y'(0)=1$, $x=e^{-2t}u_s(t)$ demonstrates this from start to finish.
- **Zero initial conditions are a prerequisite for the transfer function to exist**; the notes mark this explicitly with "In case ⓪ zero initials". With nonzero initial conditions $Y(s)$ can still be solved for, but $Y/X$ no longer depends on the system alone. For the canonical discussion see [[Linear Time-Invariant System]].
- **The origins of the three exponentials must be kept apart**: $e^{-t},e^{-4t}$ come from the system's characteristic roots, while $e^{-2t}$ comes from the input pole. This is the same structure as "system poles $\tfrac12,\tfrac13$ vs input pole $-\tfrac12$" on the discrete side in Lecture 3.
- **Partial fractions with repeated poles**: the form of the expansion is a rigid rule (a root of multiplicity $m$ requires all $m$ terms); **only the highest-order term can be found by the cover-up method**, while the lower-order terms require the derivative formula or substituting values to assemble a system of equations. The notes use the latter.
- **The impulse response is the time-domain face of the transfer function**: $\delta\to X(s)=1\Rightarrow Y=H$, hence $h=\mathcal{L}^{-1}H$; together with the convolution property this delivers $y=h*x$. The loop of the whole lecture closes here — **the reason for going to the $s$-domain is that convolution is hard to compute while multiplication is easy**.

## Teaching Signals Worth Noting

- ⚠️ **The original has one sign error**: in the repeated-pole example, $D=\frac{4s^2+1}{(s+1)^3}\big|_{s=-4}$ is written as $+\frac{65}{27}$, but $(-3)^3=-27$, so it should be $-\frac{65}{27}$; the sign is carried all the way into the last line. The raw note has been corrected and confirmed by **two independent routes**: a term-by-term comparison with the Taylor expansion ($C=\frac53,B=-\frac{29}9,A=\frac{65}{27}$ all match), and "$Y\sim4/s^2$ ⟹ the coefficient of $1/s$ is zero ⟹ $A+D=0$". If this is a handout from the instructor, it is worth watching whether he corrects it himself.
- **$z\approx e^{s}$ is deliberately planted as foreshadowing**: page 1 annotates $e^{-st}$ with $(e^s)^t$, and only on page 6 does this pay off as the $z^{-n}$ in the definition of the z-transform. It is the same summation/integration kernel.
- ⚠️ **The z-transform definition in the notes uses the bilateral sum** ($n$ from $-\infty$), whereas the assigned textbook [DT] §4.1 uses the unilateral one. Lecture 3 shows that in practice he mixes "unilateral sum + zero-initial-value shifting" — **in problems involving initial values this difference has consequences**.
- **$\delta(t)$ is given only a naive definition** ($\infty$ / integral equal to 1), without mentioning that it is not an ordinary function; $\mathcal{L}\{\delta\}=1$ relies on the convention of taking the lower limit at $0^-$.

## Involves

- Concepts: [[Laplace Transform]] (the center of this lecture; the canonical page was newly created by this ingest and includes the three cases of partial fractions and two free checks) · [[Linear Time-Invariant System]] (transfer function and impulse response under zero initial values) · [[z-Transform]] (the lead-in on the last two pages)
- The source itself is a **scan with no text layer** (Canon iR-ADV 6870, 2026-08-26); `pdftotext` returns nothing. The raw note is its **only searchable form** in the vault. The first 4 pages are in pencil and the last 2 in blue pen; **the author is unconfirmed** (there is no Author field in the PDF metadata, unlike Jin's LaTeX notes for Lecture 1).

## Related sources

- [[ECE451 L01 - Describing Systems with Differential and Difference Equations]] —— This lecture deals precisely with the differential equations left there.
- [[ECE451 L03 - Solving Difference Equations with the z-Transform and Initial Conditions]] —— The same machine in a different set of coordinates. ⭐ **The two lectures handle initial values in opposite ways**: this lecture relies on the differentiation property to push the initial values into the $s$-domain and solve everything in one pass, whereas the shift property in Lecture 3 carries no initial-value terms, so one has to fall back on $y=y_h+y_p$. This contrast only becomes visible when the two cards are put together.
- [[QE Control Systems]] —— The common foundation of the three Category A (classical frequency-domain) problems.

> For details see the original: [[lecture_02_laplace_transfer_function]] in the vault (includes a page-by-page transcription, the completed derivations, two corrections, and four open questions).
