---
type: concept
aliases:
  - Transient Response Specifications
  - Time-Domain Specifications
  - Step Response Specifications
  - Overshoot
  - Maximum Overshoot
  - Settling Time
  - Rise Time
  - Peak Time
  - Design Synthesis
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - transient-response
updated: 2026-10-05
sources: 7
---

**Transient Response Specifications (time-domain specifications of the step response)**: five measurable quantities that characterize the shape of a step response.

| Specification | Definition |
|---|---|
| $y_{ss}$ | Final value |
| $M_p$ | **Maximum overshoot**, $\dfrac{y_{\max}-y_{ss}}{y_{ss}}$ — **already divided by the final value**, so it is a relative quantity |
| $t_p$ | Peak time (to the first peak) |
| $t_r$ | Rise time, **from $0.1y_{ss}$ to $0.9y_{ss}$** (10–90%) |
| $t_s$ | Settling time, the instant of the last exit from the $\pm$ tolerance band |

For the [[Second-Order System|second-order prototype]] there are closed forms, **but only the first two are exact**:

$$M_p=e^{-\pi\zeta/\sqrt{1-\zeta^2}}=e^{-\pi\sigma/\omega_d}\ \ \textbf{(exact)}\qquad
t_p=\frac{\pi}{\omega_d}\ \ \textbf{(exact)}$$
$$t_s\approx\frac{4.6}{\sigma}\ \ \text{(envelope approximation, 1\% criterion)}\qquad
t_r\approx\frac{1.8}{\omega_n}\ \ \text{(rough approximation)}$$

**Each of the four depends on only one quantity** — which is exactly why they can be used in reverse as design tools.

**Memory anchors**: $\zeta=$ 0.3 / 0.4 / **0.5** / 0.6 / **0.7** $\Rightarrow M_p=$ 37% / 25% / **16%** / 9.5% / **4.6%**.

## Why it matters / Motivation

- **What problem it solves**: it turns a vague requirement such as "the response should look good" into three numbers ($M_p,t_r,t_s$), and then into an **allowable pole region that can actually be drawn** on the s-plane. Without this step, control design has no target.
- **What would happen without it** (counterfactual): performance could only be judged by simulation after the fact, and could not be converted into constraints on pole locations before design; [[Root Locus]] would degenerate into an observation tool for "watching where the roots go", losing the criterion for "where the roots should be pulled".
- **Design synthesis (the forward relations used in reverse)** — each of the three specifications makes one cut in the s-plane:

  | Specification | Constraint | Geometry | Allowable region |
  |---|---|---|---|
  | $t_r\le T_r$ | $\omega_n\ge1.8/T_r$ | A **circle** centered at the origin | Outside the circle |
  | $M_p\le M$ | $\zeta\ge\zeta(M)$ | A pair of **rays** through the origin (wedge) | Inside the wedge |
  | $t_s\le T_s$ | $\sigma\ge4.6/T_s$ | **Vertical line** $\mathrm{Re}\,s=-\sigma$ | Left of the line |

  Inverting $M_p\to\zeta$: $\zeta=\dfrac{-\ln M_p}{\sqrt{\pi^2+\ln^2 M_p}}$. Common values: $M_p=$ 16% / 10% / 5% $\Rightarrow\zeta=$ 0.50 / 0.59 / 0.69.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Laplace Transform]] → [[BIBO Stability]] → [[Second-Order System]] → (this concept)

First the system must be stable (otherwise there is no $y_{ss}$ and the specifications cannot be defined), and then the second-order prototype model is needed for the closed forms to exist.

## Variants / Lineage

