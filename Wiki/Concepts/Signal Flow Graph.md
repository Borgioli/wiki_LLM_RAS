---
type: concept
aliases:
  - SFG
  - Signal Flow Graph
  - Mason's Gain Formula
  - Mason's Rule
  - Graph Determinant
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - system-structure
updated: 2026-09-28
sources: 2
---

**Signal Flow Graph (SFG)**: a [[Block Diagram|block diagram]] redrawn as a purely topological object. Signals become **nodes**, and transfer functions become **directed branches** with gains (a node's value = the sum of all incoming edges, with no explicit minus signs; negative feedback is hidden in the minus sign of the branch gain). Its value lies in the accompanying **Mason's gain formula**, which lets you **write down the input-output transfer function in one pass**, without step-by-step reduction:

$$\frac{Y(s)}{X(s)}=\frac{\sum_{k=1}^{N}M_k\Delta_k}{\Delta},\qquad
\Delta=1-\sum_i L_i+\sum_{\text{non-touching}}L_iL_j-\sum_{\text{non-touching}}L_iL_jL_k+\cdots$$

- $N$: the number of **forward paths** (from input to output, visiting each node at most once); $M_k$: the product of the branch gains along the $k$-th forward path.
- $L_i$: the gain of each **loop**. From the second term of $\Delta$ onward, take only combinations of loops that are **mutually non-touching in pairs/triples**, with alternating signs $-,+,-,\dots$. **"Non-touching" = sharing no common node.**
- $\Delta_k$: take only those loops that **do not touch** the $k$-th forward path, and evaluate them again using the same expression as for $\Delta$. When the path touches every loop, $\Delta_k=1$.

> ⚠️ **Restriction on use** (marginal note on the table in Kuo 9ed): the formula **can only be used between a source node and an output node**. The input node must have only outgoing edges; if a feedback branch points back to the input point, you must first add a unity branch that feeds $x$ into an internal node, so that the feedback lands on that internal node.

## Why It Matters / Motivation

- **What problem it solves**: block diagram reduction is done **one block at a time** (multiply when you see a series connection, apply $G/(1+GH)$ when you see a single loop). Once there are many loops, and they cross each other, the reduction **steps themselves** start to go wrong. Mason replaces the implicit decision of "which loop to eliminate first" with **explicit counting**: count the forward paths, count the loops, count which loops do not touch each other. Errors therefore change from "wrong order" to "missed something in the count", and the latter can be checked item by item.
- **What would happen if it disappeared** (counterfactual): complex interconnections could only be reduced step by step (error-prone and not checkable) or solved by writing node equations and eliminating variables directly (reliable but mechanical). In fact, **node-equation elimination is its best independent check**: two routes giving the same $Y/X$ is the method used in this vault to verify both worked examples.
- $\Delta$ is the **closed-loop characteristic polynomial** (after clearing denominators): the numerator gives the zeros and $\Delta$ gives the poles; it and $1+GH=0$ are two ways of writing the same thing.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Laplace Transform]] → [[Block Diagram]] → (this concept)

You first need "component = transfer function" and "interconnection = algebra"; only then is the SFG merely a change of notation. Mason's formula itself is a purely combinatorial fact about directed graphs.

## Variants / Lineage

- **Node-equation elimination**: no formula; directly write "= sum of incoming edges" for each node and then eliminate variables. Slow but requires no tricks; **the standard way to verify a Mason result**.
- **Mason applied to state diagrams**: treat $1/s$ as a branch, and the state equations can be read directly off the SFG. This is the graphical route from a transfer function to the **controllable/observable canonical forms**.
- **Reading relative degree from the graph**: `deg`(denominator) = the number of $1/s$ in the graph; relative degree = the number of integrators traversed by the shortest forward path; $H(\infty)$ = the gain of the path that bypasses all integrators (0 if there is none). All three are **free sanity checks**.
- **Discrete SFG**: replace $1/s$ with $z^{-1}$; the formula does not change at all.

## vs.

- Difference from [[Block Diagram]]: **equivalent information, different algorithm** (step-by-step reduction vs. one-shot). SFG nodes have no dedicated "summing junction" component; summation is the default semantics of a node, which is exactly why it is better suited to mechanical counting.
- Difference from **state equations**: the SFG stops at the input-output level; modes removed by pole-zero cancellation disappear in the common factors of $\sum M_k\Delta_k$ and $\Delta$.
- Difference from **Kirchhoff network analysis**: SFG branches are **unidirectional**, and a node's value is uniquely determined by its incoming edges; branches in a circuit network are bidirectional and require solving simultaneous equations. This asymmetry is precisely the source of "just count and you can solve it".

## Related

- [[Block Diagram]] · [[Linear Time-Invariant System]] · [[Laplace Transform]] · [[Routh-Hurwitz Criterion]] · [[Root Locus]] · [[BIBO Stability]]

## Appears in

- [[ECE451 L04 - Block Diagrams, Signal Flow Graphs, and Mason's Gain Formula]] -- two worked examples (one with non-touching loops, one with touching loops); the note independently verifies each with node equations. ⚠️ The definition of $\Delta$ in the lecture notes **omits the qualifier "non-touching"**, so copying it verbatim gives wrong results; $\Delta_k\ne1$ is the most error-prone point of this lecture.
- [[ECE451 Exam 1 - Instructor Solutions (Notes03F)]] -- the **reverse-direction question** on Exam 1: given the ODE $y''+8y'+13y=7r'+3r$ and an SFG, solve for one of the branch gains (answer: $A=-13$). Match coefficients between $\frac YR=\frac{D+DCs}{s^2-Bs-A}$ and the target transfer function; **both $A$ and $B$ are negative** (Mason's $\Delta=1-\sum L_i$ differs by a sign from the positive coefficients of the ODE denominator). The sign is the only trap in this problem. L04 and the homework both practice the forward direction.

## Next

- [[Routh-Hurwitz Criterion]] -- why it is worth continuing: Mason's $\Delta$ is the closed-loop characteristic polynomial, and once it is written down, the first question to ask is whether its roots lie in the left half-plane.
