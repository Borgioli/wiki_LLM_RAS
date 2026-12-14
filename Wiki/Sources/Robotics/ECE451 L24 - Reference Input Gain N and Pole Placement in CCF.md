---
type: source
domains: [Robotics]
source_path: "[[lecture_24_reference_adjustor_full_state_feedback_ccf]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 24 (Notes11M)
date: 2026-11-02
aliases: [ECE451 Lecture 24, ECE 451 Lecture 24, Notes11M]
tags: [course, control-systems, state-space, state-feedback, pole-placement, reference-input, lecture]
updated: 2026-11-07
---

## TL;DR

ECE 451 Lecture 24 (Monday of week 11, 8 handwritten pages + two MATLAB files). Three things: ① for the step steady state, setting $\dot x=0$ gives $y_{ss}=(D-CA^{-1}B)\beta=G(0)\beta$; ② the **reference input gain** $N=1/(D-CA^{-1}B)=1/G(0)$ is placed before the input so that $y_{ss}=\beta$; ③ **full-state feedback** $u=r-Kx$ turns $(A,B,C,D)$ into $(A-BK,B,C-DK,D)$; if the original system is in CCF, the closed loop is still in CCF, and pole placement only requires $K_i=\beta_i-a_i$ (coefficients of the target polynomial minus coefficients of the original characteristic polynomial).

## Key contributions / claims

- ⭐ **State feedback does not move zeros (added in notes)**: in CCF, after combining the closed-loop transfer function over a common denominator, the numerator is $=Ds^n+\sum(c_i+Da_i)s^{n-i}$, and $K$ cancels out entirely (verified symbolically with sympy). Corollary: the closed-loop DC gain is determined only by the constant term of the denominator — in the L25 example, the open loop has $G(0)=12.7$ and the closed loop $-12.7$.
- **Three implicit assumptions behind $N$ (added in notes)**: $A$ is stable (otherwise the steady state is never reached, so in practice $N$ is always computed for the closed loop), $A$ is invertible, and $G(0)\ne0$; moreover, $N$ depends on the nominal model and is not robust to parameter errors (compare with integral control).
- ⚠️ **Sign bug in the in-class MATLAB record**: `K=[6,11,6]-A(1,:)` is actually $\beta+a$, so the closed-loop poles land at $-1.77\pm2.23j,\,-0.54$ instead of $-1,-2,-3$, yet the system is still stable and `pzmap` does not reveal the problem; the post-class `.m` file was changed to `a=-A(1,:)`. This is what "pay attention on the signs" on p.8 of the lecture notes refers to.

## Topics involved

- Concepts: [[Pole Placement]] · [[Linear Time-Invariant System|state-space representation]] (CCF) · [[Controllability]] (CCF is always controllable) · [[System Type]] (relationship between $N$ and steady-state error)

## Related sources

- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]] —— $P=\mathcal CM$, which transforms an arbitrary system into CCF; this lecture only handles the case that is already in CCF.
- [[ECE451 L25 - State Feedback for Non-CCF Systems - Transform to CCF and Back]] —— next lecture: $K=K_cP^{-1}$ for the non-CCF case.
- [[ECE451 L07 - Sensitivity, Tracking, and System Type]] —— steady-state error via the final value theorem; $y_{ss}=G(0)\beta$ in this lecture is its state-space form.

> For details, see the original: [[lecture_24_reference_adjustor_full_state_feedback_ccf]] in the vault (page-by-page transcription, derivation of $N$, the common-denominator step showing that zeros are unchanged, reproduction of the MATLAB bug).