- ⚠️ **The tolerance band criterion is not standardized, so always check the problem**: 1% ⟹ $\ln100=4.6$; 2% ⟹ $\ln50=3.9\approx4$; 5% ⟹ $\ln20=3.0$. **4.6 is just $\ln100$**; remember where it comes from and you can recompute it yourself. **UIC ECE 451 uses 1%; the ECE PhD qualifying exam uses 2%** (stated explicitly in parentheses in the problem statement).
- **Other definitions of $t_r$**: 0→100% (meaningful only for systems without overshoot). **With a different definition, the constant 1.8 is wrong**.
- **The true value of $t_s$ is staircase-like**: the curve oscillates as it works its way into the tolerance band, and the "last exit" jumps between adjacent peaks. In a numerical sweep (1% band), the true value jumps between $3.8/\sigma$ and $5.6/\sigma$, with $4.6$ falling in the middle — **the error is on the order of ±20%, and it is not monotonic**. The textbook also drops the $1/\sqrt{1-\zeta^2}$ of the true envelope.
- **The approximation for $t_r$ is the roughest**: the true value of $\omega_n t_r$ increases monotonically from 1.06 ($\zeta=0.05$) to 2.88 ($\zeta=0.9$), and $1.8$ **is exact only at $\zeta=0.577$**, being off by +36% at $\zeta=0.3$ and −27% at $\zeta=0.8$. When more accuracy is needed, use the linear correction $t_r\approx(2.16\zeta+0.60)/\omega_n$ (error ≤6% within $0.3\le\zeta\le0.8$).
- **Steady-state specifications**: steady-state error $e_{ss}$ / system type / error constants are a separate family of specifications that govern how accurate the final value is, whereas this page governs how good the process looks.

## vs.

- Difference from [[Second-Order System]]: **this page is the definitions, that page is the model**. The five specifications can be measured on any step response; the closed forms hold only under that model.
- Difference from **frequency-domain specifications** (bandwidth, resonant peak, gain/phase margin): they are two readings of the same pair of poles. $\zeta$ determines both $M_p$ and phase margin ($\mathrm{PM}\approx100\zeta$ degrees), and $\omega_n$ is of the same order of magnitude as the bandwidth.
- ⚠️ **$M_p$ is a relative quantity, not the absolute excess**. When $G(0)\ne1$, the peak $=y_{ss}(1+M_p)$. Example: $\frac{10}{s^2+4s+25}$ has $M_p=25.4\%$, but $y_{ss}=0.4$, so the peak is $0.502$ rather than $1.254$. **A constant in the numerator does not affect any of the four formulas** (they are all determined by the poles); it only scales the whole response.

## Related

- [[Second-Order System]] · [[Root Locus]] · [[Pole Placement]] · [[BIBO Stability]] · [[Laplace Transform]] · [[Linear Time-Invariant System]] · [[State Observer]] · [[Lead-Lag Compensation]] (the means of moving the locus into the specification region)

## Appears in

- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] — the complete source of the five definitions + four formulas ([CT] §3.4); the notes check each one numerically and quantify the errors of the two approximations, and also confirm that this course uses the **1% criterion**.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] — reading the time domain after finding the stable gain range: for $\frac{K}{s^2+4s+K}$, $\sigma$ is independent of $K$, so **tuning $K$ cannot change $t_s$, it only pushes up the overshoot**.
- [[QE Control Systems|QE Control Systems (2025–2026)]] — solving backward for the dominant poles from "10% overshoot + 2% settling time" is a direct application of the design synthesis on this page (with 4.6 replaced by 4).
- [[ECE451 Exam 1 - Instructor Solutions (Notes03F)]] — Exam 1 tests $t_p$ directly: $\frac{1}{s(s+2)}$ with added gain $K=28$, $t_p=\frac{\pi}{\omega_d}=\frac{\pi}{\sqrt{K-1}}=0.6046$ s. **What he wants is a number, not the derivation** — the formula table on this page is all that is needed.
- [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters]] — ⚠️ **the most powerful empirical demonstration that "the $M_p$ formula is not the true overshoot"**: a MATLAB root locus data tip reports $M_p=1.52\%$ (converted from $\zeta=0.8$ via $e^{-\pi\zeta/\sqrt{1-\zeta^2}}$; it does not know that the closed loop has other poles and zeros), while that closed loop has a zero at $-2$ and a pole real part of $-4.5355$ (zero strength $0.44$), and RK4 integration gives a **true overshoot of $61.4\%$** — a 40-fold difference. Whenever an $M_p$ comes from MATLAB, first ask whether it was computed or estimated.

## Next

- [[Root Locus]] — why it is worth continuing: once the three allowable regions have been drawn, the next step is to see how the closed-loop poles move with gain and whether they can get into that region.
