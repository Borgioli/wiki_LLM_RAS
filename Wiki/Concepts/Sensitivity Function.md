---
type: concept
aliases:
  - Sensitivity
  - Sensitivity Function
  - Complementary Sensitivity
  - S + T = 1
  - Parameter Sensitivity
domains:
  - Robotics
tags:
  - concept
  - control
  - robustness
updated: 2026-09-19
sources: 3
---

**Sensitivity Function**: $S(s)=\dfrac1{1+L(s)}$ of the unity-feedback loop with $L=DG$. It is three things at once: ① **parameter sensitivity** -- if the plant drifts by 1%, the closed-loop transfer function drifts by $|S|$% ($S_G^{T}=\frac{\delta T/T}{\delta G/G}=S$); ② **error transfer function** -- $E=S\cdot R$, so at every frequency the tracking error is just the reference multiplied by $|S(j\omega)|$; ③ the backbone of **disturbance-to-error** -- the denominator of the disturbance transfer function is likewise $1+L$. The companion **complementary sensitivity** $T=\dfrac{L}{1+L}$ is the closed-loop transfer function itself, and the two always satisfy $\boxed{S+T=1}$.

## Why it matters / Motivation

- **What problem it solves**: the entire reason for feedback is that "the model is inaccurate and the environment has disturbances". Open-loop sensitivity is identically 1 (if $G$ drifts by 10%, the output drifts by 10%); $S$ tells you how far feedback pushes this 1 down, and at which frequencies it can hold it down. It collapses three requirements that sound different -- "robustness", "tracking accuracy" and "disturbance rejection" -- into **a single curve** $|S(j\omega)|$.
- **What would happen without it** (counterfactual): you would treat parameter sensitivity, steady-state error and disturbance rejection as three independent problems, each computed separately, and fail to see that they are governed by the same constraint $S+T=1$ -- and so you would think that "simply increasing the feedback gain more and more makes the sensitivity smaller everywhere". In fact, whatever is pushed down at low frequencies is bound to be paid back at high frequencies (a band with $|S|>1$ necessarily exists: the Bode integral / waterbed effect), and $M_s=\max|S|$ is the reciprocal of the shortest distance from $L$ to the point $-1$ on the Nyquist plot -- the sensitivity peak and the stability margin are one and the same thing.

## Prerequisites

- [[Block Diagram]] (closed loop $\frac{L}{1+L}$ and denominator $1+L$) → [[Laplace Transform]] (substitute $s=j\omega$ to read the frequency response) → (this concept)

You first need to be able to reduce a loop to $1+L$, and then get used to the idea that "substituting $s=j\omega$ into a transfer function gives the gain at each frequency"; otherwise $S$ is just a symbol, and you cannot read off the picture of "small at low frequencies, approaching 1 at high frequencies, with a peak in between".

## Variants / Family

- **General definition of parameter sensitivity**: $S_\theta^G=\dfrac{dG/G}{d\theta/\theta}=\dfrac{\partial G}{\partial\theta}\cdot\dfrac{\theta}{G}$. When the parameter appears only in one term $\theta s^j$ of the closed-loop denominator, $S=-\theta s^j/D(s)$, with no need to actually differentiate. ⚠️ Dr. Jin writes $S_T^G$ (superscript = affected quantity, subscript = drifting parameter), while [CT] writes $S_G^{T_{cl}}$; **the letters are exactly swapped**, but the structure is the same.
- **The sensitivity to the open-loop gain is $S$ itself**: $S_G^{T}=1-T=\frac1{1+L}$ ([CT] Eq. 4.22–4.25).
- **Exact result for the second-order prototype**: when $T=\frac{\omega_n^2}{s^2+2\zeta\omega_ns+\omega_n^2}$, $|S(j\omega)|>1\iff\omega>\omega_n/\sqrt2$, **independent of damping**; $M_s$ drops from 5.1 at $\zeta=0.1$ to 1.27 at $\zeta=0.707$.
- **Bode's original definition** is $1+L$, i.e. the reciprocal of the one on this page ([CT] footnote on book page 187); watch out for this when reading older literature.
- **Role in frequency-domain design**: the whole loop shaping chapter is about dealing with $S+T=1$ -- at low frequencies you want $T\approx1$ (accurate tracking), hence $S\approx0$; at high frequencies you want $T\approx0$ (no noise amplification), hence $S\approx1$; Nyquist / margins amount to computing $M_s$.

## vs.

- Difference from [[System Type]]: the type is the multiplicity of the zero of $S$ at $s=0$ -- a way of reading the same function as $s\to0$; this page is about reading it along the entire $j\omega$ axis.
- Difference from [[Robust Control]]: that is a whole methodology which formalizes "model uncertainty" and then optimizes $\|S\|_\infty$ and $\|T\|_\infty$; this page is only its most basic object.
- Difference from "gain margin / phase margin": the margins are distances at two specific points on the Nyquist plot, whereas $M_s$ is the reciprocal of the **shortest** distance, a single number that constrains both ($GM\ge\frac{M_s}{M_s-1}$, $PM\ge2\arcsin\frac1{2M_s}$).

## Related

- [[System Type]] · [[Second-Order System]] (the vehicle for the exact result) · [[Transient Response Specifications]] (small $\zeta$ ⟹ large $M_p$ and large $M_s$ are the same thing) · [[Block Diagram]] · [[Root Locus]] · [[Robust Control]] · [[BIBO Stability]]

## Appears in

- [[ECE451 L07 - Sensitivity, Tracking, and System Type]] -- the definition, the two sensitivities of $G=\frac{B}{s^2+As+B}$ with respect to $B$ and $A$ (rechecked with sympy), the identity $S_B^G=1-G$ that stitches the whole lecture together (not written in the original), the exact result for the $|S|>1$ band, and the $M_s$ frequency-sweep table.
- [[ECE451 L08 - System Type, Error Constants, and Regulation]] -- uses $\frac1{1+G}=S$ directly to derive $e_{ss}$, and carries the same denominator over to the disturbance transfer function $\frac{G}{1+DG}$.

## Next

- [[System Type]] -- why it is worth continuing: counting the zeros of $S$ at $s=0$ gives the entire theory of steady-state error.
- [[Root Locus]] -- why it is worth continuing: how $M_s$ changes with pole locations; the root locus is the first plot for looking at this; further on come Nyquist and margins ([CT] Ch6).
