---
type: concept
aliases:
  - PID
  - PID Controller
  - PI Control
  - PD Control
  - Three-Term Controller
  - Ziegler–Nichols Tuning
  - Ziegler-Nichols Tuning
  - Ziegler–Nichols
  - Ziegler-Nichols
  - Z–N Tuning
  - Z-N Tuning
  - Process Reaction Curve
  - Reaction Curve Method
  - Ultimate Gain
  - Ultimate Gain Method
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - controller-design
  - tuning
updated: 2026-10-25
sources: 8
---

**PID Control**: after the error and before the plant, place a three-term controller $C(s)=K_p+\dfrac{K_I}{s}+K_Ds=K_p\Bigl(1+\dfrac1{T_Is}+T_Ds\Bigr)$ ($K_I=K_p/T_I$, $K_D=K_pT_D$; $T_I$ is called the integral / reset time and $T_D$ the derivative time, both in seconds). P adjusts the loop gain, I adds an integrator to the loop ([[System Type|system type]] +1, zero error under constant disturbances), and D responds to the rate of change of the error (adds damping and fills in missing coefficients of the characteristic polynomial). **Ziegler–Nichols tuning** consists of two empirical methods that require no modeling and give initial values from a table: Method 1 reads $A,L,\tau$ ($R=A/\tau$) from the open-loop step response of the plant, and Method 2 raises the proportional gain to sustained critical oscillation and reads $K_u,P_u$. Both target a quarter-amplitude decay ratio ($\zeta\approx0.21$).

## Why It Matters / Motivation

- **What problem it solves**: each of the three knobs has its own job, and for a second-order plant they can assign all three coefficients of the closed-loop characteristic polynomial $s^3+(a_1+Ak_D)s^2+(a_2+Ak_P)s+Ak_I$ arbitrarily ([CT] Eq. 4.77). You can get started without a model, and to this day the vast majority of loops in industrial process control are PID. Z–N further reduces "getting started" to two experiments plus one table.
- **What would happen without it** (counterfactual): with P control only, a Type 0 system always has an offset of $\frac1{1+K}$, and increasing the gain sacrifices damping and can destabilize higher-order systems; without D, a characteristic polynomial with a missing term (such as $s^4+7s^3+0s^2+\cdots$) fails the Hurwitz necessary condition no matter how the gains are adjusted. Without rules like Z–N, tuning falls back to "trying values one by one" — the 1942 work of Ziegler and Nichols was meant precisely to end this hit-and-miss approach.

## Prerequisites

- [[System Type]] → [[Routh-Hurwitz Criterion]] → [[Transient Response Specifications]] → (this concept)

You need to understand system type first to know what the I term is adding and why adjusting the gain cannot replace it; Routh is the analytical version of Method 2 ($K_u$ = the gain that makes the $s^1$ row zero, $\omega_u$ = the root of the auxiliary equation, $P_u=2\pi/\omega_u$); the time-domain specifications are the yardstick for judging whether a Z–N result is any good (decay ratio 0.25 ⟺ $\zeta\approx0.21$ ⟺ $M_p\approx51\%$).

## Variants / Lineage

