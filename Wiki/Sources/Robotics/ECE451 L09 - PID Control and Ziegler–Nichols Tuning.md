---
type: source
domains: [Robotics]
source_path: "[[lecture_09_pid_control_ziegler_nichols]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 09 (Notes04F)
date: 2026-09-18
aliases: [ECE451 Lecture 09, ECE 451 Lecture 9, Notes04F]
tags: [course, control-systems, pid, ziegler-nichols, tuning, process-reaction-curve, ultimate-gain, lecture]
updated: 2026-10-05
---

## TL;DR

ECE 451 Lecture 9 (week 4, Friday; wraps up Ch4(1–3)). The previous two lectures were all analysis; this one is the **first time we design**: put a [[PID Control|PID controller]] $C=K_p(1+\frac1{T_Is}+T_Ds)$ in the loop, with two sets of "tune by the table" initial values — Ziegler–Nichols method 1 (read $A,L,\tau$ off the open-loop reaction curve, $R=A/\tau$) and method 2 (drive the closed loop to critical oscillation and read $K_u,P_u$). One page of definitions + two pages of tables + two pages of worked example ($G=\frac3{(s+1)(s+2)(s+3)}$ ⟹ $K_p=15,T_I=0.78,T_D=0.195$), with **no explanation of why each term works** (the notes fill this back in from [CT] §4.3.1–4.3.5). The source is traced to [CT] §4.3, mainly §4.3.6 (book pages 196–211).

## Key Contributions / Claims

- ✅ The method 1 table matches [CT] Table 4.2 cell for cell; the method 2 table is identical except for $k_P$ in the PID row — **he writes $0.6K_u$, [CT] 7th ed prints $1.6K_u$**. $0.6$ is the original Ziegler–Nichols 1942 value, and that [CT] cell is a typo (the notes give three reasons and verify with the worked example).
- ✅ **Every number in the worked example reproduces** ($A=0.5$, $R=0.205$, $L=0.3902$, $\tau=2.439$, $K_p=15$). ⚠️ However, the "tangent" he draws is a **secant** through the two points $t=1,2$; the true inflection point is $t^*=\ln3$, and the true tangent gives $K_p=12.5$ (a 20% difference). Z–N is an empirical method, so both are "correct"; **on the exam, follow the construction the problem gives**.
- ⚠️ **On both p.2 and p.5 the D term is written as $\frac1{T_D}s$; it should be $T_Ds$** (determined three ways: dimensions, [CT] Eq. 4.92, and substituting his own numbers: $K_D=2.93$ vs $76.9$, a factor of 26, where the latter has dominant poles at $-0.10\pm0.48j$ and takes 45 s to converge). Both pages write it this way; to be confirmed at office hour.
- ✅ **Closed-loop simulation** (the original only has a sketch): his tuning gives 62% overshoot and a decay ratio of 0.40; the true-tangent tuning gives a **decay ratio of exactly 0.25** (the Z–N design target); method 2 PID gives 44% overshoot. All are stable with $y_{ss}=1$ (I term ⟹ type 1), compared with open-loop $\text{step}(G)\to0.5$ — the "1" and "0.5" on his sketch depict exactly the [[System Type|type]] going from 0 to 1.
- ✅ **On an exam, method 2 is a Routh problem**: $K_u$ = the gain that zeroes the $s^1$ row, $\omega_u$ = the root of the auxiliary equation, $P_u=2\pi/\omega_u$ (here $K_u=20$, $P_u=1.894$), which connects directly to the stable gain range in [[Routh-Hurwitz Criterion]]; the true-tangent tuning and the method 2 result are almost identical (12.5 vs 12), confirming that the two tables are two ways of measuring the same machine.
- ✅ Closes out the assumption in HW3 Q6: the $L$ / $L+\tau$ geometry in the lecture notes agrees with $t_1$ / $t_2$ in the problem figure, so the homework answer does not need to change.

## Related Topics

- Concepts: [[PID Control]] (canonical page newly created by this ingest, including both Z–N methods) · [[System Type]] (I term ⟹ type +1) · [[Routh-Hurwitz Criterion]] (analytical way to find $K_u,P_u$) · [[Transient Response Specifications]] / [[Second-Order System]]
- Looking back (added after the frequency-domain lectures finished on 2026-10-17): **the $K_u$ of method 2 is the [[Stability Margins|gain margin]]** — "raise $K$ until critical oscillation" is a physical operation here, and in [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin|L18]] it becomes a single reading on the [[Nyquist Stability Criterion|Nyquist]] plot (the curve passes exactly through $-1$). (Decay ratio 0.25 ⟺ $\zeta\approx0.21$ ⟺ $M_p\approx51\%$) · [[Block Diagram]] (the standard structure with the four blocks $F/C/G/H$)
- Not covered: PID realizability (pure differentiation needs a high-frequency pole, [CT] footnote 5), left for digital control in weeks 13–15. — ⬆️ **2026-10-05 backfill**: this item was covered in [[ECE451 L14 - Effects of Added Zeros and Poles, Lead and Lag Compensators|L14]], and it is precisely the origin of [[Lead-Lag Compensation]] (lead compensator = a realizable PD with a high-frequency pole added; lag ≈ PI).

## Related sources

- [[ECE451 L10 - Intro to Root Locus - Closed-Loop Pole Migration with K and Open-Loop Zero Attraction]] — **next lecture**: root locus; Example 2 there is the zero of this lecture's D term, and $K_u$ is the $K$ where the root locus crosses the imaginary axis.
- [[ECE451 L08 - System Type, Error Constants, and Regulation]] — **previous lecture**: the I term = the $w+1$ there; the missing-term counterexample on p.5 there is the motivation for the D term.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] — the $K_u,P_u$ of method 2 are that lecture's upper limit of the stable gain + the auxiliary equation.
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] — the conversion between decay ratio and overshoot uses the formulas from that lecture.
- [[QE Control Systems|QE Control Systems (2025)]] — the PI controller in Problem 1 is how this lecture's I term gets tested; the Z–N tuning tables have not appeared in three years of QEs.

> For details, see the original: [[lecture_09_pid_control_ziegler_nichols]] in the vault (includes page-by-page transcription, the closed-form step response and exact inflection point solution, the closed-loop simulation table for the three tunings, equation-by-equation tracing to [CT], HW3 Q6 reconciliation, free sanity checks, and six open questions).
