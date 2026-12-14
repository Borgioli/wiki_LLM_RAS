---
type: concept
aliases:
  - Laplace Transform
  - One-Sided Laplace Transform
  - Partial Fractions
  - Partial Fraction Expansion
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - signal-processing
updated: 2026-11-01
sources: 12
---

**Laplace Transform**: maps a function of time into a function of the complex variable $s$. Engineering practice always uses the **one-sided** (unilateral) version (lower limit 0, which is what gives initial conditions a way in):

$$F(s)=\int_0^{+\infty}f(t)\,e^{-st}\,dt$$

All of its power comes from one observation: $\frac{d}{dt}e^{st}=s\,e^{st}$ — **$e^{st}$ is an eigenfunction of the differentiation operator**. Once a signal is decomposed into a superposition of $e^{st}$ terms, "differentiation" degenerates into "multiplication by $s$", and differential equations thus become algebraic equations:

$$\mathcal{L}\{f^{(n)}\}=s^nF(s)-\sum_{k=0}^{n-1}f^{(k)}(0)\,s^{\,n-1-k}$$

**Note the string of initial-value terms on the right** — this is where the real advantage of the Laplace transform over the classical solution method lies: nonzero initial conditions and forced inputs are solved in one pass within a single expression, with no need to find the homogeneous and particular solutions separately and then determine the constants.

## Why It Matters / Motivation

- **What problem it solves**: solving LTI systems in the time domain has three fatal weaknesses — you have to assemble homogeneous + particular solutions, general inputs can only be handled by the convolution integral, and **system properties and input properties are tangled together, so design is impossible**. The Laplace transform solves all three at once: differentiation becomes multiplication, convolution becomes multiplication, and the ratio $Y(s)/X(s)$ under zero initial conditions **depends only on the system**. This is the transfer function (see [[Linear Time-Invariant System]]), and also the gateway to the entire family of frequency-domain design methods.
- **What would happen if it disappeared** (counterfactual): poles, zeros, frequency response, Bode plots, [[Root Locus]], the Nyquist criterion, and the [[Routh-Hurwitz Criterion]] would all lose their domain of definition, and control design would fall back to numerical integration one initial value at a time. The impedance method ($Z_L=sL$, $Z_C=1/sC$) would vanish too — it is the direct payoff of "differentiation = multiplication by $s$" in circuits, letting KVL/KCL be written directly in the $s$-domain while **skipping the differential equations**.

## Prerequisites

- [[Linear Time-Invariant System]] → (this concept)

Only LTI systems have "a single $H(s)$ that characterizes everything". Nonlinear systems have no transfer function and no poles (the simple pendulum is the standard counterexample); the whole $s$-domain toolkit fails there, and the only way out is to first linearize about an operating point.

## Variants / Lineage

- **One-sided vs. two-sided**: the two-sided version is used for signal analysis and must be accompanied by a region of convergence; **the one-sided version is used to solve differential equations with initial values** — initial-value terms appear only in the one-sided differentiation property. This exactly parallels the one-sided/two-sided division of labor of the [[z-Transform]].
- **Common properties** (ordered by how often they are used in exams):

  | Property | Transform | Remarks |
  |---|---|---|
  | Differentiation | $f'\to sF-f(0)$ | **Number of initial-value terms = order of the derivative**, the most effective self-check |
  | Integration | $\int_0^t f\to F/s$ | ⚠️ **Raises the system order**: an equation that looks second-order may actually be third-order |
  | Convolution | $f*g\to FG$ | The basis for multiplying blocks in series |
  | Frequency shift | $e^{-at}f\to F(s+a)$ | Used to put complex poles into standard form |
  | Time delay | $f(t-T)u(t-T)\to e^{-sT}F(s)$ | **This one leads to $z=e^{sT}$**, the source of the s↔z correspondence |

- **The three cases of partial fractions** (all the work of the inverse transform is here):
  - **Distinct real poles**: cover-up method — multiply by the factor, then set $s$ equal to that pole, and all other terms vanish.
  - **Repeated poles** (multiplicity $m$): the expansion must include **all $m$ terms** $(s+a)^1\dots(s+a)^m$. Only the highest-power term can be obtained by cover-up; the lower-order terms require $A_{m-k}=\frac{1}{k!}\frac{d^k}{ds^k}\left[F(s)(s+a)^m\right]_{s=-a}$, or instead "plug in a few convenient values of $s$ to build a system of equations". For the inverse transform use $\frac{1}{(s+a)^k}\leftrightarrow\frac{t^{k-1}}{(k-1)!}e^{-at}$.
  - **Complex-conjugate poles**: can be handled as distinct poles (the residues are also conjugates), or the whole block can be completed into the square form $\frac{\omega_d}{(s+\sigma)^2+\omega_d^2}$, which corresponds directly to a damped sinusoid.
- **Two free checks** (they cost no extra time and catch most computational errors):
  - **Initial value theorem** $f(0^+)=\lim_{s\to\infty}sF(s)$. When the degrees of numerator and denominator differ by 1, it degenerates into "sum of residues = ratio of leading coefficients", verifying all residues in one step.
  - **Final value theorem** $\lim_{t\to\infty}f(t)=\lim_{s\to0}sF(s)$; **you must first confirm that all poles of $sF(s)$ are in the left half-plane**, otherwise it yields a false limit.
