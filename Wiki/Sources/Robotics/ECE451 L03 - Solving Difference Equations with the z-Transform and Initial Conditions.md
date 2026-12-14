---
type: source
domains: [Robotics]
source_path: "[[lecture_03_difference_equations_z_transform]]"
authors: Handwritten classroom notes from UIC ECE 451 (author unconfirmed; not Ning Jin's LaTeX lecture notes)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 03 (Notes01F)
date: 2026-08-28
aliases: [ECE451 Lecture 03, ECE 451 Lecture 3, Notes01F]
tags: [course, control-systems, z-transform, difference-equation, digital-control, lecture]
updated: 2026-08-30
---

## TL;DR

ECE 451 Lecture 3 (Friday of week 1). It uses **a single example** to carry the discrete side of [[ECE451 L01 - Describing Systems with Differential and Difference Equations|Lecture 1]] all the way through: $y[n]-\tfrac56y[n-1]+\tfrac16y[n-2]=x[n]$, $x[n]=(-\tfrac12)^nu[n]$ — [[z-Transform|z-transform]] → transfer function → partial fractions → inverse transform → solution with initial values → MATLAB check. It is an **item-by-item mirror** of the continuous-side lecture ([[Laplace Transform|Laplace transform]], partial fractions, transfer function): the same machine in a different set of coordinates.

## Key Contributions / Claims

- **A difference equation is the discrete shadow of a differential equation**: $\frac{x[n]-x[n-1]}{T}\approx x'(t)$, argued in the original with a secant-line diagram. This approximation is not rhetoric — it is exactly the backward-difference (Backward Euler) discretization $s\approx(1-z^{-1})/T$, and the Tustin method of weeks 13–15 starts from the same place (see "Variants/Lineage" in [[z-Transform]]).
- **The poles must be separated by origin**: $\tfrac12,\tfrac13$ are the **system's** poles (roots of the denominator), while $-\tfrac12$ is **brought in by the input**. The original circles and labels the two kinds separately; this is the direct form that "natural response vs. forced response" takes in partial fractions. $-\tfrac12$ lies on the negative real axis ⟹ $(-\tfrac12)^n$ **alternates sign at every step**, a mode unique to discrete systems with no counterpart on the continuous side.
- ⭐ **His shift property carries no initial-value term** ($y[n-1]\to z^{-1}Y(z)$, without $+y[-1]$), and this choice determines the shape of the entire second half of the lecture: the initial values cannot enter $Y(z)$, so he has to fall back on the classical $y=y_h+y_p$ and then solve a 2×2 system of equations. **This runs in the opposite direction from the Laplace side, where "the initial conditions are handled in one pass by the differentiation property".** The raw note supplies the one-pass solution using the full shift theorem of the unilateral z-transform; after partial fractions, the extra term $\tfrac23-\tfrac16z^{-1}$ gives $P=1,Q=-\tfrac13$, **identical term by term to the $C_1,C_2$ he obtained by solving the system of equations** ✅ — two routes to the same destination, and the latter requires no simultaneous equations.
- ⚠️ **A terminology accuracy issue**: what he labels `particular` is not a particular solution in the classical sense. The classical particular solution contains only the forced mode $0.3(-\tfrac12)^n$ (substituting $K(-\tfrac12)^n$ verifies $K=3/10$), whereas his $y_p$ contains all three modes — in essence it is the **zero-state response**, and $y_h$ is the **zero-input response**. The final answer is unaffected (the coefficients are fitted to the sum), but this is a clean instance of the distinction "zero-state ≠ forced".
- **The original contains no calculation errors anywhere**. The raw note independently rechecked both $y_p$ and the complete solution by recursion on the difference equation, and all checks passed — unlike Lecture 2 (which has one sign error).

## Teaching Signals Worth Noting

- **The choice of notation has practical consequences**: he uses the form $\frac{A}{1-az^{-1}}$, whereas the z-transform table handed out (Kuo/ECE317) is organized by $\frac{z}{z-a}$. With the latter, partial fractions require first expanding $Y(z)/z$, otherwise everything is off by one step — his way of writing it naturally avoids this pitfall.
- **Inconsistent with the practice in the qualifying exam**: [[QE Control Systems|QE (2024) Problem 2]] uses the **forward** shift theorem with $y(0),y(1)$, while this lecture uses the **backward** one with $y[-1],y[-2]$. You need to know both, and they must not be mixed. This is the most valuable open item left by this source.
- **ROC is never mentioned**, and the sampling period $T$ is taken to be 1 by default. Every Category B problem in the qualifying exam carries $T$, so this gap has to be filled sooner or later.
- MATLAB is used only for after-the-fact verification: `tf` (the third argument `Ts` is the discrete/continuous switch; omit it and the results are completely wrong) · `impulse`/`step`/`lsim` · `filter` assumes zero initial values by default, so it cannot produce the complete solution with initial values.

## Involves

- Concepts: [[z-Transform]] (the center of this lecture; its canonical page was newly created in this ingest) · [[Linear Time-Invariant System]] (the difference-equation form of discrete LTI systems) · [[Zero-Order Hold]] (a close relative of this lecture's first-order approximation $s\approx(1-z^{-1})/T$) · [[Aliasing]] (the gaps concerning $T$ and ROC point to it)
- The source itself is a **scan with no text layer** (Canon iR-ADV 6870, 2026-08-28), and `pdftotext` returns nothing. The raw note is its **only searchable form** in the vault.

## Related sources

- [[ECE451 L01 - Describing Systems with Differential and Difference Equations]] — Lecture 1 of the same course. The credit card example there is a first-order instance of this lecture's criterion $|a|<1$.
- Lecture 2 (Laplace transform / partial fractions / transfer function, raw layer [[lecture_02_laplace_transfer_function]]) **does not yet have a source card**; this lecture corresponds to it item by item, and the two should be cross-linked once the card is added.
- [[QE Control Systems]] — the three Category B (sampled-data) problems are the exam form of this lecture's content; the difference-equation problem B-3 is of the same type as this lecture but uses the other shift theorem.

> For details see the original: [[lecture_03_difference_equations_z_transform]] in the vault (includes a page-by-page transcription, three independent verifications, two sections of supplements beyond the original, and five open issues).
