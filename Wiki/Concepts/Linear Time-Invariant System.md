---
type: concept
aliases:
  - LTI System
  - Linear Time-Invariant System
  - State-Space Representation
  - State Transition Matrix
  - Matrix Exponential
  - Controllable Canonical Form
  - Observable Canonical Form
  - Similarity Transformation
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - linear-systems
updated: 2026-11-01
sources: 15
---

**Linear Time-Invariant System (LTI)**: a system that satisfies superposition (linearity) and whose dynamics do not change under time shifts (time invariance). It has two equivalent characterizations:

- **State-space representation**: $\dot x=Ax+Bu$, $y=Cx+Du$ (in discrete time, $x[k+1]=Ax[k]+Bu[k]$);
- **Transfer function**: $G(s)=C(sI-A)^{-1}B+D$, or equivalently the convolution with the impulse response, $y=h*u$.

The zero-state response is given by the variation-of-constants formula: $x(t)=e^{At}x(0)+\int_0^te^{A(t-\tau)}Bu(\tau)d\tau$.

## Why It Matters / Motivation

- **What problem it solves**: linearity gives superposition, and time invariance gives "a single impulse response characterizes everything". Together they turn "solving a differential equation" into "performing one convolution" or "multiplying by one transfer function", and they make **frequency-domain** methods valid -- the complex exponential $e^{j\omega t}$ is an eigenfunction of an LTI system, and the eigenvalue is $H(j\omega)$.
- **What would happen if it disappeared** (counterfactual): all three transform methods, Laplace / $z$ / Fourier, would fail, because their entire value lies in turning convolution into multiplication; poles, frequency response, Bode plots, root locus, and the Nyquist criterion would all lose their definitions together. Control design would fall back to numerical integration, one initial condition at a time. In engineering practice, the way the vast majority of nonlinear systems are handled is precisely to first linearize them into an LTI system about an operating point and then apply this toolkit (see [[Feedback Linearization]]).

## Prerequisites

- **(No prerequisites -- this concept is the root of the chain)**

It is the foundation of all of linear system theory: controllability, observability, stability, pole placement, observers, and optimal control are all defined on top of $(A,B,C,D)$. Tacking on a prerequisite such as "first understand differential equations" would only obscure its position as the foundation.

## Variants / Lineage

- **Continuous vs. discrete**: $\dot x=Ax+Bu$ and $x[k+1]=Ax[k]+Bu[k]$, linked through [[Zero-Order Hold]]; the stability region changes from the left half-plane to the interior of the unit circle (the criterion comes from the $z=e^{sT}$ mapping of the [[z-Transform]]).
- **Non-uniqueness of realizations**: the same $G(s)$ has infinitely many $(A,B,C,D)$ (isomorphic under a similarity transformation $T$). The **phase-variable / controllable canonical form**, the **observer canonical form**, and the **diagonal / Jordan form** are the commonly used ones; the design formulas of [[Pole Placement]] and [[State Observer]] are simplest in their respective canonical forms.
- **Minimal realization**: its order equals the McMillan degree, which is equivalent to having both [[Controllability]] and [[Observability]]. A non-minimal realization contains modes removed by pole-zero cancellation -- they are invisible in the transfer function, yet they still evolve in the state.
- **State transition matrix** $\Phi(t)=\mathcal L^{-1}[(sI-A)^{-1}]=e^{At}=\sum_k\frac{(At)^k}{k!}$: $\Phi(0)=I$, $\Phi(t_2)=\Phi(t_2-t_1)\Phi(t_1)$, impulse response $=C\Phi(t)B$ ($D=0$). There are two ways to compute it -- element-wise partial fractions of the Laplace transform (hand calculation) and the power series (for understanding, and the small-$t$ approximation $I+At$); under a similarity transformation, $\bar\Phi=P^{-1}\Phi P$.
- **Explicit recipe for converting to canonical forms** (as written in UIC ECE 451): $x=P\bar x$, where $P=\mathcal CM$ → CCF and $Q=(M^T\mathcal O)^{-1}$ → OCF, with $M$ the upper-triangular Toeplitz matrix of the characteristic polynomial coefficients -- this works because $M=\mathcal C_c^{-1}$; the invertibility condition is exactly controllability / observability. ⚠️ **Two conventions for CCF**: [CT] / MATLAB `tf2ss` puts $-a_i$ in the **first row** with $B=e_1$; Ogata puts them in the last row with $B=e_n$.
- **Linear time-varying (LTV)**: $A(t)$ varies with time, so $e^{At}$ is replaced by the state transition matrix $\Phi(t,t_0)$, and eigenvalues no longer determine stability.

