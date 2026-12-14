---
type: concept
aliases:
  - z-Transform
  - Z-Transform
  - One-Sided z-Transform
  - Pulse Transfer Function
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - digital-control
  - signal-processing
updated: 2026-08-30
sources: 6
---

**z-Transform**: maps a discrete sequence into a function of the complex variable $z$; it is the discrete-time counterpart of the [[Laplace Transform|Laplace transform]]. The **two-sided** definition is

$$X(z)=\sum_{n=-\infty}^{+\infty}x[n]\,z^{-n}$$

In engineering, the **one-sided** version ($n$ starting from 0) is almost always used, because only it can accommodate initial conditions. There is just one core property: **a delay of one step = multiplication by $z^{-1}$**, so a difference equation becomes an algebraic equation in $z^{-1}$, just as "differentiation = multiplication by $s$" turns a differential equation into an algebraic equation in $s$.

Its relation to $s$ is $z=e^{sT}$ ($T$ is the sampling period), hence

| $s$-plane | $z$-plane |
|---|---|
| Left half-plane | Inside the unit circle |
| Imaginary axis | Unit circle |
| Right half-plane | Outside the unit circle |

## Why It Matters / Motivation

- **What problem it solves**: the input-output relation of a discrete LTI system is the convolution sum $y=h*x$, and computing it directly requires one summation for every $n$. The z-transform turns it into the multiplication $Y(z)=H(z)X(z)$ and makes the notion of a "pole" valid on the discrete side -- so stability, transient shape, and steady-state error all become geometric judgments about the pole and zero locations of $H(z)$.
- **What would happen if it disappeared** (counterfactual): the entire methodology of digital control would lose its vehicle. The [[Zero-Order Hold]] discretization formula $G(z)=(1-z^{-1})\mathcal{Z}\{G(s)/s\}$ could not even be written down; [[Root Locus]] and the [[Routh-Hurwitz Criterion]] could only be applied on the discrete side by detouring through the $s$-domain via the bilinear transform; difference equations could only be iterated numerically step by step, with no closed-form solution, so one could not see "which modes superpose to form the response". The criterion **poles inside the unit circle ⟺ stable** is itself a product of the z-transform.

## Prerequisites

- [[Linear Time-Invariant System]] → (this concept)

Only for LTI systems does "a single $H(z)$ characterize everything"; on time-varying or nonlinear systems, transform-domain methods break down altogether.

## Variants / Lineage

- **One-sided vs. two-sided**: the two-sided version is used for signal analysis (the ROC must be given to determine the sequence uniquely); **the one-sided version is used to solve difference equations with initial values** -- the initial-value terms appear only in the one-sided shift theorem.
- **Two sets of shift theorems, paired with two kinds of initial values** (the easiest place to mix things up):

  | | Backward (delay) | Forward (advance) |
  |---|---|---|
  | First order | $\mathcal{Z}\{x[n-1]\}=z^{-1}X+x[-1]$ | $\mathcal{Z}\{x[n+1]\}=zX-zx[0]$ |
  | Second order | $\mathcal{Z}\{x[n-2]\}=z^{-2}X+z^{-1}x[-1]+x[-2]$ | $\mathcal{Z}\{x[n+2]\}=z^2X-z^2x[0]-zx[1]$ |
  | Paired initial values | $x[-1],x[-2],\dots$ | $x[0],x[1],\dots$ |

  **Use whichever set matches the kind of initial values given in the problem**. If the initial-value terms are deliberately dropped (taking the zero-initial-value form), what you get is the **zero-state response**, and the initial values must be restored separately with the homogeneous solution -- see [[ECE451 L03 - Solving Difference Equations with the z-Transform and Initial Conditions]].
