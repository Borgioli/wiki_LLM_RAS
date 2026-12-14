---
type: source
domains: [Robotics]
source_path: "[[Exam1 - Instructor Solutions (Notes03F)]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Midterm 1 in-class solutions (Notes03F, week 3 Friday)
date: 2026-09-11
aliases: [ECE451 Exam 1 Solutions, ECE 451 Midterm 1 Solutions, Notes03F]
tags: [course, control-systems, exam, midterm, routh, partial-fractions, signal-flow-graph, lecture]
updated: 2026-09-28
---

## TL;DR

`Notes03F` is not a new lecture, but rather Dr. Jin **working through the solutions to all 8 questions of Midterm 1 in class** on Friday of week 3 (2026-09-11) (8 handwritten pages, first line "Solve the midterm 1"). The value of this card lies not in the answers but in its **profile of the question-writing machine**: all eight questions are "compute a number", with no plotting, no derivations and no word problems; [[Routh-Hurwitz Criterion|Routh]] and the [[Second-Order System|second-order prototype]] each account for 2/8; there is one **reverse problem** (given a transfer function, solve backward for a branch gain of the [[Signal Flow Graph|signal flow graph]]). It also settles the question of "whether week 3 covered new material", which had been hanging for a month — **it did not; week 3 = review + exam**, so the upper bound on the date of Exam 1 is 09-11.

## Key contributions / claims

- **Answers to the eight questions** (all agree with independent recomputation): ① closed loop $\frac{KA}{s^2+Bs+KA}=\frac{21}{s^2+3s+21}$; ② Routh table entry $H=\frac{985}{19}=51.842$ (2 sign changes in the first column ⟹ 2 RHP poles); ③ stability region $K>\frac{87}{8}=10.875$ (at the boundary $\omega=3$); ④ branch solved backward from the SFG $A=-13$; ⑤ $s^4+6s^3+13s^2+24s+36=(s+3)^2(s^2+4)$ ⟹ **marginally stable** (simple roots on the imaginary axis, not repeated roots); ⑥ $t_p=\frac{\pi}{\sqrt{27}}=0.6046$ s; ⑦ $b=4$ read from the characteristic roots; ⑧ partial fractions with initial conditions + exponential input, $B=-9.5$ ($A+B+C=y(0)=1$ is the strongest self-check).
- ⭐ **What was not tested is more informative than what was**: **not a single question on the [[z-Transform|z-transform]] / difference equations** (the syllabus places [DT] Ch4 in weeks 1–3); **not a single question on the three standard exam topics of repeated poles, residues at complex poles, or improper fractions** either — the partial fractions in all eight questions involve only distinct real poles. ⟹ The dedicated practice done earlier for these three areas **has so far not been validated by any real exam question**; the blind spot has merely been pushed to the Final; the z-transform is left for weeks 13–15 and [[QE Control Systems|QE Category B]]. State space (which he covered in the very first lecture) is left for Exam 3.
- **Clean numbers** are a consistent habit of his: $-13$ / $51.842$ / $10.875$ / $-9.5$ / $0.6046$, either small integers or expressible as fractions ($\frac{985}{19}$, $\frac{87}{8}$, $\frac{\pi}{\sqrt{27}}$). **If you get a weird-looking number, it is most likely wrong.**
- **The same question has multiple sets of randomized values** (a margin note on P4 with a different set of Mason $\Delta$ values is corroborating evidence), consistent with the homework question-generation script ⟹ memorizing answers is useless.
- ⚠️ **The exam paper itself is missing**: the question statements are inferred backward from the solutions, and which coefficient each question asked for can only be read from "what he circled"; the score and the points lost are unknown, and the post-exam corrections are still owed.

## Coverage

- Concepts: [[Routh-Hurwitz Criterion]] (2/8) · [[Second-Order System]] (2/8) · [[Signal Flow Graph]] (reverse problem) · [[Laplace Transform]] (solving with initial conditions + partial fractions) · [[BIBO Stability]] (interpreting marginal stability) · [[Transient Response Specifications]] ($t_p$)
- Did not appear: [[z-Transform]] · state space · linearity/nonlinearity determination · physical modeling.

## Related sources

- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] — all the tools for P2/P3/P5; P5's "simple roots on the imaginary axis = marginally stable, repeated roots = divergent" is precisely the core distinction of that lecture.
- [[ECE451 L04 - Block Diagrams, Signal Flow Graphs, and Mason's Gain Formula]] — P4 is its **reverse** form of question (that lecture and the homework both practiced the forward direction).
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] — $\omega_n,\zeta,t_p$ for P1/P6.
- [[ECE451 L02 - Laplace Transform, Partial Fractions, and Transfer Functions]] · [[ECE451 L03 - Solving Difference Equations with the z-Transform and Initial Conditions]] — P7/P8 come from the former; the content of the latter **was not tested**.

> For details see the original: [[Exam1 - Instructor Solutions (Notes03F)]] in the vault (question-by-question transcription of all eight questions, an independent check for each, mapping of question types back to the existing review outline, §10 "What was and was not tested" and three inferences for Exam 2).
