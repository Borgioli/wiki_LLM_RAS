---
type: concept
aliases:
  - Controllability
  - Reachability
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - linear-systems
updated: 2026-11-07
sources: 8
---

**Controllability**: for a linear system $\dot x=Ax+Bu$, if for any initial state and any target state there exists an input that drives the state from the former to the latter in finite time, then $(A,B)$ is said to be controllable. The criterion is that the controllability matrix has full rank:

$$\mathrm{rank}\,\mathcal{C}=\mathrm{rank}[B\ AB\ \cdots\ A^{n-1}B]=n$$

The equivalent **PBH test**: $\mathrm{rank}[\lambda I-A\ \ B]=n$ holds for all $\lambda\in\mathbb{C}$, that is, there **does not exist** a left eigenvector $w\ne0$ of $A$ such that $w^\top B=0$.

## Why it matters / motivation

- **What problem it solves**: state feedback, pole placement, LQR, and MPC all tacitly assume that "I can drive the state wherever I want." Controllability is what turns this tacit assumption into a verifiable condition. Without it, the statement "design a controller that puts the poles here" may have no solution at all.
- **What happens if it disappears** (counterfactual): the pole placement theorem fails outright — the eigenvalues of uncontrollable modes are **unaffected by any state feedback** ($A-BK$ has the same spectrum as $A$ on these modes). So if some uncontrollable mode happens to lie in the right half-plane, the system is **not stabilizable**, and no controller, however clever, can save it. The existence of the Riccati solution for the [[Linear Quadratic Regulator (LQR)]], the feasibility of [[Pole Placement]], and even the recursive feasibility argument for [[Model Predictive Control (MPC)]] all rest on controllability (or at least stabilizability).

## Prerequisites

- [[Linear Time-Invariant System]] → (this concept)

The order cannot be reversed: controllability is a property of the matrix **pair** $(A,B)$, not a property of the transfer function. Without a state-space representation first, the question "can the state be driven?" cannot even be posed — different realizations of the same transfer function can be controllable in one case and uncontrollable in another (the latter contains canceled modes).

> ⚠️ "State space" here is meant in the **control theory** sense, see [[Linear Time-Invariant System]]; do not confuse it with [[State Space Model (SSM)]] (the Mamba family of sequence models). The two share the recursive form $h_t=Ah_{t-1}+Bx_t$ but care about completely different questions: the former asks whether the state can be driven/observed, the latter asks how much history can be compressed into a fixed-length state.

## Variants / family

- **Stabilizable**: only requires that the uncontrollable modes themselves be stable. This is the weaker condition that really matters in practice — a Hurwitz $A$ is automatically stabilizable but not necessarily controllable.
- **Output controllability**: concerns whether $y$, rather than $x$, can be driven arbitrarily; neither it nor state controllability implies the other.
- **Controllability Gramian** $W_c=\int_0^Te^{At}BB^\top e^{A^\top t}dt$: positive definite $\iff$ controllable; its smallest eigenvalue quantifies "how much effort it takes to drive a certain direction" and is the basis of balanced truncation model reduction.
- **Discrete time**: the criterion has the same form, but "reachable within $n$ steps" is an exact statement rather than a limiting one.

## vs.

- Difference from [[Observability]]: a **dual** relationship. $(A,B)$ controllable $\iff(A^\top,B^\top)$ observable. The former asks "can the input reach the state?", the latter asks "does the state show up in the output?". Every controllability theorem has an observability twin.
- Difference from **stability**: **logically independent**. Hurwitz constrains where the eigenvalues are, controllability constrains how the input reaches each mode; all four combinations exist. This is the entire content of Problem 4(A) of [[QE Control Systems|QE Control Systems (2025)]].
- Difference from the **number of input channels**: only the **rank** of the reachable subspace matters, not the number of inputs. If $p>n$ inputs all push in the same direction, they are worth the same as a single one (same problem, 4(B)).

## Related

- [[Observability]] · [[Pole Placement]] · [[State Observer]] · [[Lyapunov Stability]] · [[Linear Quadratic Regulator (LQR)]] · [[Output Feedback Control]]

## Appears in

- [[QE Control Systems|QE Control Systems (2025)]] — the three true/false questions in Problem 4 specifically test three common misconceptions about controllability (stable $\ne$ controllable, many inputs $\ne$ controllable, appending an uncontrollable block is harmless).
- [[QE Control Systems|QE Control Systems (2026)]] — Problem 4(B) replaces the rank test with the structural argument "no pole-zero cancellation $\Rightarrow$ minimal realization $\Rightarrow$ controllable and observable."
- [[QE Control Systems|QE Control Systems (2024)]] — Problem 4 **derives** the PBH test from the variation of constants formula: $w^\top B=0$ implies that $w$ is never reachable; Problem 3 checks controllability before designing state feedback.
- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]] — controllability appears for the first time in this lecture: it is introduced as the condition for "the transformation matrix $P=\mathcal CM$ to CCF being invertible," with $\det\mathcal C\ne0$ ⟺ controllable; the notes add the reason why the recipe works ($\mathcal C_c^{-1}=M$).
- [[ECE451 L25 - State Feedback for Non-CCF Systems - Transform to CCF and Back]] — controllability first appears in terms of its use: $\det P=\det\mathcal C$, and $\det\mathcal C\ne0$ ⟺ the poles can be placed arbitrarily (p.4 of the lecture notes circles "Sys. is controllable ⟺ det 𝒞 ≠ 0").
- [[ECE451 L26 - Observers - Error Dynamics A-LC and Solving for L by Duality]] — duality: the controllability matrix of $(A^T,C^T)$ $=\mathcal O^T$, so the observer poles can be placed ⟺ $(A,C)$ is observable.
- [[QE Control Systems - Syllabus]] — official qualifying exam syllabus for Control Systems: linear systems

## Next

- [[Pole Placement]] — why it is worth continuing: controllability is the **necessary and sufficient** premise of the pole placement theorem, so after learning the criterion, the next thing to see is what capability it buys.
- [[Observability]] — why it is worth continuing: the dual propositions come almost for free, and observer design needs it.
