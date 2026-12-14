---
type: concept
aliases:
  - Root Locus
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - stability
updated: 2026-11-01
sources: 15
---

**Root Locus**: the trajectories traced in the $s$-plane by the closed-loop poles as some parameter (usually the open-loop gain $K$) varies from 0 to $\infty$. The angle condition $\angle G(s)H(s)=180°$ determines the shape of the locus, and the magnitude condition $|KG(s)H(s)|=1$ determines the gain at each point.

Common sketching rules: number of branches $=n$; branches start at the open-loop poles and end at the open-loop zeros or at infinity; there are $n-m$ asymptotes, with center $\sigma_a=\frac{\sum p_i-\sum z_j}{n-m}$ and angles $\theta_a=\frac{(2k+1)180°}{n-m}$; the departure angle at a complex pole is $\theta_d=180°-\sum\angle(p-p_i)+\sum\angle(p-z_j)$.

## Why It Matters / Motivation

- **What problem it solves**: it turns "what happens if the gain is turned up" into a readable picture. It shows the stability boundary, damping ratio, dominant pole locations, and transient shape all at once, so it is a **design** tool and not merely an analysis tool — to decide where the zeros and poles of a lead/lag network should go, just look at where the locus gets pulled.
- **What if it disappeared** (counterfactual): only the stability interval given by [[Routh-Hurwitz Criterion]] would remain, with no knowledge of the damping or overshoot at any point inside that interval; compensator design would lose its geometric intuition and degenerate into repeated trial-and-error root finding.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Routh-Hurwitz Criterion]] → (this concept)

Routh is listed as a prerequisite because the two must agree at the $j\omega$-axis crossing: the auxiliary polynomial of Routh gives the crossing frequency and critical gain, which is exactly that point on the root locus plot. Getting the algebraic answer before drawing lets the two check each other; conversely, only drawing the plot makes it easy to misestimate the crossing point.

## Variants / Family

- **Zero-degree root locus**: with positive feedback or negative gain, the angle condition becomes $0°$, and the rules change accordingly.
- **Parameter root locus**: the varying quantity is not the gain but some physical parameter (time constant, mass); first rearrange the characteristic equation into the form $1+\lambda F(s)=0$, and the whole set of rules can be reused.
- **Discrete root locus**: the rules are exactly the same, except that the stability region changes from the left half-plane to the inside of the unit circle — when reading the plot, look for when the locus exits $|z|=1$.
- **Root contour**: a family of loci obtained when two parameters vary simultaneously.

## vs.

- Difference from [[Routh-Hurwitz Criterion]]: Routh gives the **boundary**, the root locus gives the **whole picture**. Either can find the critical gain, but only the root locus can answer "what is the damping ratio at $K=4$".
- Difference from **Bode / Nyquist**: the root locus looks at the **closed-loop poles** in the $s$-plane, while frequency methods look at the **open-loop response** in the frequency domain. Frequency methods can use measured data and can handle time delays and uncertainty (gain/phase margins); the root locus requires an analytical model but maps more directly to transient metrics.
- Difference from [[Pole Placement]]: the root locus is a **one-dimensional** search for SISO systems (only one gain is adjustable, and the poles can only lie on the locus); pole placement uses full-state feedback and can put the poles at **arbitrary** locations. This is precisely the core gain of state-space methods over classical methods.

## Related

- [[Laplace Transform]] (where the concept of a pole comes from) · [[Routh-Hurwitz Criterion]] · [[BIBO Stability]] · [[Transient Response Specifications]] (which gives the region the locus should aim for) · [[Second-Order System]] · [[Pole Placement]] · [[Block Diagram]] · [[Linear Time-Invariant System]] · [[Zero-Order Hold]] · [[Lead-Lag Compensation]] (used to change the locus itself, rather than merely choosing a point on it)

## Appears in

- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] — the entry point to this concept: for $\frac{K}{s(s+4)}$ under unity feedback, as $K$ increases from 0 the two real poles meet at $-2$ and then split along the vertical line $\mathrm{Re}=-2$; **that vertical line is the root locus of this system**.
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] — the design synthesis gives the target the locus should aim for: $t_r\to$ circle, $M_p\to$ ray wedge, $t_s\to$ vertical line, and the intersection of the three.
- [[ECE451 L10 - Intro to Root Locus - Closed-Loop Pole Migration with K and Open-Loop Zero Attraction]] — **the formal introduction in this course**: for $\frac{K}{s(s+2)}$ the two poles meet at $-1$ and then split vertically ($\zeta=1/\sqrt K$, and $\sigma$ does not change with $K$); after adding a zero, $\frac{s+3}{s(s+2)}$, the complex portion becomes a **circle centered at the zero $-3$ with radius $\sqrt3$**, with breakaway at $-1.268$ / break-in at $-4.732$, and $\zeta_{\min}=0.816$ — the minimal example of a PD zero pulling the locus to the left. Dividing through by $K$ proves that "as $K\to\infty$ the poles approach the open-loop zeros".
- [[QE Control Systems|QE Control Systems (2024)]] — the five independent parts of Problem 1 cover the whole toolkit: asymptote center $-2/3$ with angles $\pm60°,180°$, Routh giving $0<K<10$, the auxiliary polynomial giving the critical point $(K,\omega)=(10,\sqrt5)$, a complex pole departure angle of $-26.6°$, and solving backward for $K=4$ from a specified closed-loop pole $s=-1$.
- [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points]] — **the introduction of the rules**: real-axis segments (an odd number of poles and zeros to the right) · a one-step derivation of the angle condition $\sum\angle(s-z)-\sum\angle(s-p)=180°$ · for the imaginary-axis crossing he does not use Routh but substitutes $s=j\omega$ and separates real and imaginary parts · the last page proves **breakaway point = repeated root of the characteristic equation**. Third-order example $\frac{K_0}{(s+2)(s+3)(s+4)}$: $\omega=\pm\sqrt{26}$, $KK_0=210$ (same solution as Routh), breakaway point $-2.4226$ ($KK_0=\frac{2\sqrt3}{9}$, computed additionally in the notes). ⚠️ His rule of thumb for real-axis segments holds only when $n+m$ is odd.
- [[ECE451 L12 - Pole Departure Angles and Complex Pole Examples]] — **departure angle** ([CT] RULE 4): take the limit $s\to p_0$ of the angle condition, where $\psi$ belongs to the zeros and $\phi$ to the other poles. The worked example $\frac{s^2+4s+8}{s(s^2+2s+101)}$ shows two behaviors not seen before: ① the values of $K$ solved for at the imaginary-axis crossing are **all negative** ⟹ stable for all $K>0$; ② **a break-in ($-13.10$, $K=25.375$) and a breakaway ($-2.92$, $K=62.472$) both appear** on the same locus. ⚠️ This step in the handout was crossed out in red pen and never filled in; the correct quartic and the two points were supplied by the notes.
- [[ECE451 L13 - Breakaway Point Correction, Departure and Arrival Angles by Hand]] — **complete numerical examples of departure and arrival angles** (the only time in this course that a third-order example with complex zeros and poles is computed from start to finish): $\theta_{dep}=\psi_1+\psi_2-\phi_1-\phi_2+180°=162.4008°$, $\theta_{arr}=\sum\phi-\psi_1-180°=-137.3614°$. Two mechanical pitfalls: the **atan quadrant** ($\angle(-1+10j)=+95.7106°$, not the $-84.29°$ that a calculator gives directly) and the **sign of the last term** (departure $+180$ / arrival $-180$). His self-check: take a point on the locus immediately next to $p_0$ and measure the angle directly; agreement within 5% passes (recomputation gives $154.54°$ vs $162.40°$, a 4.8% difference, so the judgment is accurate). ⭐ This lecture also fills in the breakaway points crossed out in the previous one, $-13.0957$ / $-2.9196$, **matching digit for digit the supplementary computation in the notes recorded on the L12 card**.
- [[ECE451 L14 - Effects of Added Zeros and Poles, Lead and Lag Compensators]] — **the turn from analysis to design**: the effects of adding poles / adding zeros on the asymptotes are unified in $\theta_{\min}=\frac{180°}{n-m}$ ($n-m\ge3$ ⟹ there necessarily exists a $K$ that makes the closed loop unstable). The asymptote center becomes a design criterion: a compensator does not change $n-m$, so $\Delta\sigma_A=\frac{z-p}{n-m}$, with [[Lead-Lag Compensation|lead]] shifting it left and lag shifting it right. ⚠️ This fixes only the asymptotes, not the dominant poles — recomputation shows that after lead compensation the slowest pole tends toward the compensator zero rather than $\sigma_A$.
- [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters]] — **three standard ways of posing design problems with the locus**: ① stabilizing an open-loop unstable plant ($\frac{s+2}{s^2-2s+10}$, supplementary computation gives $K_0=2$, $\omega_0=\sqrt{14}$); ② a $\zeta$ specification = a ray in the $s$-plane $s=(-\zeta\pm j\sqrt{1-\zeta^2})\omega_n$, intersected with the locus (in this example a circle centered at the zero $-2$ with radius $\sqrt{18}$) ⟹ $\omega_n=5.6694,K=11.0710$; ③ two-parameter design. ⚠️ **When the closed loop is second order, matching coefficients is far faster than drawing the plot**, and the three routes (complex substitution / coefficient matching / circle ∩ constant-damping line) give word-for-word identical equations. ⚠️ The magnitude condition has been missing for five consecutive lectures since L11; this lecture gets around it by clicking in MATLAB.
- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] — ⭐ **one critical $K$ across three plots**: the $K$ at which the root locus crosses the imaginary axis = the reciprocal of the magnitude at $\angle G=-180°$ on the [[Bode Plot|Bode]] plot = $-\frac1P$ at the negative real axis intersection of the [[Nyquist Stability Criterion|Nyquist]] plot. The strongest cross-check in this course so far; the [[Stability Margins|gain margin]] is this same $K$ read off a different plot.
- [[ECE451 Exam 2 - Instructor Solutions (Notes09F)]] — Midterm 2, P7 imaginary-axis crossing (separating real and imaginary parts, $K=0.725$, $\omega=4.3191$) and P8 finding $\omega_n=12.4097$ for a given $\zeta=0.7071$ ($K=21.25$); the plants in both problems are open-loop unstable.
- [[QE Control Systems - Syllabus]] — official syllabus for the Control Systems qualifying exam: frequency-domain methods

## Next

- [[Pole Placement]] — why it is worth continuing: only after seeing clearly the limit of what a single SISO gain can achieve does the significance of state feedback being able to assign poles arbitrarily become apparent.
