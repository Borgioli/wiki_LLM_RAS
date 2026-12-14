---
type: source
domains: [Robotics]
source_path: "[[lecture_07_sensitivity_tracking_steady_state_error]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 07 (Notes04M)
date: 2026-09-14
aliases: [ECE451 Lecture 07, Notes04M]
tags: [course, control-systems, sensitivity, tracking, steady-state-error, system-type, final-value-theorem, lecture]
updated: 2026-09-19
---

## TL;DR

ECE 451 Lecture 7 (Monday of week 4, the first lecture on [CT] Ch4). The first six lectures all asked "what does the system itself look like"; this lecture is the first to put **the inputs and the requirements** on the table: does it still work when the parameters drift ([[Sensitivity Function|sensitivity]]), can it follow the command and how far off is it (tracking and steady-state error), and the [[System Type|system type]] defined from this. **One definition + two unrelated worked examples** ($S_B^G$ for $G=\frac{B}{s^2+As+B}$; $e_{ss}$ for $G=\frac{10}{s^2+2s+10}$ swept over four inputs, giving $0,\frac15,\infty,\infty$ ⟹ type 1). Traced to [CT] §4.1.4 + §4.2.1 (book pp. 186–192).

## Key contributions / claims

- ✅ **The two halves are the same function**: $S_B^G=1-G=\frac1{1+L}=S(s)$ (not written in the original; verified as an identity with sympy in the note). Parameter sensitivity looks at $s=j\omega$ and tracking error looks at $s\to0$, but both read the same curve — this is why [CT] calls it the sensitivity function and why $S+T=1$.
- ✅ **All results in the original match on recomputation**; $e_{ss}=1/5$ was additionally checked independently with the time-domain closed form ($x-y\to0.200000$) and cross-validated against the $1/K_v$ route in [CT].
- ✅ **Feedback does not come for free**: $|S(j\omega)|>1\iff\omega>\omega_n/\sqrt2$, **independent of damping** (an exact conclusion); a table of $M_s=\max|S|$ versus $\zeta$ has been computed, and $M_s$ is the reciprocal of the distance from the Nyquist plot to the $-1$ point.
- ✅ **The ramp error of the second-order prototype is $e_{ss}=2\zeta/\omega_n=b/c$** (denominator $s^2+bs+c$), which welds this lecture to [[Second-Order System]] and exposes the design tension in which $e_{ss}$ / $M_p$ / $t_s$ pull against each other (table sweeping $\zeta$ with $e_{ss}=0.2$ fixed).
- ⚠️ **The handout never mentions the preconditions of the final value theorem**; the third-order denominator on p.5 that was crossed out and rewritten is exactly a case where the precondition is violated (two sign changes in the Routh array, confirmed by root finding in the note) — he expressed "check stability first" through action rather than words.
- ⚠️ **The definition of type is operational** (read backwards from the $e_{ss}$ table), and is not the same statement as "the number of open-loop poles at the origin" in [CT] / [[QE Control Systems|QE]]; §6.2 of the note builds the bridge ([[ECE451 L08 - System Type, Error Constants, and Regulation|the next lecture]] turns this bridge into main-text material).
- ⚠️ His sensitivity notation $S_T^G$ has **superscript and subscript reversed** relative to [CT]'s $S_G^T$ (same structure, letters swapped), so copying from the book will cross them up.

## Involves

- Concepts: [[Sensitivity Function]] (canonical page newly created by this ingest) · [[System Type]] (canonical page newly created by this ingest; this lecture gives the operational definition) · [[Second-Order System]] (the $e_{ss}=2\zeta/\omega_n$ interface) · [[Transient Response Specifications]] (the three specifications that pull against $e_{ss}$) · [[BIBO Stability]] / [[Routh-Hurwitz Criterion]] (the gate that precedes the final value theorem) · [[Block Diagram]] (the closed loop $y/x$ must be reduced first before it can go into the formula) · [[Laplace Transform]] (final value theorem)
- All worked examples use unity feedback; with non-unity feedback the $1-G$ bridge breaks down (note §4.4).

## Related sources

- [[ECE451 L08 - System Type, Error Constants, and Regulation]] —— **the next lecture**: replaces this lecture's operational type with a structural definition (count the poles at the origin, error constants $K$), then carries it over to disturbances.
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] —— two kinds of specifications for the same set of poles: there the question is about the transient, here about the steady state; the interface is $e_{ss}=2\zeta/\omega_n$.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] —— the gate preceding this lecture; the Routh table crossed out on p.5 is that lecture's algorithm reused as is.
- [[QE Control Systems|QE Control Systems (2025)]] —— the whole of Problem 1 (PI control of a robot arm) is this lecture: count the poles of $L$ at the origin to determine Type 2, solve back for $K_I$ from $K_a$, and find the $e_{ss}$ due to the disturbance. ⚠️ QE uses [CT] notation ($K_p/K_v/K_a$, Type $n$), not his $\lim sX(1-G)$.

> For details see the original: [[lecture_07_sensitivity_tracking_steady_state_error]] in the vault (includes page-by-page transcription, symbolic differentiation for sensitivity, the $M_s$ frequency-sweep table, the time-domain check of $e_{ss}$, formula-by-formula tracing to [CT], free checks, and seven open questions).
