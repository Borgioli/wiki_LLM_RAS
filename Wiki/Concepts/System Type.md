---
type: concept
aliases:
  - Type
  - System Type
  - Type 0 / Type 1 / Type 2
  - Tracking Type
  - Regulation Type
  - Steady-State Error
  - Error Constants
  - Kp Kv Ka
  - Position / Velocity / Acceleration Error Constant
domains:
  - Robotics
  - Qualifying Exam
tags:
  - concept
  - control
  - steady-state
updated: 2026-11-01
sources: 10
---

**System Type**: the steady-state error of a stable feedback system to a polynomial input $\frac1{n!}t^nu_s(t)$ (step, ramp, parabola, ...) falls into only three classes -- $0$, finite nonzero, or $\infty$ -- and **the input order that makes the error exactly finite and nonzero** is the system type $k$. The equivalent structural definition: **the number of poles at the origin of the open loop $L(s)$ under unity feedback** (the number of integrators in the loop). The corresponding finite value is given by the **error constant** $K=\lim_{s\to0}s^kL(s)$: $e_{ss}=1/K$ ($k\ge1$) or $1/(1+K)$ ($k=0$) -- [CT] calls $K$ for $k=0,1,2$ $K_p,K_v,K_a$ respectively.

The same system has a separate type with respect to **disturbances** (regulation type): count only the integrators **upstream of the injection point** (the segment going from the output back around to the injection point); the plant's own integrators do not count.

## Why It Matters / Motivation

- **What problem it solves**: before designing, you need to know "what this loop can keep up with". Type compresses "apply the Final Value Theorem once for every kind of input" into a single integer: type 1 = zero error to a step, constant error to a ramp, cannot follow a parabola. It also points directly to **how to fix it**: to get +1, add an integrator to the loop (the I term of [[PID Control|PI control]]) rather than tune the gain -- gain only changes $K$ (the size of the error), not the type (whether the error is zero).
- **What would happen if it disappeared** (counterfactual): you would have to redo the Final Value Theorem every time the command changes, and you would not see that a structural step (one integrator) separates "zero step error" from "zero ramp error", so you might wrongly think that raising the gain can drive the ramp error to zero. The disturbance side is even worse: you would misread a "Type 2 system" as "zero error to everything" -- whereas for a disturbance injected downstream it may be only Type 0.

## Prerequisites

- [[Laplace Transform]] (Final Value Theorem) → [[Block Diagram]] (first reduce to obtain the closed loop $y/x$, or the disturbance-to-output $G/(1+DG)$) → [[BIBO Stability]] → (this concept)

Why the order cannot be reversed: the Final Value Theorem **raises no error on an unstable system; it quietly gives a plausible-looking fake number** ($\lim sF(s)$ is 0 for both $\sin\omega t$ and $e^t$). Every calculation of type and $e_{ss}$ rests on "stability has already been established"; in the words of [CT], book page 189: "it is assumed that the systems are stable, **else the analysis makes no sense at all**". And "reduce first" comes earlier because the transfer function in the formula must be **the complete closed loop from that input to the error**; substituting either the plant or the open loop is wrong.

## Variants / Lineage

