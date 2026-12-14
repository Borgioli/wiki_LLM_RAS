---
type: concept
aliases:
  - Observability
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - linear-systems
updated: 2026-11-07
sources: 5
---

**Observability**: For $\dot x=Ax+Bu$, $y=Cx+Du$, if the initial state $x(0)$ can be uniquely determined from the input and output records over a finite time interval, then $(A,C)$ is said to be observable. The criterion is that the observability matrix has full rank:

$$\mathrm{rank}\,\mathcal{O}=\mathrm{rank}\begin{bmatrix}C\\CA\\\vdots\\CA^{n-1}\end{bmatrix}=n$$

The equivalent **PBH test**: $\mathrm{rank}\begin{bmatrix}\lambda I-A\\C\end{bmatrix}=n$ holds for all $\lambda$.

## Why it matters / Motivation

- **What problem it solves**: Real systems can rarely measure every state (measuring velocity is easy, measuring acceleration is expensive, measuring internal temperature is impossible). Observability answers "are a small number of sensors enough to reconstruct the full state?", and it is the precondition for the existence of the [[State Observer]] and the [[Kalman Filter]].
- **What would happen if it disappeared** (counterfactual): In the observer error dynamics $\dot e=(A-LC)e$, the eigenvalues of the unobservable modes are **unaffected by $L$**, and the estimation error in those directions never converges because of $L$'s action. Consequently [[Output Feedback Control]] cannot be implemented and the separation principle is out of the question: you have a mathematically perfect state feedback $K$, but you can never obtain the $x$ it requires. If an unobservable mode happens to be unstable, the system is **undetectable**, and every output-based scheme fails.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Controllability]] → (this concept)

[[Controllability]] is listed as a prerequisite not because of a logical dependency (the two are independent), but because **duality** makes observability almost free: learn controllability first, then just transpose each conclusion once. Learning observability first would mean deriving everything again.

## Variants / Family

- **Detectable**: Only requires that the unobservable modes themselves be stable. This is the weak condition actually needed for observer design.
- **Observability Gramian** $W_o=\int_0^Te^{A^\top t}C^\top Ce^{At}dt$: positive definite $\iff$ observable; together with $W_c$ it forms the basis of balanced truncation model reduction.
- **Nonlinear observability**: A nonlinear generalization of $\mathcal{O}$ is constructed using Lie derivatives, and observability may depend on the input (there exist "singular inputs" that make the system lose observability). This does not happen in LTI systems.

## vs.

- Difference from [[Controllability]]: **duality**. $(A,C)$ observable $\iff(A^\top,C^\top)$ controllable. Therefore the construction of $\mathcal{O}$ is just $\mathcal{C}$ with $B\to C^\top$, $A\to A^\top$, then transposed.
- Difference from **identifiability**: Observability asks "given a known model, can the **state** be determined?"; identifiability asks "can the **parameters** be determined?". [[System Identification]] is concerned with the latter, and runs into the persistent excitation condition, which has no counterpart in observability.
- Difference from **minimal realization**: observable + controllable $\iff$ minimal. Observability alone does not rule out redundant uncontrollable modes.

## Related

- [[Controllability]] · [[State Observer]] · [[Kalman Filter]] · [[Output Feedback Control]] · [[Linear Time-Invariant System]] · [[System Identification]]

## Appears in

- [[QE Control Systems|QE Control Systems (2026)]] -- Problem 4(B) tests controllability and observability together, and gives the structural shortcut "no pole-zero cancellation $\Rightarrow$ minimal realization"; (C) then immediately uses observability to design a Luenberger observer.
- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]] -- Observability appears for the first time in this lecture: the transformation to OCF, $Q=(M^T\mathcal O)^{-1}$, requires $\det\mathcal O\ne0$ ⟺ observable; it is strictly dual to the controllability side ($M^T\mathcal O_o=I$).
- [[ECE451 L26 - Observers - Error Dynamics A-LC and Solving for L by Duality]] -- The use of observability: dual system controllable ⟺ original system observable ⟺ observer poles can be placed arbitrarily (the lecture notes do not state this explicitly; my notes supply $\mathcal C_1=\mathcal O^T$).
- [[QE Control Systems - Syllabus]] -- Official Qualifying Exam syllabus for Control Systems: linear systems

## Next

- [[State Observer]] -- Why it is worth continuing: observability is a statement of capability, and the observer is the construction that cashes in on that capability.
