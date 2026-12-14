---
type: concept
aliases:
  - Routh Criterion
  - Routh-Hurwitz Criterion
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - stability
updated: 2026-10-17
sources: 13
---

**Routh–Hurwitz Criterion**: determines, without solving the equation, whether all roots of the polynomial $a_ns^n+\cdots+a_0$ lie in the left half-plane. The method is to build the Routh array; **the number of sign changes in the first column equals the number of roots in the right half-plane**; all positive means stable.

A row of zeros indicates that there are roots symmetric about the origin (typically a pair of purely imaginary roots), and the **auxiliary polynomial** formed from the **row above** gives these roots directly. This is the fastest way to find $j\omega$-axis crossing points.

## Why It Matters / Motivation

- **What problem it solves**: the coefficients of the closed-loop characteristic polynomial usually contain undetermined gains ($K$, $K_P$, $K_I$). The criterion turns "over what range of this gain is the system stable" into **algebraic inequalities** in the coefficients, with no need to solve for the roots numerically at each gain value.
- **What would happen if it disappeared** (counterfactual): stability analysis with parameters would degenerate into point-by-point parameter sweeps plus numerical root finding. You would not get analytical bounds such as $0<K<10$, nor could you see early in the design "which parameter is the stability bottleneck". [[Root Locus]] is complementary to it: the root locus draws the **trajectories** of the roots as the gain varies, while Routh gives the **boundary** directly.

## Prerequisites

- [[Linear Time-Invariant System]] → (this concept)

You first need the closed-loop characteristic polynomial as an object; the criterion itself is just a purely algebraic fact about polynomials with real coefficients, and requires neither state-space nor frequency-domain methods.

## Variants / Lineage

- **Hurwitz determinants**: the equivalent determinant form (all leading principal minors positive), better suited to symbolic derivation and proofs.
- **Jury criterion**: the discrete-time counterpart, which determines whether all roots lie **inside the unit circle**. It is used for $z$-domain stability analysis; Routh cannot be applied directly (unless you first apply the bilinear transform $z=\frac{1+w}{1-w}$, which maps the unit circle to the left half-plane).
- **Auxiliary polynomial technique**: the handling of an all-zero row, which also gives the critical gain and the oscillation frequency.
- **Leading element is zero but the row is not entirely zero**: substitute $\epsilon$ and take the limit, or reverse the polynomial using $s\to1/s$.

## vs.

- Difference from [[Root Locus]]: Routh gives the **boundary** (over what gain range the system is stable), while the root locus gives the **full picture** (how the roots move with gain, and how the damping ratio and overshoot change). Either can find the critical gain, but the root locus can also answer "what is the damping at $K=4$", which Routh cannot.
- Difference from the **Nyquist criterion**: Routh acts on the **closed-loop** polynomial and requires known coefficients; Nyquist acts on the **open-loop** frequency response, can use measured data, can handle time delays, and additionally gives gain/phase margins.
- Difference from [[Lyapunov Stability]]: Routh is an algebraic criterion specific to LTI systems; Lyapunov is constructive and generalizes to nonlinear and time-varying systems.

## Related

- [[Laplace Transform]] (the object the criterion acts on is the characteristic polynomial given by $\mathcal{L}$) · [[BIBO Stability]] (the question the criterion is answering) · [[Root Locus]] · [[Pole Placement]] · [[Block Diagram]] (the closed-loop denominator $1+GH$ is its input) · [[Signal Flow Graph]] · [[Lyapunov Stability]] · [[Linear Time-Invariant System]] · [[Zero-Order Hold]]

## Appears in

- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] —— A fourth-order worked example (first column $[1,3,\frac83,-\frac{17}4,10]$, 2 sign changes ⟹ 2 right half-plane poles, independently confirmed by direct root finding) and a design problem with $K$ ($K>0$). ⚠️ The lecture notes conflate the two cases of "a 0 appears in the first column"; the **Variants / Lineage** section of this page is the correct statement.
- [[ECE451 L08 - System Type, Error Constants, and Regulation]] —— A cautionary example: the closed loop of the Type 3 example, $s^4+7s^3+0s^2+s+10$, has a missing term; the first column $[1,7,-\frac17,491,10]$ changes sign twice (root finding confirms $0.57\pm0.96j$), yet the lecture notes go ahead and compute $e_{ss}=7/10$; moreover, the $s^2$ coefficient is independent of the gain, so neither P nor PD can stabilize it.
- [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] —— The analytical version of the second Ziegler–Nichols method: $K_u$ = the gain that zeroes the $s^1$ row ($s^3+6s^2+11s+6+3K$ ⟹ $K_u=20$), and the auxiliary equation $6s^2+66=0$ gives $\omega_u=\sqrt{11}$, $P_u=1.894$.
- [[QE Control Systems|QE Control Systems (2024)]] —— Problem 1(B)(C) finds $0<K<10$, and uses the auxiliary polynomial $2s^2+10=0$ to obtain the critical gain $K=10$ and oscillation frequency $\omega=\sqrt5$; the result cross-checks with $K=4$ in (E).
- [[QE Control Systems|QE Control Systems (2025)]] —— Problem 1(D) gives $K_P>4.124\times10^{-4}$ for PI control; note that this is a **lower bound** rather than the more common upper bound.
- [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points]] —— Two routes side by side on the same page: substituting $s=j\omega$ and solving directly vs. zeroing the $s^1$ row of the Routh table. Both give $KK_0=210$, and the auxiliary polynomial $9s^2+234=0$ even agrees on $\omega=\sqrt{26}$. **The points where the root locus crosses the imaginary axis = the stable gain boundary of this criterion**; this lecture is an in-class demonstration of that correspondence.
- [[ECE451 L12 - Pole Departure Angles and Complex Pole Examples]] —— The only nontrivial condition for the third-order closed loop $s^3+(2+K)s^2+(101+4K)s+8K$ is $4K^2+101K+202>0$, whose two roots are exactly the two negative values of $K$ obtained by substituting $s=j\omega$ ⟹ **stable for all $K>0$**. "All the critical values of $K$ solved for are negative" is a proof of stability for every positive gain, not a calculation error.
- [[ECE451 Exam 1 - Instructor Solutions (Notes03F)]] —— **2 of the 8 problems on Exam 1**: filling in a particular cell of the Routh table ($H=\frac{985}{19}=51.842$, 2 sign changes in the first column ⟹ 2 RHP poles) and finding the stable gain range ($K$ enters both the $s^2$ and $s^0$ coefficients, answer $K>10.875$, critical $\omega=3$). **This criterion is one of the two most heavily weighted topics on that exam.**
- [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters]] —— The practicality of the second-order special case: when stabilizing the open-loop unstable plant $\frac{s+2}{s^2-2s+10}$, the closed loop $s^2+(K-2)s+(10+2K)=0$ **is stable as long as all coefficients are positive** ⟹ $K>2$, solved in one line; the lecture notes instead substitute $s=j\omega_0$ and separate real and imaginary parts (completing the calculation gives the same solution: $K_0=2$, $\omega_0=\sqrt{14}$). The two routes must agree at the $j\omega$ crossing points and can serve as checks on each other.
- [[ECE451 L19 - Nyquist Criterion Z = N + P]] —— **A change of role**: within the [[Nyquist Stability Criterion|Nyquist criterion]], Routh is no longer used to judge the closed loop, but to compute $P$ in $Z=N+P$ (the number of open-loop right half-plane poles). In the worked example $s^3-3s^2+10s+30$, the first column $1,-3,20,30$ changes sign 2 times ⟹ $P=2$ (✅ verified by root finding: $2.3398\pm3.5193j$, $-1.6797$). The note also independently verifies $Z=0$ using the closed loop $s^3+7s^2+30s+130$ —— **reconciling the two routes**.
- [[QE Control Systems - Syllabus]] —— Official Control Systems syllabus for the qualifying exam: frequency-domain methods

## Next

- [[Root Locus]] —— Why it is worth continuing: a geometric view of the same stability question, able to answer what Routh cannot, namely damping and the shape of the transient.
