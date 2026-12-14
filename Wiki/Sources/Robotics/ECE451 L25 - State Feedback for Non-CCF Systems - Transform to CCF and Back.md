---
type: source
domains: [Robotics]
source_path: "[[lecture_25_state_feedback_non_ccf_kc_p_inverse]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 25 (Notes11W)
date: 2026-11-04
aliases: [ECE451 Lecture 25, Notes11W]
tags: [course, control-systems, state-space, state-feedback, pole-placement, controllability, ackermann, lecture]
updated: 2026-11-07
---

## TL;DR

ECE 451 Lecture 25 (Wednesday of week 11, 5 handwritten pages + MATLAB command history). Pole placement for a non-CCF system in three steps: (1) transform to CCF using $P=\mathcal CM$ from [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF|L23]]; (2) in CCF, set $K_c=\beta-a$ as in L24; (3) transform back to the original coordinates via $K=K_cP^{-1}$ (since $K_c\bar x=K_cP^{-1}x$). The prerequisite $\det\mathcal C\ne0$ ⟺ controllable: this is the first time [[Controllability|controllability]] appears in the role of "can the poles be placed or not". The 3×3 worked example ($\text{ch}=s^3-5s^2+26s-20$, target $\{-2,-1\pm3j\}$) gives $K_c=(9,-12,40)$ and $K=(1.0865,0.5673,2.2596)$.

## Key Contributions / Claims

- **All numbers in the worked example recomputed ✓**: $\mathcal C$, $P$, $A_c$, $C_c=(7,-51,-214)$, $K_c$, and $K$ match number for number; the exact value of $K$ is $(113,59,235)/104$.
- **Cross-check against Ackermann (added in notes)**: $K=[0\,0\,1]\mathcal C^{-1}\alpha_c(A)$ gives the same $K$, so the three-step method is the unpacked version of Ackermann; for $n=2$, matching coefficients directly is fastest.
- ⚠️ **All three open-loop poles are in the RHP, and the closed-loop DC gain is $-12.7$**: the in-class `step(Gn)` would settle at $-12.7$; tracking a step also requires $N=-10/127$ from L24 (not done in the lecture notes). $K$ handles the poles, $N$ handles the steady state.
- Two typos in the lecture notes: "$r=u-Kx$" on p.4 should be $u=r-Kx$; the input in the closed-loop equation on p.5 should be $r$, not $u$.
- Free check: $KB=K_{c,1}=\beta_1-a_1$ (a corollary of trace invariance), so $K$ can be verified in one line.

## Related Topics

- Concepts: [[Pole Placement]] (three-step method + Ackermann) · [[Controllability]] ($\det P=\det\mathcal C$) · [[Linear Time-Invariant System|state-space representation]] (similarity transforms preserve eigenvalues)

## Related sources

- [[ECE451 L24 - Reference Input Gain N and Pole Placement in CCF]]: $K_c=\beta-a$ in CCF and the reference input $N$.
- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]]: where $P=\mathcal CM$ comes from and why it holds.
- [[ECE451 L26 - Observers - Error Dynamics A-LC and Solving for L by Duality]]: the same algorithm applied to $(A^T,C^T)$ to find the observer gain.
- [[QE Control Systems|QE Control Systems (2024)]]: Problem 3(A), pole placement + tr/det check, same type as this lecture.

> For details, see the original: [[lecture_25_state_feedback_non_ccf_kc_p_inverse]] in the vault (page-by-page transcription, six-step table, number-by-number recomputation, Ackermann cross-check, supplementary calculation of $N$).