- **Region of convergence (ROC)**: the ROC of a causal sequence is the region outside the largest pole magnitude; for an anticausal one it is inside; for a two-sided one it is an annulus. **Causal + ROC contains the unit circle ⟺ BIBO stable**. The ROC of the one-sided transform is always an exterior region, so it is often omitted.
- **Two $s\to z$ approximations**: $z=e^{sT}$ is the exact mapping; a first-order expansion gives the **backward difference** $s\approx(1-z^{-1})/T$, and the trapezoidal rule gives **Tustin** $s=\frac{2}{T}\frac{1-z^{-1}}{1+z^{-1}}$ (preserves stability, hence commonly used to discretize controllers). For discretizing the plant, use the [[Zero-Order Hold]].
- **Two ways of writing it**: $\dfrac{K}{1-az^{-1}}$ (convenient for partial fractions by hand, the residue is the final coefficient) and $\dfrac{Kz}{z-a}$ (transform tables are listed this way). The two are equal, and both correspond to $Ka^nu[n]$. ⚠️ **When doing partial fractions in the $z$ form, you must first expand $X(z)/z$ and then multiply $z$ back**, otherwise every term is missing a $z$ and the whole inverse transform is shifted by one step.
- **Initial / final value theorems**: $x[0]=\lim_{z\to\infty}X(z)$; $\lim_{n\to\infty}x[n]=\lim_{z\to1}(1-z^{-1})X(z)$ (requires all poles of $(z-1)X(z)$ to be inside the unit circle, otherwise it gives a false limit).

## vs.

- Difference from the [[Discrete Fourier Transform (DFT)]] / DTFT: **the DTFT is the z-transform restricted to the unit circle** ($z=e^{j\omega}$), and the DFT further discretizes the unit circle into $N$ points. The extra degree of freedom of the z-transform is precisely the **radial** dimension -- it describes growth/decay, whereas the DTFT can only describe the steady-state spectrum of something already stable. Therefore only the z-transform can be used to determine stability.
- Difference from the **Laplace transform**: the same machine in different coordinates. $s$ is additive (delays add in cascade), while $z$ is multiplicative (each step multiplies by $z^{-1}$ once); the stability region on the continuous side is a half-plane (unbounded), while on the discrete side it is the unit circle (bounded), which is why the stability margins of discrete systems are sensitive to the sampling rate.
- Difference in **what the modes look like in the time domain**: a continuous pole $-a$ gives $e^{-at}$, which decays monotonically; a discrete pole $a$ gives $a^n$, which **alternates sign at every step when $a<0$**. Discrete poles on the negative real axis have no counterpart on the continuous side.

## Related

- [[Laplace Transform]] (the same machine on the continuous side) · [[Zero-Order Hold]] · [[Aliasing]] · [[Linear Time-Invariant System]] · [[Discrete Fourier Transform (DFT)]] · [[Root Locus]] · [[Routh-Hurwitz Criterion]] · [[System Identification]]

## Appears in

- [[ECE451 L03 - Solving Difference Equations with the z-Transform and Initial Conditions]] -- walks through the complete chain "difference equation → $H(z)$ → partial fractions → solving with initial values"; includes a comparison of the two sets of shift theorems and the $z^{-1}$/$z$ notation trap.
- [[ECE451 L01 - Describing Systems with Differential and Difference Equations]] -- a first-order discrete example (credit card balance), a ready-made use case for the unit-circle criterion.
- [[ECE451 L02 - Laplace Transform, Partial Fractions, and Transfer Functions]] -- the last two pages introduce the definition and the shift/convolution properties from $z\approx e^{s}$; ⚠️ the lecture notes write the **two-sided** summation, which is inconsistent with the textbook's one-sided one.
- [[QE Control Systems|QE Control Systems (2024)]] -- Problem 2 uses the **forward** shift theorem to solve a second-order difference equation, and reads off a two-step delay from $z^{-2}$.
- [[QE Control Systems|QE Control Systems (2026)]] -- Problem 2, pulse transfer function: the sampler location determines whether $G(z)$ exists.
- [[QE Control Systems - Syllabus]] -- official Control Systems syllabus for the qualifying exam: digital control

## Next

- [[Zero-Order Hold]] -- why it is worth continuing: the z-transform provides the language of the discrete side, and the ZOH is the device that translates a continuous plant into this language; the two must be used together.
- [[Aliasing]] -- why it is worth continuing: $z=e^{sT}$ is a many-to-one mapping, and every horizontal strip of width $2\pi/T$ in the $s$-plane maps onto the entire $z$-plane -- aliasing here is exactly the non-injectivity of this mapping.
