---
type: source
domains: [Robotics]
source_path: "[[lecture_10_root_locus_introduction]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 10 (Notes05M)
date: 2026-09-21
aliases: [ECE451 Lecture 10, Notes05M]
tags: [course, control-systems, root-locus, breakaway-point, open-loop-zero, lecture]
updated: 2026-10-05
---

## TL;DR

ECE 451 Lecture 10 (Monday of week 5, start of [CT] Ch5). Only 2 pages with two second-order examples that can be worked by hand, and **not a single sketching rule is taught**; the purpose is to build intuition. Example 1, $\frac{K}{s(s+2)}$: the closed-loop poles are $-1\pm\sqrt{1-K}$; the two poles move toward each other on $[-2,0]$, meet at $-1$ ($K=1$), and then separate vertically along $\mathrm{Re}\,s=-1$. Example 2, $G=\frac{s+3}{s(s+2)}$: dividing the characteristic equation by $K$ gives $\frac1Ks(s+2)+(s+3)=0$, which proves that as $K\to\infty$ a root tends to the open-loop zero $-3$. The source is [CT] §5.1 (book pages 234–239); Example 1 has the same structure as Example 5.1 ($c=1\to2$).

## Key contributions / claims

- ✅ The formulas and the case split in Example 1 are both correct; $\zeta=1/\sqrt K$ and $\sigma$ is pinned at 1 ⟹ **when only the gain is tuned, you can have either fast or stable response, not both** (for $\zeta=0.5$ take $K=4$; $t_s\approx4$ s regardless of $K$).
- ✅ The shape of the Example 2 sketch is correct, and the note adds the numbers: **the complex segment is a circle with center $-3$ and radius $\sqrt3$** (derived from $\mathrm{Im}\,K=0$), with the breakaway point at $-1.268$ ($K=0.536$), the break-in point at $-4.732$ ($K=7.464$), and the worst damping $\zeta_{\min}=0.816$ @ $K=2$. For large $K$, one root lies close to $-3$ and the other is $\approx-K$, checked with numpy up to $K=1000$.
- ⚠️ His derivation only finds the branch that goes into the zero; **the other branch, which goes to $-\infty$ along $180°$,** is hidden by the $\frac1K s^2$ term (it is drawn in the sketch but not mentioned in the derivation). On p.2 he himself changed "poles of $1+KG$" to "roots of", and the correction is right: the closed-loop poles are the zeros of $1+KG$.
- The note's interpretation (not stated in the original): **Example 2 = adding a PD controller** $K(s+3)$ to the same plant as in Example 1. The zero pulls the complex branches into a circle, which is what "adding damping" with the [[PID Control|D term]] looks like on the root locus.
- ✅ Both examples were run through the rules in the same-day handout ([[Table]] §7: asymptotes, the odd-number rule for real-axis segments, solving two equations simultaneously for the breakaway points, $s=j\omega$ for the imaginary-axis crossings), and everything matches. Neither example crosses the imaginary axis ⟹ stable for all $K>0$, consistent with the [[Routh-Hurwitz Criterion|Routh]] condition that "all second-order coefficients are positive".

## Involved topics

- Concepts: [[Root Locus]] (first formal treatment in this course) · [[Routh-Hurwitz Criterion]] (imaginary-axis crossing = Routh critical $K$) · [[Second-Order System]] (choosing $K$ on the root locus = choosing $\zeta,\omega_n$) · [[PID Control]] (Example 2 = PD)
- Not covered: sketching rules (the handout was distributed the same day; expected in the next lecture); root locus for $K<0$; the effect of the closed-loop zero in Example 2 on overshoot. —— ⬆️ **Backfilled 2026-10-05**: the last item gets an extreme worked example in [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters|L15]] ($M_p$ prototype estimate 1.52% vs. actual 61.4%); and Example 2 itself is used unchanged in [[ECE451 L14 - Effects of Added Zeros and Poles, Lead and Lag Compensators|L14]] as the "first try" for a [[Lead-Lag Compensation|lead compensator]].

## Related sources

- [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] —— **previous lecture**: $K_u$ in the second Z–N method is the $K$ at which the root locus crosses the imaginary axis; the zero in Example 2 is the D term.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] —— the vertical line for $\frac{K}{s(s+4)}$ in that lecture was already a root locus; this lecture gives it a name.
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] —— conversion between $\zeta$, $M_p$, $t_s$ and pole locations.
- [[QE Control Systems|QE Control Systems (2024)]] —— Problem 1 is how the full set of root locus rules gets examined; this lecture has not yet covered those rules.

> For details see the original: [[lecture_10_root_locus_introduction]] in the vault (includes page-by-page transcription and ASCII sketches, numpy root table, derivation of the circle equation, PD interpretation, item-by-item reconciliation against the handout rules, free sanity checks, and five open questions).
