---
type: source
domains: [Robotics]
source_path: "[[lecture_20_drawing_nyquist_plots_jw_axis_poles]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, Fall 2026 — Lecture 20 (Notes08F + accompanying MATLAB)
date: 2026-10-16
aliases: [ECE451 Lecture 20, Notes08F]
tags: [course, control-systems, nyquist-plot, bode-plot, d-contour, matlab, lecture]
updated: 2026-10-17
---

## TL;DR

ECE 451 Lecture 20 (week 8 Friday, 5 handwritten pages + **accompanying MATLAB code**). Two examples show **how to actually draw a [[Nyquist Stability Criterion|Nyquist plot]]**: **Example 1**, $G=\frac{s+12}{s^2-2s+9}$, follows the standard route of "[[Bode Plot|Bode]] first, then translate" (convert to standard form $\frac43\cdot\frac{s/12+1}{(s/3)^2-2(1/3)(s/3)+1}$ ⟹ table of key frequencies ⟹ plot points in the complex plane), then solves $\angle G(j\omega_1)=180°$ to pin down the **negative real axis crossing at $-0.5$, with $\omega_1=\sqrt{33}=5.7446$**; **Example 2**, $G=\frac{s+10}{s^2+9}$, has poles $\pm3j$ **right on the imaginary axis**, so a **D-contour** (imaginary axis + two small semicircles + a large semicircle) must be used to go around them — the accompanying MATLAB assembles this contour segment by segment.

## Key Contributions / Claims

- ⭐ **Point B in Example 1 checks out three ways** (recomputed in the notes): crossing at $-0.5$ ⟹ [[Stability Margins|gain margin]] $K_1=2$; the closed loop $s^2+(K-2)s+(9+12K)$ at $K=2$ has roots exactly at $\pm j5.7446=\pm j\sqrt{33}$. **Both the critical gain and the critical frequency match.**
- **The negative real axis crossing must be found by solving equations, not by measuring**: set $G(j\omega_1)$ equal to a negative real number, separate real and imaginary parts, and solve for $(\omega_1,K)$ — this is **the same move in a different setting** as finding the imaginary-axis crossing of the root locus in [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points|L11]].
- **Imaginary-axis poles must be detoured around** ($G(j3)=\infty$); this is how the resonance exception of [[ECE451 L16 - Frequency Response - Sinusoid In, Same-Frequency Sinusoid Out|L16]] is handled at the plotting level. Take the small semicircle radius on the order of $10^{-3}$, and the large semicircle radius far larger than all characteristic frequencies (he takes 10).
- ⚠️ **The lecture notes have $d_1=0.001$, the code has `d1=0.005`**: they disagree (both are small enough, so the conclusion is unaffected). ⚠️ **The original txt file name mistypes the course number as `ECE4561`**.
- ⚠️ **In Example 2 he stops once the curve is drawn, with no encirclement count and no conclusion**. The notes complete it by rerunning the 20921-point contour from the code: net encirclements of $-1$ are 0 ⟹ $Z=0$, consistent with the closed loop $s^2+Ks+(9+10K)$ being stable for all $K>0$.
- ⚠️ **The second-order block in Example 1 has negative $\zeta=-\frac13$** (RHP poles $1\pm2.8284j$, $P=2$): **the magnitude is the same as for positive $\zeta$, but the phase goes the opposite way** — this determines which way the curve winds, and drawing it backwards flips the sign of $N$ entirely. He does not point this out; it is the most error-prone spot in this lecture.
- **MATLAB here is for verification, not for doing the calculation in your place** (the working convention of [[NOTES]]): the code only assembles the contour and then calls `plot(real,imag)`; in the exam you still have to draw it by hand.

## Coverage

- Concepts: [[Nyquist Stability Criterion]] (plotting and the D-contour) · [[Bode Plot]] (translation route) · [[Stability Margins]] (crossing ⟺ gain margin) · [[Frequency Response]]
- Not covered: the direction of phase for negative $\zeta$ · whether imaginary-axis poles count toward $P$ · the conclusion of Example 2.

## Related sources

- [[ECE451 L19 - Nyquist Criterion Z = N + P]] — the curve drawn in this lecture is the one whose encirclements that criterion counts.
- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] — the three-way cross-check of §3.1.
- [[ECE451 L17 - Four Bode Building Blocks and Reading System Type at Low Frequency]] — the only complete worked example of converting to standard form and using the four building blocks is in this lecture.
- [[QE Control Systems|QE Control Systems (2024–2026)]] — Category A frequency-domain problems often ask you to sketch the plot and determine stability.

> For details see the original: [[lecture_20_drawing_nyquist_plots_jw_axis_poles]] in the vault (page-by-page transcription, table of key frequencies, recomputation of point B and three-way cross-check, encirclement count from rerunning the contour with the MATLAB code, six free sanity checks).
