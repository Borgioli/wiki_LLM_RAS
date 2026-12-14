---
type: concept
aliases:
  - BIBO Stable
  - BIBO Stability
  - Bounded-Input Bounded-Output Stability
  - External Stability
  - Marginal Stability
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - stability
updated: 2026-10-17
sources: 13
---

**BIBO Stability (bounded-input bounded-output stability)**: every **bounded** input yields a **bounded** output. For a rational proper transfer function, it is equivalent to the following two conditions:

$$\text{BIBO stable}\iff \int_0^\infty|g(t)|\,dt<\infty \iff \textbf{all poles }\mathrm{Re}\,p_i<0$$

The criterion is the **strict open left half-plane, with no equality**. A pole on the imaginary axis **does not count as stable** -- choosing an input frequency equal to that of the imaginary-axis pole produces resonance, and a bounded $\sin\omega t$ gives the unbounded output $t\sin\omega t$.

**Stability is a property of the system itself and is independent of the input**: when $Y=GX$ is expanded in partial fractions, the poles contributed by the input are discarded throughout ("if the input is bounded, they are bounded"), so only the poles of $G$ decide whether it is stable.

## Why It Matters / Motivation

- **What problem it solves**: it compresses "will this thing blow up?" from a **behavioral question** that requires trying inputs one by one into a **location question** about the roots of the denominator polynomial. Hence [[Routh-Hurwitz Criterion]] (locating roots without solving the equation) and [[Root Locus]] (seeing how roots move with gain) -- both answer the question defined on this page.
- **What would happen without it** (counterfactual): without the bridge "pole locations ⟺ stability," stability could only be verified by simulating inputs one at a time, which can neither be exhaustive nor give any **design** direction (questions such as "for what range of $K$ is it stable?" could not even be posed).
- It is also a prerequisite for [[Transient Response Specifications|transient specifications]]: only a stable system has a final value $y_{ss}$, and only then are overshoot and settling time defined.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Laplace Transform]] → (this concept)

You first need the two objects, transfer function and pole. The criterion itself is a purely algebraic fact about the locations of the denominator roots.

## Variants / Lineage

- **Discrete time**: the criterion changes from the left half-plane to **inside the unit circle** $|p_i|<1$, which comes from the $z=e^{sT}$ mapping of the [[z-Transform]].
- **⚠️ The two kinds of marginal** (neither name means BIBO stable):

  | Imaginary-axis pole | Time domain | Name | BIBO? |
  |---|---|---|---|
  | Simple, $\frac{1}{s^2+\omega^2}$ | $\sin\omega t$ constant-amplitude oscillation | marginally stable | ❌ |
  | Repeated, $\frac{1}{(s^2+\omega^2)^2}$ | $t\sin\omega t$ linear divergence | marginally unstable | ❌ |
  | Simple at the origin, $\frac1s$ | step → ramp | marginally stable | ❌ |
  | Double at the origin, $\frac1{s^2}$ | parabola | marginally unstable | ❌ |

  The name "marginally stable" is misleading -- what is stable is the **zero-input response**, not BIBO. When asked "is it BIBO stable?", any pole on the imaginary axis means the answer is no.
- **Marginal in open loop, stabilizable in closed loop**: the plant $\frac{1}{s(s+4)}$ has a pole at the origin (marginal); after adding unity feedback, the closed-loop denominator $s^2+4s+K$ has all its roots in the left half-plane when $K>0$. **This is precisely the point of feedback.**

## vs.

- Difference from **internal stability**: the poles of $G$ are the denominator roots **after cancellation**. $G=\frac{s-1}{(s-1)(s+2)}=\frac{1}{s+2}$ looks BIBO stable, but the internal $e^{t}$ mode is still there, and any disturbance or modeling error will excite it. **Never use a zero to cancel a right-half-plane pole.** In controllability/observability ([[Controllability]] / [[Observability]]), this is formalized as an uncontrollable or unobservable mode.
- Difference from [[Lyapunov Stability]]: BIBO is an **input-output** (external) property, whereas Lyapunov is a **state** (internal) property that generalizes to nonlinear and time-varying systems. For linear systems the two agree under a minimal realization, but not under a non-minimal one.
- Relation to [[Routh-Hurwitz Criterion]]: Routh is not another kind of stability but **an algorithm for checking the criterion on this page** -- it counts how many roots lie in the right half-plane without solving for them.