- **P / PI / PD / PID**: [CT] §4.3.1–4.3.5. The price of the I term is an extra pole, phase lag, and windup under saturation; the D term amplifies noise, and a pure $K_Ds$ is not realizable (in practice it carries a high-frequency pole, [CT] footnote 5).
- **Two parameterizations**: parallel $(K_p,K_I,K_D)$ and standard $(K_p,T_I,T_D)$; the tables give the latter, while problems often ask for the former. ⚠️ The D term is $T_D\cdot s$ (multiplication). Dr. Jin's Lecture 9 writes it as $\frac1{T_D}s$ in two places; plugging in his own numbers gives a 26-fold discrepancy, so it is judged to be a typo.
- **Z–N Method 1 (reaction curve, [CT] Table 4.2)**: model $\frac{Ae^{-Ls}}{\tau s+1}$; P $K_p=\frac1{RL}$; PI $K_p=\frac{0.9}{RL},T_I=\frac L{0.3}$; PID $K_p=\frac{1.2}{RL},T_I=2L,T_D=0.5L$. $K_p\propto1/(RL)$ ($RL$ is the "degree of difficulty of control"), and $T_I/T_D=4$. **How the "steepest line" is drawn can change the answer by 20%**: tangent at the inflection point (the [CT] definition) vs. a secant through two points on the curve (Dr. Jin's worked example). On an exam, follow the construction given in the question.
- **Z–N Method 2 (ultimate gain, [CT] Table 4.3)**: P $K_p=0.5K_u$; PI $K_p=0.45K_u,T_I=P_u/1.2$; PID $K_p=\mathbf{0.6}K_u,T_I=0.5P_u,T_D=0.125P_u$. ⚠️ [CT] 7th ed prints $1.6K_u$, which is a typesetting error (both the original literature and the parallel structure with the Method 1 coefficients $1\to0.9\to1.2$ point to $0.6$). Correspondence between the two tables: $P_u\approx4L$, $\frac1{RL}\leftrightarrow\frac{K_u}2$.
- **Z–N gives initial values, not final values**: an overshoot of 40–60% is the designed outcome; [CT] Example 4.8 halves $K_p$ after obtaining the table value. The systematic follow-up methods are [[Root Locus]] (placing the PID zeros while watching where the poles go) and frequency-domain design ($K_u$ = the denominator of the gain margin).
- **Digital implementation**: weeks 13–15 use Tustin's method to discretize $K_Ds$ and $K_I/s$.

## vs.

- Difference from [[Linear Quadratic Regulator (LQR)]] / [[Pole Placement]]: those require a model and place all poles at specified locations in state space; PID requires no model and has only three knobs, so for a higher-order plant it can assign only three coefficients.
- Difference from [[Model Predictive Control (MPC)]]: MPC handles constraints and prediction explicitly; the "anticipatory" nature of PID is merely the first derivative of the error.
- Difference from [[System Type]]: system type is an analysis quantity (how many integrators are in the loop), while the I term of PID is the design action that adds one.

## Related

- [[System Type]] · [[Routh-Hurwitz Criterion]] · [[Transient Response Specifications]] · [[Second-Order System]] · [[Sensitivity Function]] · [[Root Locus]] · [[Block Diagram]] ($F/C/G/H$ standard structure: prefilter / controller / plant / sensor) · [[Pole Placement]] · [[Linear Quadratic Regulator (LQR)]] · [[Lead-Lag Compensation]] (a zero-pole parameterization of the same block: lead ≈ PD, lag ≈ PI)

## Appears in

- [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] — the three controller types, the two Z–N tables, and the worked example $G=\frac3{(s+1)(s+2)(s+3)}$ ⟹ $K_p=15,T_I=0.78,T_D=0.195$; the notes add the true tangent ($t^*=\ln3$, $K_p=12.5$), the analytical solution of Method 2 ($K_u=20,P_u=1.894$), and closed-loop simulations of the three tunings (the true-tangent tuning has a decay ratio of exactly 0.25). ⚠️ Both the typo writing the D term as $\frac1{T_D}s$ and the [CT] $1.6K_u$ printing error were found in this lecture.
- [[ECE451 L10 - Intro to Root Locus - Closed-Loop Pole Migration with K and Open-Loop Zero Attraction]] — the D term from the root locus perspective: adding the PD controller $K(s+3)$ to $\frac1{s(s+2)}$, the open-loop zero at $-3$ bends the complex branches from a vertical line into a circle around $-3$, and the damping changes from $1/\sqrt K\to0$ to a worst case that is still $0.816$ (the notes' interpretation; the original lecture handout does not point this out).
- [[ECE451 L08 - System Type, Error Constants, and Regulation]] — the theoretical basis for the I term adding +1 to both the tracking and regulation types; the counterexample with a missing $s^2$ term on p.5 is the motivation for the D term (in that example even PD cannot save it, and a lead compensator with a pole is needed).
- [[QE Control Systems|QE Control Systems (2025)]] — Problem 1, PI control of a robot arm joint: the I term drives the step disturbance error to zero, $K_I$ is solved backward from $K_a$, and Routh gives the lower bound on $K_P$. The Z–N tables have not been tested in three sittings of the QE.
- [[ECE451 L14 - Effects of Added Zeros and Poles, Lead and Lag Compensators]] — gives the interface between PD and the [[Lead-Lag Compensation|lead compensator]]: the ideal D term $D_c=K(s+z)$ is **not a proper rational function and cannot be physically built** (and it amplifies sensor noise); adding one far pole yields a lead compensator ⟹ **a lead compensator is a realizable PD**. The "first try" $D=s+3$ with $\frac1{s(s+2)}$ in the lecture notes is exactly the PD example from L10, unchanged.
- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] — **the $K_u$ of Z–N Method 2 is the [[Stability Margins|gain margin]]**: tuning $K$ to critical oscillation in [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning|L09]] is a physical operation, which in the frequency domain becomes a single reading on the [[Nyquist Stability Criterion|Nyquist]] plot (the curve passes exactly through $-1$).
- [[Preserving Operator Intent Under Actuation Constraints]] — gravity feedforward + cascaded position–velocity loops; "the reference integrates only the QP-feasible velocity and resynchronizes to the measurement on dropout" is anti-windup at the reference trajectory level (see [[Actuator Saturation]])

## Next

- [[Root Locus]] — why it is worth continuing: Z–N gives one point, while the root locus gives the whole curve; where to put the two PID zeros, and how large the overshoot is as $K_p$ moves to a given value, are all read from that plot.
