---
type: source
domains: [Robotics]
source_path: "[[lecture_06_step_response_specs_2nd_order]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 06 (Notes02F)
date: 2026-09-04
aliases: [ECE451 Lecture 06, Notes02F]
tags: [course, control-systems, step-response, overshoot, settling-time, damping-ratio, second-order, lecture]
updated: 2026-09-05
---

## TL;DR

ECE 451 Lecture 06 (Friday of week 2). The first five lectures were all about computing **where the poles are**; this lecture asks the reverse question for the first time: **what does the response look like with the poles there, and where should the poles go to get a response of a given shape.** The content is the definitions of the [[Transient Response Specifications|five time-domain specifications]] + the closed-form step response of the [[Second-Order System|second-order prototype system]] and four specification formulas. **Two pages, zero worked examples**; it is the first purely formula-based handout among the five lectures —— in effect [CT] §3.4 (book pp. 131–136) compressed into two pages.

## Key contributions / claims

- **$M_p$ is determined by $\zeta$ alone, independent of $\omega_n$**; $\omega_n$ only scales the time axis (increase it by a factor of $k$ and $t_r,t_p,t_s$ all shrink by a factor of $k$, with the waveform shape unchanged). Previously this was only geometric intuition on the s-plane; this lecture gives the proof by formula.
- **Of the four formulas, two are exact and two are approximate**. $t_p=\pi/\omega_d$ and $M_p=e^{-\pi\zeta/\sqrt{1-\zeta^2}}$ are **identities obtained by differentiating** the closed-form step response; $t_s\approx4.6/\sigma$ and $t_r\approx1.8/\omega_n$ are engineering approximations. On an exam, write $=$ for the first two and $\approx$ for the last two.
- ✅ **The closed-form step response was verified by symbolic inverse Laplace transform in sympy; its difference from the handout's expression simplifies to identically 0**; $t_p$ and $M_p$ are derived symbolically from that closed form, not fitted.
- ⚠️ **The errors of the two approximations have been quantified** (neither the handout nor the textbook does this): the true value of $t_s$ **jumps in steps** with $\zeta$ (numerical sweep with a 1% band: $3.8/\sigma$–$5.6/\sigma$, mean $4.47$), with $4.6$ falling in the middle, so the **error is ±20% and non-monotonic**; the true value $\omega_n t_r$ for $t_r$ rises monotonically from 1.06 ($\zeta=0.05$) to 2.88 ($\zeta=0.9$), and **$1.8$ is exact only at $\zeta=0.577$**, deviating by +36% at $\zeta=0.3$ and −27% at $\zeta=0.8$.
- ✅ **Closed an open item that had been pending for three weeks: Dr. Jin uses the 1% criterion**. Two independent pieces of evidence are consistent —— the figure on p.1 is explicitly labeled **±1%**, and the formula on p.2 is written as $4.6/\sigma$, where $4.6=\ln100$. None of the numbers previously computed in the vault with 1% need to change. ⚠️ **However, the ECE PhD qualifying exam uses 2%** (stated explicitly in parentheses in the problem statement, $4/(\zeta\omega_n)$): two settings, two numbers.

## Teaching signals worth noting

- ✅ **Traced back to [CT] §3.4 and matched expression by expression**: figure = Fig. 3.23 (book p. 132) · $t_r$ = Eq. (3.68) · closed form = (3.69) · $t_p$ = (3.71) · $M_p$ = (3.72) (**even the equality sign in $0\le\zeta<1$ is copied**) · $t_s$ = (3.73) (book p. 134). **Three consequences**: the exam scope can be anchored to those six pages · the Fig. 3.24 and design-synthesis Eqs. (3.74)–(3.76) he omitted can be filled back in · **he distinguishes $=$ from $\approx$ as accurately as the textbook does; it was not written casually**.
- ⚠️ **The word "prototype" carries three premises that the handout never mentions**: no finite zeros · exactly two poles · DC gain = 1. The third is the easiest trap on an exam —— **$M_p$ is a relative quantity, divided by the final value**; the peak of $\frac{10}{s^2+4s+25}$ is $0.4\times1.254=0.502$, not $1.254$.
- ⚠️ **The sentence defining $t_r$ on p.1 is unfinished** (the original breaks off at "The rise time tr is the time."). The operational definition can only be read from the figure: **10%→90%** —— and this is exactly the definition that the constant $1.8$ corresponds to; change the definition and the constant is wrong.
- ⚠️ **Typo in the last denominator term on p.2**: written as $w_n^2$ (Latin w, whereas the two earlier instances are both $\omega$). It does not affect the content.
- **At $\zeta=0$, one of the four formulas breaks down**: $t_s=4.6/0=\infty$ (a constant-amplitude oscillation never enters the band), while $M_p=100\%$ still holds. $\zeta=0$ is the [[BIBO Stability|marginal]] case.
- **The handout contains nothing at all on the reverse use (design synthesis)**, yet that is what this course will actually need: each of three specifications makes one cut in the s-plane ($t_r\to$ circle · $M_p\to$ wedge bounded by rays · $t_s\to$ vertical line), and the intersection is the admissible pole region —— the target of [[Root Locus]] and of the week 10–12 pole placement.
- 📄 Unlike the previous four: **LaTeX written by Jin himself** (DVI → PScript5 → Distiller), **has a text layer** so `pdftotext` can be run directly, **no annotations** (`/Annot` count 0). The PDF was created on 2026-09-03 09:06 CDT, i.e., the day before class.

## Related topics

- Concepts: [[Transient Response Specifications]] (five specifications and four formulas; canonical page newly created by this ingest) · [[Second-Order System]] (model and s-plane geometry; canonical page newly created by this ingest) · [[Laplace Transform]] (the closed-form step response is just completing the square for $\mathcal{L}^{-1}\{G/s\}$ + frequency shift) · [[Root Locus]] (design synthesis is its target) · [[Pole Placement]] (week 10–12 selects target poles using the same three inequalities) · [[BIBO Stability]] (stability is the premise for the specifications to be defined)
- **The handout itself has no worked example**; the only worked example is HW2 Q6 in the raw layer ($s^2+4s+33\Rightarrow M_p=e^{-2\pi/\sqrt{29}}=31.14\%$).

## Related sources

- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] —— **the previous lecture answers "is it stable", this one answers "how well is it stable"**. The table of $K$ versus overshoot in §4.5 there uses exactly the four formulas of this lecture; "$\sigma$ is independent of $K$ ⟹ tuning $K$ cannot change $t_s$" is a conclusion visible only when the two lectures are combined.
- [[ECE451 L02 - Laplace Transform, Partial Fractions, and Transfer Functions]] —— the closed-form derivation in this lecture contains not a single new step; it is all partial fractions + frequency shift from that lecture.
- [[QE Control Systems|QE Control Systems (2025–2026)]] —— "10% overshoot + 2% settling time → dominant poles → state feedback / observer" is a direct application of this lecture's design synthesis, with 4.6 simply replaced by 4. ⚠️ **The criteria differ; check the parentheses in the problem statement.**

> For details see the original: [[lecture_06_step_response_specs_2nd_order]] in the vault (includes a page-by-page transcription, item-by-item verification of the four formulas with an error table, expression-by-expression tracing to [CT], design synthesis and free checks, and five open questions).
