---
type: source
domains: [Robotics]
source_path: "[[lecture_21_state_space_laplace_solution_transition_matrix]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 21 (Notes10M)
date: 2026-10-26
aliases: [ECE451 Lecture 21, Notes10M]
tags: [course, control-systems, state-space, transition-matrix, matrix-exponential, transfer-function, lecture]
updated: 2026-11-01
---

## TL;DR

ECE 451 Lecture 21 (Monday of week 10, 7 handwritten pages): after Midterm 2, the course moves on to [CT] Ch7 [[Linear Time-Invariant System|state space]]. Applying the [[Laplace Transform|Laplace transform]] to $\dot x=Ax+Bu,\ y=Cx+Du$ gives $X=(sI-A)^{-1}[x(0)+BU]$, which back in the time domain is "zero-input + convolution"; the **transition matrix** is defined as $\Phi(t)=\mathcal L^{-1}[(sI-A)^{-1}]$, then $\Phi(t)=e^{At}$ is proved by scalar analogy and term-by-term differentiation of the power series, and $\Phi(t_2)=\Phi(t_2-t_1)\Phi(t_1)$ is given along with first- and second-order approximations. The worked example $A=\begin{pmatrix}0&3\\-1&2\end{pmatrix}$ yields the transfer function $\frac{-2}{s^2-2s+3}$ and the impulse response $-\sqrt2e^{t}\sin\sqrt2t$ (all of the notes re-verified with sympy ✓).

## Key Contributions / Claims

- **The two red boxes = the two things to memorize from this lecture**: at 07:21 the day after class, he used a red digital pen to box only $\Phi=\mathcal L^{-1}[(sI-A)^{-1}]$ and $\Phi=e^{At}$ (8 `Ink` annotations).
- **The matrix version of the Laplace solution method adds only one rule**: $sX-AX$ must be written as $(sI-A)X$, and the left multiplication cannot be reordered (he specifically wrote $AB\ne BA$).
- **The transfer function $C(sI-A)^{-1}B$ requires zero initial conditions**; denominator = $\det(sI-A)$ ⟹ the transfer function poles come from the eigenvalues of $A$.
- ⚠️ What he did not say: the eigenvalues $1\pm\sqrt2j$ of the example's $A$ are in the right half-plane ($g(t)$ carries $e^{+t}$ and diverges); the derivation of $\Phi=e^{At}$ implicitly relies on uniqueness of the ODE solution; the time-domain expression omits the $Du$ term.
- The notes additionally compute $\Phi(t)$ for this example and verify $g(t)=C\Phi(t)B$ — the impulse response is just the transition matrix sandwiched between $C$ and $B$.
- This is the formal payoff of what [[NOTES]] recorded early on, "he went to state space on the very first day" (L01); the "State Space Design" in the lecture title is the overall topic of weeks 10–12, while this lecture itself is analysis.

## Coverage

- Concepts: [[Linear Time-Invariant System|state-space representation]] (state equation, transition matrix, matrix exponential) · [[Laplace Transform]]
- Not covered: diagonalization / Jordan / Cayley–Hamilton for computing $e^{At}$.

## Related sources

- [[ECE451 L01 - Describing Systems with Differential and Difference Equations]] —— the state form was given on the first day, and is "solved" for the first time in this lecture.
- [[ECE451 L22 - Full State-Space Example with CCF and OCF]] —— the first complete worked problem using this lecture's formulas.
- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]] —— after a change of coordinates, $\Phi$ is similar and the transfer function is unchanged.
- [[QE Control Systems|QE Control Systems (2024–2026)]] —— the foundation for category C/D state-space problems (C-4 derives PBH from the convolution expression).

> For details see the original: [[lecture_21_state_space_laplace_solution_transition_matrix]] in the vault (page-by-page transcription, the $e^{At}$ derivation and its prerequisites, re-computation of the worked example plus the additional computation of $\Phi(t)$, and five free sanity checks).