## Related

- [[Routh-Hurwitz Criterion]] · [[Root Locus]] · [[Linear Time-Invariant System]] · [[Laplace Transform]] · [[z-Transform]] · [[Lyapunov Stability]] · [[Controllability]] · [[Observability]] · [[Block Diagram]] · [[Transient Response Specifications]]

## Appears in

- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] -- definition, derivation chain, and the three-way partition of the s-plane; the notes fill in the three premises the lecture notes omit, the two kinds of marginal, and BIBO ≠ internal stability, and point out that the lecture notes' "⟺ negative real part" argument has a gap (the resonance counterexample for the imaginary-axis direction is missing).
- [[ECE451 L01 - Describing Systems with Differential and Difference Equations]] -- the credit card balance example is a first-order instance of the discrete criterion $|a|<1$: the minimum payment rate must exceed the monthly interest.
- [[QE Control Systems|QE Control Systems (2024)]] -- the $0<K<10$ in Problem 1 and the critical point given by the auxiliary polynomial determine exactly the criterion on this page.
- [[ECE451 L07 - Sensitivity, Tracking, and System Type]] / [[ECE451 L08 - System Type, Error Constants, and Regulation]] -- this page is the gate that must be passed before the final value theorem and [[System Type|type]]: on an unstable system the final value theorem raises no error and returns a false number. The L07 lecture notes express this through action (crossing out unstable denominators), while the L08 lecture notes do not (the Type 3 example still computes $e_{ss}=7/10$ even though the closed loop is unstable).
- [[ECE451 Exam 1 - Instructor Solutions (Notes03F)]] -- Exam 1 has a question that asks only for a stability reading: $s^4+6s^3+13s^2+24s+36=(s+3)^2(s^2+4)$ ⟹ poles $\pm2j$ (**simple roots**) and $-3$ (double) ⟹ **marginally stable**. The key distinction is exactly the one on this page: a **simple root** on the imaginary axis gives constant-amplitude oscillation (bounded, not convergent), while a **repeated root** gives $t\cos\omega t$ (divergent). Using Routh, you run into an entire row of zeros at the $s^1$ row.
- [[ECE451 L16 - Frequency Response - Sinusoid In, Same-Frequency Sinusoid Out]] -- **the premise for a steady state to exist**: the sinusoidal steady-state response $|G(j\omega)|\cos(\omega t+\angle G)$ holds on the condition that $\sum B_ie^{p_it}\to0$, i.e., $G$ is stable. ✅ This time the lecture notes **state the premise explicitly** (in contrast to [[ECE451 L07 - Sensitivity, Tracking, and System Type|L07]], which used the final value theorem without a word about it). ⚠️ When unstable, $G(j\omega)$ can still be computed but corresponds to no observable quantity -- the [[Nyquist Stability Criterion|Nyquist]] criterion uses exactly this kind of purely mathematical object.
- [[ECE451 L19 - Nyquist Criterion Z = N + P]] -- extends stability from a binary verdict to **counting**: $Z$ = **number** of closed-loop right-half-plane poles, and only $Z=0$ is stable. The example that is unstable in open loop ($P=2$) but stable in closed loop shows that feedback can pull RHP poles back.
- [[QE Control Systems - Syllabus]] -- official Control Systems syllabus of the qualifying exam: frequency domain and linear systems (internal stability vs. BIBO stability)

## Next

- [[Routh-Hurwitz Criterion]] -- why it is worth continuing: the criterion says "the roots must be in the left half-plane," but the roots of high-order polynomials cannot be solved for at all, and Routh is the step that turns it into an executable algorithm.
