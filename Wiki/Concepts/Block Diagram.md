---
type: concept
aliases:
  - Block Diagram
  - Block Diagram Algebra
  - Block Diagram Reduction
  - Closed-Loop Transfer Function
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - system-structure
updated: 2026-09-05
sources: 6
---

**Block Diagram**: a drawing of a system in which "signals flow along arrows, and each block multiplies its signal by a transfer function." **There are only two kinds of parts** — blocks (multiply by $G(s)$) and summing junctions (add/subtract); a branch point merely copies a signal without changing it.

The three basic connections and their equivalent transfer functions:

| Connection | Structure | Equivalent |
|---|---|---|
| **Series** cascade | $G_1$ followed by $G_2$ | $G_1G_2$ |
| **Parallel** parallel | The same input splits into $G_1,G_2$ and the outputs are summed | $G_1+G_2$ |
| **Feedback** feedback | Forward $G$, feedback $H$, negative sign at the summing junction | $\dfrac{G}{1+GH}$ (for unity feedback $H=1$, $\dfrac{G}{1+G}$) |

The feedback rule is the whole point: $\dfrac{\text{forward path gain}}{1+\text{loop gain}}$, with $+$ for negative feedback and $-$ for positive feedback.

## Why It Matters / Motivation

- **What problem it solves**: a real system is **built by interconnecting parts**, not handed over as a ready-made transfer function. Block diagrams turn "what is the whole once these parts are wired together" into a mechanically executable algebraic reduction, while preserving the physical identity of each part (which block is the plant / controller / sensor). This is the prerequisite for the [[Linear Time-Invariant System|transfer function]] to be an object that can be **designed**, not merely analyzed.
- **What would happen if it disappeared** (counterfactual): every change to one component would require re-deriving the differential equations of the entire system from the physical equations. More critically, **the information about "which part can be changed" would be lost** — the plant is given and the controller is free, a distinction visible only on the diagram, not in the reduced $H(s)$. All the freedom in control design lives in the structure of this diagram.
- $1+GH=0$ is the **closed-loop characteristic equation**: the denominator from block diagram reduction directly gives the closed-loop poles, and it is exactly what [[Routh-Hurwitz Criterion]] and [[Root Locus]] operate on.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Laplace Transform]] → (this concept)

The object "one component = one transfer function" must exist first for a block to have any content; and transfer functions hold only under LTI + zero initial conditions, so block diagram algebra inherits these two premises by default.

## Variants / Lineage

- **General feedback form** $\dfrac{G}{1+GH}$ vs **unity feedback** $\dfrac{G}{1+G}$: classes often cover only the latter, but sensor dynamics $H\ne1$ are the norm (almost all [[QE Control Systems|QE]] problems include an $H$).
- **Moving branch points / summing junctions**: the standard technique for reducing large diagrams — when moving a branch point past a block $G$, the branch that has been passed over must be additionally multiplied by $1/G$ (the direction is reversed for summing junctions). The sole source of the rule is "the total gain of every path is unchanged before and after the move."
- **Multiple inputs (superposition principle)**: when there is a disturbance $d$, compute each input separately and then add. The denominator $1+GH$ is the same for all inputs (**closed-loop poles are independent of the input**); only the numerator changes with the input port.
- **[[Signal Flow Graph]]**: another way of drawing the same information; combined with Mason's gain formula, it lets you **write down the result in one shot** without step-by-step reduction. The two can be converted into each other losslessly.
- **MIMO block diagrams**: blocks become matrices, multiplication is **non-commutative**, and $\dfrac{G}{1+GH}$ must be written as $(I+GH)^{-1}G$, with left and right multiplication being distinct.

## vs.

- Difference from [[Signal Flow Graph]]: **equivalent information, different algorithms**. Block diagrams rely on **iterative reduction** (eliminating one loop at a time), whereas signal flow graphs rely on **Mason's formula in one shot**. When the diagram is small, the block diagram is more intuitive; when there are many loops that touch one another, Mason is less error-prone, because it turns "which loops are non-touching" into explicit counting rather than leaving it implicit in the order of reduction.
- Difference from **state equations**: a block diagram gives the **input–output** relationship, so internal modes removed by pole-zero cancellation disappear from the diagram after reduction; state equations retain them. This is exactly where [[BIBO Stability]] and internal stability diverge.

## Related

- [[Signal Flow Graph]] · [[Linear Time-Invariant System]] · [[Laplace Transform]] · [[Routh-Hurwitz Criterion]] · [[Root Locus]] · [[BIBO Stability]] · [[Transient Response Specifications]]

## Appears in

- [[ECE451 L04 - Block Diagrams, Signal Flow Graphs, and Mason's Gain Formula]] — complete derivation of the three connections and the unity-feedback closed-loop formula; the note adds the general feedback form $\frac{G}{1+GH}$ and the rules for moving branch points, which the lecture handout does not give.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] — the unity-feedback closed loop of $\frac{K}{s(s+4)}$, whose denominator $s^2+4s+K$ is $1+GH=0$, is the starting point of the problem on finding the stable gain range.
- [[QE Control Systems|QE Control Systems (2024–2026)]] — all three Category A problems open with block diagram reduction + the final value theorem.

## Next

- [[Signal Flow Graph]] — why it is worth continuing: the same diagram with a different algorithm, which is far more reliable than step-by-step reduction once there are many loops.