- **Relation to Fourier**: $s=j\omega$ is a **special case** of the Laplace transform — when looking only at non-decaying steady-state sinusoids, the real part is zero. The $j\omega L$ and $1/(j\omega C)$ of the phasor method come from this, and "frequency response = replace $s$ with $j\omega$" is the same thing. $s$ is more general because it also carries the real-part (decay) dimension.

## vs.

- Difference from the [[z-Transform]]: **the same machine in a different set of coordinates**. $\mathcal{L}$ turns "differentiation" into multiplication by $s$, and $\mathcal{Z}$ turns "delay by one step" into multiplication by $z^{-1}$; the two are linked by $z=e^{sT}$, with the left half-plane corresponding to the inside of the unit circle. The difference is in the mode shapes: a continuous pole $-a$ gives a monotonically decaying $e^{-at}$, while a discrete pole $a$ gives $a^n$, **which alternates sign at every step when $a<0$** — discrete poles on the negative real axis have no counterpart on the continuous side.
- Difference from the **transfer function**: the Laplace transform is a tool; the transfer function is the object obtained from it under the specific condition of **zero initial values**. When initial conditions are nonzero, $Y(s)$ can still be solved for, but $Y/X$ no longer depends only on the system. The four prerequisites of a transfer function are linearity (the most critical) · time invariance · zero initial values · single-input single-output; for the canonical discussion see [[Linear Time-Invariant System]].
- Difference from **convolution**: $y=h*x$ and $Y=HX$ describe the same thing, the former in the time domain and the latter in the $s$-domain. **The only reason to go to the $s$-domain is that the convolution integral is hard to compute while multiplication is easy.**

## Related

- [[z-Transform]] · [[Linear Time-Invariant System]] · [[Root Locus]] · [[Routh-Hurwitz Criterion]] · [[BIBO Stability]] · [[Block Diagram]] · [[Signal Flow Graph]] · [[Second-Order System]] · [[Zero-Order Hold]] · [[Discrete Fourier Transform (DFT)]] · [[Kalman Filter]]

## Appears in

- [[ECE451 L02 - Laplace Transform, Partial Fractions, and Transfer Functions]] — a complete walkthrough of "differential equation → $Y(s)$ → partial fractions → $y(t)$", including repeated poles and the definition of the transfer function under zero initial values; at the end it introduces $z\approx e^{s}$ as the key to the next lecture.
- [[ECE451 L03 - Solving Difference Equations with the z-Transform and Initial Conditions]] — the item-by-item mirror image on the discrete side; it shows that the shifting property in the lecture notes **does not carry** initial-value terms, in exact contrast to the differentiation property on this page, which comes with them.
- [[ECE451 L04 - Block Diagrams, Signal Flow Graphs, and Mason's Gain Formula]] — the premise for block diagram algebra to hold is precisely the zero initial conditions here; the $1/s$ vs. $s$ integration/differentiation contrast comes from this page.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] — the object of the stability test is the characteristic polynomial given on this page; the BIBO derivation chain proceeds by examining $e^{p_it}$ term by term in the partial fractions.
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] — the second-order closed-form step response is just completing the square + frequency shift applied to $\mathcal{L}^{-1}\{G(s)/s\}$, with not a single new step.
- [[QE Control Systems|QE Control Systems (2024–2026)]] — the common foundation of the three Category A (classical frequency-domain) problems: block diagram reduction and the final value theorem, system type and error constants, root locus and Routh.
- [[ECE451 Exam 1 - Instructor Solutions (Notes03F)]] — the final, hardest problem of Exam 1 is the standard use of this page: $y''+5y'+6y=30e^{-7t}$, $y(0)=1,y'(0)=0$; after transforming with initial values, $Y=\frac{s^2+12s+65}{(s+2)(s+3)(s+7)}$, and the cover-up method gives $B=-9.5$. **Read the system poles $-2,-3$ separately from the input pole $-7$**; $A+B+C=y(0)$ and $-2A-3B-7C=y'(0)$ are two free checks. ⚠️ The partial fractions on the entire exam are all **distinct real poles**; repeated poles / complex-pole residues / improper fractions were not tested at all.
- [[ECE451 L21 - Intro to State Space - Laplace Solution, Transition Matrix, Transfer Function]] — the matrix version: $sX-x(0)=AX+BU$ ⟹ $X=(sI-A)^{-1}[x(0)+BU]$, $\Phi=\mathcal L^{-1}[(sI-A)^{-1}]$; the only new discipline is not to swap the order of multiplication with $sI-A$.
- [[ECE451 L22 - Full State-Space Example with CCF and OCF]] — the repeated-pole partial fraction $\frac{C}{(s+1)^2}$ appears in the state-space worked example (the part Exam 1 did not test); $\Phi(t)$ is obtained by element-by-element partial fractions of $(sI-A)^{-1}$.
- [[QE Control Systems - Syllabus]] — the official qualifying exam syllabus for Control Systems: frequency-domain methods

## Next

- [[z-Transform]] — why it is worth continuing: it is what the same method looks like on the discrete side, and $z=e^{sT}$ translates every conclusion here over to it; digital control is built entirely on that side.
- [[Root Locus]] — why it is worth continuing: once you have the concept of poles, the first design question to ask is "where do the poles move as the gain changes".