- **Operational definition** (Dr. Jin, Lecture 7): sweep a family of inputs $\frac1{n!}t^n u_s$, $e_{ss}=\lim_{s\to0}s\cdot\frac1{s^{n+1}}\cdot(1-G_{cl})$; the order of the only finite nonzero cell in the table is the type.
- **Structural definition** (Dr. Jin, Lecture 8 = [CT] Eq. 4.33–4.35): $L=\frac{N_1}{s^qD_1}$ ($N_1(0),D_1(0)\ne0$) ⟹ type $=q$; $K=N_1(0)/D_1(0)$. The bridge showing the two are equivalent: the multiplicity of the zero of $1-G_{cl}=\frac1{1+L}=S(s)$ at the origin $=q$.
- **[CT] Table 4.1**: the 3×3 grid of Type 0 / 1 / 2 × step / ramp / parabola; ⚠️ the Type 0 step cell is $\frac1{1+K_p}$, with an extra "1+" (when $q=0$ both terms of the denominator $D_1(0)+N_1(0)$ survive), which no other cell has.
- **Regulation type** ([CT] §4.2.2, Dr. Jin's red-pen annotation in Lecture 8): the disturbance $w$ is injected between the controller $D=\frac{U}{s^wV}$ and the plant $G=\frac{s^pN_1}{D_1}$, and the multiplicity of the zero of $\frac{Y}{W}=\frac{G}{1+DG}$ at the origin $=\max(w,p)$; $p$ can be negative (if the plant has $q$ integrators, then $p=-q$), in which case type $=w$. Unified rule: **type = total number of integrators in the loop − number of integrators between the injection point and the output** (if that segment contains zeros at the origin, additionally take the $\max$; very rare in physical plants).
- **Rule of thumb specific to the second-order prototype**: closed-loop denominator $s^2+bs+c$, numerator $c$ ⟹ always Type 1, $e_{ss}^{\text{ramp}}=b/c=2\zeta/\omega_n$. This exposes the design tension in which $e_{ss}$ / $M_p$ / $t_s$ pull against one another ([[Transient Response Specifications]]).
- **Non-unity feedback**: the signal at the summing junction is not $x-y$, and $1-G_{cl}$ need not have a zero at the origin; even with an integrator, the step error is not zero (it is locked at $1-1/H(0)$ by the sensor gain).

## vs.

- Difference from [[Sensitivity Function]]: they are not two different things -- type is the multiplicity of the zero of $S(s)=\frac1{1+L}$ at $s=0$. On the $j\omega$ axis, $S$ reads out parameter sensitivity and frequency-domain tracking error; as $s\to0$, it reads out type and $e_{ss}$.
- Difference from [[BIBO Stability]]: type is "how accurately it tracks once stable", stability is "whether it blows up". **A high type does not imply stability** (the Type 3 worked example on p.5 of Dr. Jin's Lecture 8 has an unstable closed loop, so $e_{ss}=7/10$ is a fake answer); the type calculation itself **does not check stability**.
- Difference from gain $K$: $K$ determines **how large** the error is, type determines **whether the error is zero**. Tuning the gain can never change the type; on the [[Root Locus]], $K_v=\lim sL$ changes along with $K$, so "tuning $K$ for accuracy" and "tuning $K$ for overshoot" are one and the same adjustment.

## Related

- [[Sensitivity Function]] · [[PID Control]] (I term = the standard means of raising type by 1) · [[Second-Order System]] · [[Transient Response Specifications]] · [[Routh-Hurwitz Criterion]] (the stability gate) · [[BIBO Stability]] · [[Block Diagram]] · [[Signal Flow Graph]] (the disturbance transfer function $G/(1+DG)$ is a direct application of Mason) · [[Laplace Transform]] · [[Root Locus]] · [[Lead-Lag Compensation]] (a lag compensator raises the error constant by $D_c(0)=z/p$ while barely moving the dynamics)

## Appears in

- [[ECE451 L07 - Sensitivity, Tracking, and System Type]] -- operational definition and the worked example $G_{cl}=\frac{10}{s^2+2s+10}$ ($0,\frac15,\infty,\infty$ ⟹ type 1); the premise of the Final Value Theorem is not stated but is expressed through action (crossing out unstable denominators); $e_{ss}=2\zeta/\omega_n$ and the design tension table.
- [[ECE451 L08 - System Type, Error Constants, and Regulation]] -- structural definition, the single error constant $K$, the origin of the "1+" for $q=0$; regulation type $=\max(w,p)$ and the unified rule for $p<0$; ⚠️ the unstable Type 3 example shows that he teaches it as pure algebra.
- [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] -- the I term makes the closed-loop step response settle at 1 while the open loop settles at 0.5, a simulation illustration of type going from 0 to 1.
- [[QE Control Systems|QE Control Systems (2025)]] -- Problem 1: count the poles of $L$ at the origin to determine Type 2, back-solve $K_I$ from $K_a$, and (B) "disturbance rejection depends on the position of the integrator relative to the injection point, not on the system type itself".
- [[ECE451 L14 - Effects of Added Zeros and Poles, Lead and Lag Compensators]] -- the real purpose of a [[Lead-Lag Compensation|lag compensator]] (⚠️ the lecture notes **do not say**; they only show that it pushes the asymptote centroid to the right): $D_c(0)=z/p$ directly raises the error constant by that factor. Recalculation shows that the textbook-style $\frac{s+0.1}{s+0.01}$ buys a $10\times$ $K_v$ at the cost of $\sigma_A$ moving only from $-1$ to $-0.955$, whereas the aggressive $\frac{s+1}{s+0.1}$, also $10\times$, knocks the real part of the dominant poles from $-1$ to $-0.18$ ⟹ **the lag compensator must be placed close to the origin**.
- [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters]] -- counterexample: after pure gain places the closed-loop poles at $\zeta=0.8$, $M(0)=\frac{2K}{10+2K}=0.689$ ⟹ **31% steady-state step error** (type 0). [[Root Locus|Root locus]] design cares only about pole locations and does not touch steady-state accuracy at all.
- [[ECE451 L17 - Four Bode Building Blocks and Reading System Type at Low Frequency]] -- **the frequency-domain reading of type**: a low-frequency slope of $-20k$ dB/dec on the [[Bode Plot|Bode]] plot ⟹ type $k$; the intercept of the low-frequency asymptote extrapolated to $\omega=1$ $=K_{dB}$ ⟹ $e_{ss}=\frac1K$ ($k>0$) or $\frac{1}{1+K}$ ($k=0$). **Type and steady-state error can be read from just a plot (without an expression for $G$)**, which is a practical advantage of the frequency domain over the $s$-domain. ⚠️ The formula in the lecture notes is missing the factor of 20.
- [[ECE451 Exam 2 - Review Outline (Notes09M)]] -- the outline's $e_{ss}=\frac1K$ / $\frac1{1+K}$ ($K=\frac{N(0)}{D(0)}$) omits the premise "input order $n=$ type $k$"; it is complete only when combined into one table with $n<k\Rightarrow0$ and $n>k\Rightarrow\infty$.
- [[ECE451 Exam 2 - Instructor Solutions (Notes09F)]] -- Midterm 2 P6 works backward from the closed loop to the open loop: $\hat G=\frac{N}{D-N}=\frac{s+2.4}{s^2(s+9.4)}$ ⟹ type 2, unit parabolic input $e_{ss}=\frac{9.4}{2.4}$.

## Next

- [[PID Control]] -- why it is worth continuing: type tells you that an integrator is missing, the I term of PID is the standard way to add it, and Ziegler–Nichols gives the initial values once it has been added.
