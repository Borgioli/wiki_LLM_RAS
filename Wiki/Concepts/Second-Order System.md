---
type: concept
aliases:
  - Second-Order System
  - Second-Order Prototype
  - Damping Ratio
  - Undamped Natural Frequency
  - Natural Frequency
  - Damped Oscillation Frequency
  - Damped Natural Frequency
  - Underdamped
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - transient-response
updated: 2026-10-17
sources: 11
---

**Second-Order Prototype System**:

$$G(s)=\frac{\omega_n^2}{s^2+2\zeta\omega_n s+\omega_n^2},\qquad 0\le\zeta<1$$

Poles at $-\sigma\pm j\omega_d$; the four quantities have only **two degrees of freedom**:

$$\sigma=\zeta\omega_n,\quad \omega_d=\omega_n\sqrt{1-\zeta^2},\quad \omega_n=\sqrt{\sigma^2+\omega_d^2},\quad \zeta=\frac{\sigma}{\omega_n}$$

**Polar coordinates are the right way to read this**: $\omega_n$ is the **distance** from the pole to the origin (overall time scale), and $\zeta=\cos\theta$ is the cosine of the **angle measured from the negative real axis** (response shape). Moving outward along a ray through the origin = $\zeta$ unchanged, $\omega_n$ increased = **same shape, faster overall**.

Unit step response (exact closed form):

$$y(t)=1-e^{-\sigma t}\Bigl(\cos\omega_d t+\tfrac{\sigma}{\omega_d}\sin\omega_d t\Bigr)
=1-\frac{e^{-\sigma t}}{\sqrt{1-\zeta^2}}\cos(\omega_d t-\sin^{-1}\zeta)$$

> ⚠️ **The word "prototype" carries three premises**: the numerator is a constant (**no finite zeros**) · the denominator has **exactly two poles** · **DC gain = 1**. Break any one of them and the [[Transient Response Specifications|four specification formulas]] all become invalid or need correction.

## Why it matters / Motivation

- **What problem it solves**: it is the **only model that can be worked through completely by hand and still covers the vast majority of response shapes seen in practice**. Real systems are of higher order and have zeros, but as long as there is a pair of **dominant poles** close to the imaginary axis, the response looks like this prototype, so the two-way channel "pole locations ⟺ appearance of the response" holds — which is exactly the premise that makes [[Root Locus]] and [[Pole Placement]] **design** methods.
- **What if it disappeared** (counterfactual): time-domain specifications could only be obtained by numerically simulating a specific $G(s)$, with no way to invert them into "where should the poles go". Design would lose the three allowable regions in the s-plane ([[Transient Response Specifications]] §Design Synthesis) and degenerate into repeated trial and error on the roots.
- **The division of labor between $\zeta$ and $\omega_n$ is the whole point**: $\zeta$ alone determines the **shape** (overshoot, oscillation decay ratio), and $\omega_n$ alone determines the **time scale**. This orthogonal decomposition turns "be fast" and "be smooth" into two knobs that can be tuned separately.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Laplace Transform]] → (this concept)

The closed-form step response is just completing the square for $\mathcal{L}^{-1}\{G(s)/s\}$ plus a frequency shift; there is not a single new step in it.

## Variants / Family

- **Classified by $\zeta$**: $\zeta=0$ undamped (constant-amplitude oscillation, poles on the imaginary axis, **not BIBO stable**, $t_s=\infty$) · $0<\zeta<1$ underdamped (the main subject of this page) · $\zeta=1$ critically damped (repeated real pole) · $\zeta>1$ overdamped (two negative real poles, no overshoot, no $\omega_d$).
- **Second-order with a zero**: when a left-half-plane zero is close to the poles, the overshoot **far exceeds** the formula value; a right-half-plane zero (non-minimum phase) makes the response move in the reverse direction first (undershoot).
- **Dominant-pole approximation**: in a higher-order system, the pair of complex poles closest to the imaginary axis dominates the response, and the other far poles contribute rapidly decaying terms — this is the legitimate way to **approximate** a higher-order problem by the one on this page; when answering exam questions you must state explicitly "using a dominant second-order approximation".
- **Discrete counterpart**: in the $z$-plane, $|z|=e^{-\sigma T}$ and the argument $=\omega_d T$; constant-$\zeta$ lines become logarithmic spirals.
- **First-order comparison**: $\frac{\sigma}{s+\sigma}$ has no overshoot, $\tau=1/\sigma$, $t_r=2.2/\sigma$ (**not** $1.8/\omega_n$), and $t_s=4.6/\sigma$ has the same form as in the second-order case and is **exact** here.

## vs.

