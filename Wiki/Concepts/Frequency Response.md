---
type: concept
aliases:
  - Frequency Response
  - Magnitude Response
  - Phase Response
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - frequency-domain
updated: 2026-11-01
sources: 6
---

**Frequency Response**: the complex function $G(j\omega)$ obtained by evaluating the transfer function $G(s)$ along the imaginary axis. For a **stable** [[Linear Time-Invariant System|LTI]] system, the steady-state output to a sinusoidal input is a sinusoid of the **same frequency**, with only two changes: the amplitude is multiplied by $|G(j\omega)|$ (**magnitude response**), and the phase is shifted by $\angle G(j\omega)$ (**phase response**).

$$\cos(\omega t)\ \longrightarrow\ |G(j\omega)|\cos\big(\omega t+\angle G(j\omega)\big)$$

"Same frequency" is not an assumption but a conclusion: in the partial fraction expansion of $Y(s)=G(s)\frac{1}{s-j\omega}$, **the input pole $j\omega$ remains as it is (its residue is exactly $G(j\omega)$), while all the terms from the system poles are transients**, which decay away when the system is stable.

## Why It Matters / Motivation

- **What problem it solves**: it turns "what the system does to a signal" from solving differential equations into **looking up a table**. Any input can be decomposed into a superposition of sinusoids, so a single complex function $G(j\omega)$ describes the entire linear behavior of the system. More crucially, it **can be measured experimentally**: a frequency sweep gives $|G|$ and $\angle G$ without needing the analytical expression of $G$, whereas [[Root Locus]] and [[Routh-Hurwitz Criterion]] both require a model.
- **What would happen if it disappeared** (counterfactual): [[Bode Plot]], [[Nyquist Stability Criterion]] and [[Stability Margins]] would all lose their definitions; for plants that have only experimental data and no model (typical industrial processes), stability and robustness analysis would be impossible, leaving only trial and error.

## Prerequisites

- [[Laplace Transform]] → [[Linear Time-Invariant System]] → [[BIBO Stability]] → (this concept)

Why the order cannot be reversed: **the very existence of a steady state depends on stability**. When $G$ is unstable, the transient terms $\sum B_ie^{p_it}$ diverge; $G(j\omega)$ can still be computed but does not correspond to any observable steady state. Only after understanding BIBO do you know when this definition is physical and when it is merely a mathematical object (the [[Nyquist Stability Criterion|Nyquist]] criterion draws the frequency response of an open-loop unstable $G$, using precisely the latter).

## Variants / Lineage

- **Discrete-time frequency response**: $G(e^{j\omega T})$, evaluated along the unit circle rather than the imaginary axis, consistent with the stability region of the [[z-Transform]] ($|z|<1$ corresponds to $\operatorname{Re}s<0$).
- **Closed-loop frequency response** $T(j\omega)=\frac{G}{1+G}$: closed-loop metrics such as bandwidth and resonant peak $M_r$ are read from it ([CT] §6.6).
- **Sensitivity function** $S(j\omega)=\frac{1}{1+L}$: the [[Sensitivity Function|sensitivity]] is read on the same imaginary axis, and together with $S+T=1$ it forms the main language of frequency-domain design.

## vs.

- Difference from the **step response**: two probes of the same set of poles. The step gives time-domain specifications ($M_p$, $t_s$, see [[Transient Response Specifications]]), while the frequency response gives frequency-domain specifications (bandwidth, $M_r$); the two are interchangeable but are not the same plot.
- Difference from [[Root Locus]]: the root locus lets $s$ move over the whole plane as $K$ varies, whereas the frequency response **pins $s$ to the imaginary axis** with $K$ fixed. $|G|$ and $\angle G$ are the special case of the root locus magnitude condition and angle condition on the imaginary axis.

## Related

- [[Bode Plot]] · [[Nyquist Stability Criterion]] · [[Stability Margins]] · [[Laplace Transform]] · [[Linear Time-Invariant System]] · [[BIBO Stability]] · [[Second-Order System]] · [[Transient Response Specifications]] · [[Sensitivity Function]] · [[z-Transform]]

## Appears in

- [[ECE451 L16 - Frequency Response - Sinusoid In, Same-Frequency Sinusoid Out]] -- **where this concept is defined**: the steady state is derived from the partial fractions of $Y=G\cdot\frac{1}{s-j\omega}$, with the residue exactly $G(j\omega)$; taking the real part gives $|G|\cos(\omega t+\angle G)$. ✅ The lecture notes state the premise "$G$ is stable" explicitly. Added in the notes: the resonance exception when $j\omega$ hits a pole of $G$, and conjugate symmetry $G(-j\omega)=\overline{G(j\omega)}$.
- [[ECE451 L17 - Four Bode Building Blocks and Reading System Type at Low Frequency]] -- draws $|G|$ and $\angle G$ as two logarithmic plots.
- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] -- draws the same $G(j\omega)$ as a trajectory in the complex plane.
- [[ECE451 Exam 2 - Instructor Solutions (Notes09F)]] -- Midterm 2 P5, sinusoidal steady-state phase: the real part of the denominator of $G(j10)$ is negative, so taking arctan directly would be off by 180°; the correct value is $\phi=-109.54°$ (not solved by the instructor, added in the notes).

## Next

- [[Bode Plot]] -- why it is worth continuing: once the definition is in place, the first thing is **how to plot these two real functions, and be able to do so by hand**.
