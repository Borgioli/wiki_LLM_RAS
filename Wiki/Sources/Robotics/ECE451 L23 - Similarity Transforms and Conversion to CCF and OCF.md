---
type: source
domains: [Robotics]
source_path: "[[lecture_23_similarity_transform_ccf_ocf_transformation]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 23 (Notes10F)
date: 2026-10-30
aliases: [ECE451 Lecture 23, ECE 451 Lecture 23, Notes10F]
tags: [course, control-systems, state-space, similarity-transform, canonical-form, controllability, observability, lecture]
updated: 2026-11-07
---

## TL;DR

ECE 451 Lecture 23 (Friday of week 10, 6 handwritten pages). The **similarity transform** $x=P\bar x$ gives $\bar A=P^{-1}AP,\ \bar B=P^{-1}B,\ \bar C=CP,\ \bar D=D$, and it is proved that **the transfer function and characteristic polynomial are invariant** and that **$\Phi_{II}=P^{-1}\Phi_IP$**. The last two pages (green paper) give a four-step recipe for transforming any system into CCF / OCF: $P=\mathcal CM$, $Q=(M^T\mathcal O)^{-1}$ ($M$ is the upper triangular Toeplitz matrix formed from the characteristic polynomial coefficients), and close with "$\det\mathcal C\ne0$ ⟺ controllable" and "$\det\mathcal O\ne0$ ⟺ observable" — **[[Controllability|controllability]] and [[Observability|observability]] appear for the first time in this course**, in the role of conditions for "the transformation matrix being invertible". Also listed are MATLAB `ss` / `tf2ss` / `ss2tf`.

## Key contributions / claims

- ⭐ **Why the recipe works (the handout gives only the recipe; added in these notes)**: $\mathcal C_c=P^{-1}\mathcal C$ ⟹ $P=\mathcal C\,\mathcal C_c^{-1}$, and the inverse of the CCF's own controllability matrix is **exactly $M$** ($\mathcal C_cM=I$, verified symbolically for $n=3$); OCF is the dual, $M^T\mathcal O_o=I$. So Step 2 simply writes down the closed form of $\mathcal C_c^{-1}$ directly.
- **Both recipes are numerically verified**: a random $4\times4$ system gives $P^{-1}AP=A_c$, $P^{-1}B=e_1$; $Q^{-1}AQ=A_o$, $CQ=e_1^T$.
- **A complete run using the L22 example**: $P=\begin{pmatrix}1&4\\1&-2\end{pmatrix}$ ⟹ $\bar A=\begin{pmatrix}-3&-2\\1&0\end{pmatrix}$, $\bar C=(0,6)$, matching number for number the CCF that [[ECE451 L22 - Full State-Space Example with CCF and OCF|L22]] read off directly from the transfer function — two routes arriving at the same point.
- **Paving the way for next week**: placing poles in CCF and then transforming back with $P$ is where Ackermann comes from ([[Pole Placement]]); OCF dually serves the [[State Observer|observer]].
- ⚠️ What he did not say: the numerator and denominator of the transfer function may cancel, in which case the poles are only a subset of the eigenvalues; cancellation ⟺ uncontrollable or unobservable (same root as the "no cancellation ⟹ minimal realization" shortcut in QE 2026 4(B)). For MIMO, $\mathcal C$ is no longer square, so the recipe does not apply directly.

## Topics involved

- Concepts: [[Linear Time-Invariant System|state-space representation]] (similarity transform, canonical forms) · [[Controllability]] · [[Observability]] · [[Pole Placement]] · [[State Observer]]

## Related sources

- [[ECE451 L22 - Full State-Space Example with CCF and OCF]] — definitions of CCF/OCF; the two lectures verify each other.
- [[ECE451 L24 - Reference Input Gain N and Pole Placement in CCF]] / [[ECE451 L25 - State Feedback for Non-CCF Systems - Transform to CCF and Back]] — the payoff next week: place poles in CCF, then transform back with the $P$ from this lecture ($K=K_cP^{-1}$).
- [[ECE451 L21 - Intro to State Space - Laplace Solution, Transition Matrix, Transfer Function]] — the power series of $\Phi=e^{At}$ is the basis for deriving the similarity relation of $\Phi$ in this lecture.
- [[QE Control Systems|QE Control Systems (2024–2026)]] — C-3 three controllability judgments, C-4 PBH; the controllability matrix is the $\mathcal C$ of this lecture.

> For details see the original: [[lecture_23_similarity_transform_ccf_ocf_transformation]] in the vault (page-by-page transcription, derivations of transfer function invariance and $\Phi$ similarity, justification of the recipe, complete worked calculation of the L22 example).