- Difference from [[Transient Response Specifications]]: **the specifications are definitions, this page is a model**. $M_p,t_p,t_r,t_s$ are defined for any step response; they have closed forms only under the model on this page.
- Difference from **frequency-domain second-order specifications**: the same $\zeta$ determines both the time-domain overshoot and the frequency-domain resonant peak / phase margin (empirical rule $\mathrm{PM}\approx100\zeta$ degrees). The time domain and the frequency domain are two readings of the same pair of poles.
- Difference from [[State Space Model (SSM)]] / higher-order models: having only two poles on this page is deliberate; it is not the upper limit of modeling capability but the **lower limit that can be computed by hand** — its value lies in being analytically solvable, not in being able to fit data.

## Related

- [[Transient Response Specifications]] · [[Root Locus]] · [[Pole Placement]] · [[Laplace Transform]] · [[Linear Time-Invariant System]] · [[BIBO Stability]] · [[Routh-Hurwitz Criterion]] · [[z-Transform]]

## Appears in

- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] — the model, the four symbols, the closed-form step response and the s-plane geometry; the note verifies the closed form with a symbolic inverse Laplace transform in sympy (the difference is identically 0), and fills in the three premises that the lecture handout never mentions, as well as the breakdown at the $\zeta=0$ endpoint.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] — the closed loop $\frac{K}{s^2+4s+K}$ is exactly this model; $\sigma=2$ is independent of $K$, so tuning $K$ only pushes up the overshoot without changing the settling time.
- [[ECE451 L07 - Sensitivity, Tracking, and System Type]] — the steady-state side: every second-order prototype is always Type 1, with $e_{ss}^{\text{ramp}}=2\zeta/\omega_n=b/c$; the table that fixes $e_{ss}=0.2$ and sweeps $\zeta$ shows that among $e_{ss}$ / $M_p$ / $t_s$ / $M_s$ no column comes for free.
- [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] — the Z–N quarter decay ratio ⟺ $\zeta\approx0.21$ ⟺ $M_p\approx51\%$, converted using the formulas on this page.
- [[QE Control Systems|QE Control Systems (2025–2026)]] — back out the dominant poles from 10% overshoot + 2% settling time, then do state-feedback / observer design.
- [[ECE451 L12 - Pole Departure Angles and Complex Pole Examples]] — the $\zeta$ trajectory on the root locus: the open-loop resonant poles $-1\pm10j$ have $\zeta=0.0995$; as $K$ increases it passes through $0.83$ → overdamped (all three roots real) → settles into the $\zeta=0.707$ of the zeros $-2\pm2j$. **The zeros drag an almost undamped mode up to 0.707.**
- [[ECE451 Exam 1 - Instructor Solutions (Notes03F)]] — **accounts for 2 of the 8 problems on Exam 1**: read off the closed-loop coefficients from $\frac{K}{s^2+Bs+KA}$ ($Q\equiv B$ always holds, and $\frac PD=1$ can be checked in seconds); from $\frac{28}{s^2+2s+28}$, find $t_p=\frac{\pi}{\sqrt{27}}=0.6046$ s. **Shortcut**: $\omega_d^2=\omega_n^2-\sigma^2=K-1$, so there is no need to compute $\zeta$ first.
- [[ECE451 L13 - Breakaway Point Correction, Departure and Arrival Angles by Hand]] — wrapping up the angles for the same locus: the resonant poles $-1\pm10j$ ($\zeta=0.0995$) depart almost horizontally to the left at $162.40°$, and finally plunge at $-137.36°$ into the zeros $-2\pm2j$ with $\zeta=0.707$. **The departure angle, breakaway point and arrival angle constrain one another**; if any one of them is wrong, the sketch will not connect.
- [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters]] — $s=(-\zeta\pm j\sqrt{1-\zeta^2})\omega_n$ as the **design entry point**: $\zeta=0.8$ gives $(-0.8\pm0.6j)\omega_n$ (a 3-4-5 right triangle, deliberately chosen by the instructor); substituting into the characteristic equation and separating real and imaginary parts solves for the gain. ⚠️ A faster equivalent route is **matching coefficients** (linear term $=2\zeta\omega_n$, constant term $=\omega_n^2$); the two routes give identical equations, and in the two-parameter example matching coefficients directly gives $P=2\zeta\omega_n-c_1$ and $K=\omega_n^2-c_0$ in one line.
- [[ECE451 L17 - Four Bode Building Blocks and Reading System Type at Low Frequency]] — **$\zeta$ in the frequency domain**: the second-order building block has its corner at $\omega_n$ and a high-frequency slope of $-40$ dB/dec, and its exact value at $\omega_n$ is $\frac{1}{2\zeta}$. ⚠️ This is **not** the resonant peak: the true peak $M_r=\frac{1}{2\zeta\sqrt{1-\zeta^2}}$ is at $\omega_r=\omega_n\sqrt{1-2\zeta^2}$, differing by 0.41 dB at $\zeta=0.3$, and **for $\zeta\ge0.707$ there is no peak at all** (the note has a comparison table with five cases).

## Next

- [[Transient Response Specifications]] — why it is worth continuing: once you have the model, what you actually use is the table mapping it to the five measurable specifications, and the design synthesis that goes in the reverse direction.

