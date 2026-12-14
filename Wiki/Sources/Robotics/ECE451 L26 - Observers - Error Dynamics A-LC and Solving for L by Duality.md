---
type: source
domains: [Robotics]
source_path: "[[lecture_26_observer_estimator_error_dynamics_duality]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 26 (Notes11F)
date: 2026-11-06
aliases: [ECE451 Lecture 26, ECE 451 Lecture 26, Notes11F]
tags: [course, control-systems, state-space, observer, estimator, duality, observability, lecture]
updated: 2026-11-07
---

## TL;DR

ECE 451 Lecture 26 (Friday of week 11, 7 handwritten pages, p.7 carries 16 digital annotations). [[State Observer|Observer]] $\dot{\bar x}=A\bar x+Bu+L(y-\bar y)$, $\bar y=C\bar x+Du$; the error $e=x-\bar x$ satisfies $\dot e=(A-LC)e$ ($u$, $B$, $D$ all cancel), and it converges ⟺ all roots of $\text{ch}(A-LC)$ lie in the LHP. **Duality**: $\text{eig}(A-LC)=\text{eig}(A^T-C^TL^T)$, so apply the L25 state-feedback algorithm to $(A_1,B_1)=(A^T,C^T)$ to find "$K$", then $L=K^T$. 2×2 example: $A=\begin{pmatrix}-1&2\\3&-4\end{pmatrix}$, $C=(1,1)$, target $\{-1,-3\}$ ⟹ $L=(2,-3)^T$.

## Key Contributions / Claims

- ⚠️ **Computed wrongly in class, two layers of correction**: $P^{-1}A_1$ was miscalculated in class, giving $L=(0.25,-3)^T$ ($\text{eig}(A-LC)=-4.37,\ +2.12$, so the observer diverges). The intermediate steps were corrected in red pen on paper, and 2.5 hours after scanning, $K$ on p.7 was further revised with highlighter `Ink` + red-text `FreeText` annotations; the circled wrong answer still remains on the page. Warning sign: the first row of the CCF of the dual system must $=-a=(-5,2)$, but what was obtained in class was $(-27/4,-41/4)$.
- **The prerequisite is observability (added in notes)**: the controllability matrix of the dual system $=\mathcal O^T$, so $(A^T,C^T)$ is controllable ⟺ $(A,C)$ is [[Observability|observable]]. Controllable ↔ poles can be placed via $K$; observable ↔ poles can be placed via $L$.
- **Exam shortcut (added in notes)**: for $n=2$, directly match the coefficients of $\det(sI-A+LC)=s^2+(5+l_1+l_2)s+(-2+7l_1+3l_2)$; two linear equations immediately give $(2,-3)$, which conveniently bypasses the step that went wrong in class; check with $CL=\text{tr}A-\sum p_i$.
- Notation clash: here $\bar x$ is the estimate, whereas $\bar x$ in L23 is the transformed coordinate.

## Topics Covered

- Concepts: [[State Observer]] · [[Observability]] · [[Pole Placement]] (dual side) · [[Controllability]] (duality)

## Related sources

- [[ECE451 L25 - State Feedback for Non-CCF Systems - Transform to CCF and Back]] — its algorithm is reused in full after taking the dual.
- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]] — definition of observability $\det\mathcal O\ne0$; OCF is another route to finding $L$.
- [[QE Control Systems|QE Control Systems (2026)]] — Problem 4(C), third-order observer pole placement, same type of problem.

> For details see the original: [[lecture_26_observer_estimator_error_dynamics_duality]] in the vault (page-by-page transcription, derivation of the error equation, duality and the observability prerequisite, number-by-number verification of the in-class error and the two layers of correction, coefficient-matching shortcut).