**The choice of state is not unique**: any invertible transformation $z=Tx$ gives an equivalent state equation with $A'=TAT^{-1}$. A similarity transformation preserves the spectrum, so **the eigenvalues are unchanged** and the physical behavior is unchanged. Canonical forms such as CCF / OCF / MCF are the convenient forms obtained by choosing a particular $T$ -- this is the origin of "the same system has infinitely many sets of state equations, but only one set of poles".

## vs.

- Difference from [[State Space Model (SSM)]]: **same form, different meaning**, and the easiest to confuse. Both are written $h_t=Ah_{t-1}+Bx_t$, but an SSM is a **sequence model** of the Mamba family, concerned with "how much history can be compressed into a fixed-length state"; this page is about the **control theory** object, concerned with "whether the input can drive the state and whether the output can reveal the state". The role of $A$ also differs: in control, $A$ is given by physics, whereas in an SSM, $A$ is learned and is often deliberately structured.
- Difference from the **transfer function**: the transfer function describes only the zero-state input-output behavior and **cannot see** the canceled internal modes; state space can see them. This is exactly why stability is split into BIBO stability and internal stability.

## Related

- [[Controllability]] · [[Observability]] · [[Lyapunov Stability]] · [[BIBO Stability]] · [[Pole Placement]] · [[State Observer]] · [[Zero-Order Hold]] · [[Laplace Transform]] · [[z-Transform]] · [[Block Diagram]] · [[Signal Flow Graph]] · [[Second-Order System]] · [[Linear Quadratic Regulator (LQR)]] · [[Output Feedback Control]] · [[Feedback Linearization]]

## Appears in

- [[ECE451 L01 - Describing Systems with Differential and Difference Equations]] (a first-order instance of discrete LTI: the recursion for a credit card balance, which converges if $|a|<1$)
- [[ECE451 L02 - Laplace Transform, Partial Fractions, and Transfer Functions]] (the transfer function and impulse response are carved out at zero initial conditions; $h$ and $H$ are two ways of writing the same object)
- [[ECE451 L03 - Solving Difference Equations with the z-Transform and Initial Conditions]] (a second-order instance of discrete LTI: obtains $H(z)$ from the difference equation via the [[z-Transform|z-transform]], and explicitly distinguishes the zero-input/zero-state decomposition from the homogeneous/particular solution decomposition)
- [[ECE451 L04 - Block Diagrams, Signal Flow Graphs, and Mason's Gain Formula]] (the system is still LTI after interconnection; the lecture notes take $1/s$ as the primitive, and that integrator chain is exactly the graphical form of $\dot{\mathbf x}=A\mathbf x+Bu$)
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] (stability is determined solely by the poles of $G$, independent of the input; ⚠️ this presumes that no illegitimate pole-zero cancellation has been performed -- which is exactly where BIBO stability and internal stability diverge)
- [[ECE451 L21 - Intro to State Space - Laplace Solution, Transition Matrix, Transfer Function]] (Laplace solution of the state equation $X=(sI-A)^{-1}[x(0)+BU]$; derivation of $\Phi=\mathcal L^{-1}[(sI-A)^{-1}]=e^{At}$; finding the transfer function and impulse response from $(A,B,C)$)
- [[ECE451 L22 - Full State-Space Example with CCF and OCF]] (a complete worked example with zero-input + zero-state + direct feedthrough; element-wise partial fractions of $\Phi$; CCF is copied directly from the transfer function coefficients, OCF = transpose of CCF)
- [[ECE451 L23 - Similarity Transforms and Conversion to CCF and OCF]] (under a similarity transformation the transfer function and eigenvalues are unchanged and $\Phi$ is similar; the two recipes $P=\mathcal CM$ and $Q=(M^T\mathcal O)^{-1}$ and why they hold)
- [[QE Control Systems|QE Control Systems (2026)]] -- Problem 4 writes the phase-variable canonical form from a transfer function by inspection; Problem 3 derives the $A$ matrix of two LTI subsystems interconnected in feedback and gives the well-posedness condition.
- [[QE Control Systems|QE Control Systems (2025)]] -- Problem 3 finds $x(t)$ using eigen-expansion rather than the matrix exponential.
- [[QE Control Systems|QE Control Systems (2024)]] -- Problem 4 uses left eigenvectors to decompose the state into decoupled scalar modes.
- [[QE Control Systems - Syllabus]] -- official Qualifying Exam syllabus for Control Systems: linear systems (causality, time invariance, linearity)

## Next

- [[Controllability]] -- why it is worth continuing: once you have $(A,B)$, the first structural question to ask is "is the input enough".
- [[Lyapunov Stability]] -- why it is worth continuing: it generalizes stability from "computing eigenvalues" to the nonlinear and time-varying cases.
