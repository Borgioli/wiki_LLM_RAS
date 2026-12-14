---
type: source
domains: [Robotics]
source_path: "[[lecture_22_state_space_response_example_ccf_ocf]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 22 (Notes10W)
date: 2026-10-28
aliases: [ECE451 Lecture 22, ECE 451 Lecture 22, Notes10W]
tags: [course, control-systems, state-space, transition-matrix, canonical-form, ccf, ocf, lecture]
updated: 2026-11-01
---

## TL;DR

ECE 451 Lecture 22 (Wednesday of week 10, 7 handwritten pages). A complete worked example with initial conditions, an input, and $D$: $A=\begin{pmatrix}0&1\\-2&-3\end{pmatrix}$, $B=\binom11$, $C=(1,-1)$, $D=2$, $u=e^{-t}$, $x(0)=\binom11$ ⟹ $y(t)=2e^{-t}+6te^{-t}$; then $\Phi(t)$ is found by element-by-element partial fractions. The second half covers **transfer function ↔ [[Linear Time-Invariant System|state space]]**: the **controllable canonical form (CCF)** puts the negated coefficients of the monic denominator in the first row of $A$, the numerator coefficients in $C$, and $B=e_1$, so the coefficients can be copied over directly; **OCF = the transpose of CCF** (he labels it "observer"). All of the notes have been re-verified with sympy ✓.

## Key contributions / claims

- **Complete response = zero-input + zero-state + direct feedthrough $DU$**; the feedthrough term is the easiest one to miss. Computing the row vector $C(sI-A)^{-1}$ first and then right-multiplying saves one matrix multiplication.
- ⭐ **There is no $e^{-2t}$ in $y(t)$ in this example**: the zero-input and zero-state numerators combine into $6(s+2)$, which exactly cancels $(s+2)$. This is because **this particular pair of $x(0)$ and $u$ happens not to excite the $-2$ mode**, not because of a cancellation in the system (the transfer function has no cancellation; change to $x(0)=\binom10$ and the mode comes back).
- Two exam-room checks that need no Laplace transform: $y(0^+)=Cx(0)+Du(0)=2$ and $y'(0^+)=CAx(0)+CBu+Du'=4$, both consistent with the result.
- ⚠️ **There are two conventions for CCF**: he / [CT] §7.4.1 / MATLAB `tf2ss` put $-a_i$ in the **first row** with $B=e_1$; Ogata puts them in the last row with $B=e_n$. Follow his on the exam.
- When $B=e_1$, $(sI-A)^{-1}B$ only requires the first column of the adjugate matrix, $(s^{n-1},\dots,1)^T$ — he first attempted the full expansion and then crossed it out; it is in fact unnecessary.
- Added in the notes: after long division of the example's own transfer function $\frac{2(s^2+3s+5)}{s^2+3s+2}$ to extract $D=2$, it is written in CCF ($a=(3,2)$, $c=(0,6)$), which agrees number for number with the similarity transform result of [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF|L23]].

## Topics involved

- Concepts: [[Linear Time-Invariant System|State-space representation]] (complete response, methods for finding $\Phi$, CCF/OCF) · [[Laplace Transform]] (partial fractions with repeated poles) · [[Pole Placement]] · [[State Observer]] (CCF/OCF are the groundwork for these two, respectively)
- Not covered: MCF (modal canonical form, listed in the Schedule).

## Related sources

- [[ECE451 L21 - Intro to State Space - Laplace Solution, Transition Matrix, Transfer Function]] — the formulas applied in this lecture.
- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]] — how to transform an arbitrary system into the CCF/OCF of this lecture.
- [[ECE451 L02 - Laplace Transform, Partial Fractions, and Transfer Functions]] — partial fractions with repeated poles (the part not tested on Exam 1 appears here).

> For details, see the original text: [[lecture_22_state_space_response_example_ccf_ocf]] in the vault (page-by-page transcription, table computing the three terms separately, analysis of why $e^{-2t}$ disappears, comparison of CCF conventions, derivation of OCF by transposition).
