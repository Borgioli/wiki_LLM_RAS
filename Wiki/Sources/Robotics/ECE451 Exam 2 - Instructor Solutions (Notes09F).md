---
type: source
domains: [Robotics]
source_path: "[[Exam2 - Instructor Solutions (Notes09F)]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, Fall 2026 — Midterm 2 in-class solutions (Notes09F, week 9 Friday)
date: 2026-10-23
aliases: [ECE451 Exam 2 Instructor Solutions, ECE 451 Midterm 2 Solutions, Notes09F]
tags: [course, control-systems, exam, midterm, solutions, nyquist-plot, bode-plot, root-locus, lecture]
updated: 2026-11-01
---

## TL;DR

`Notes09F` is not a new lecture. It is Dr. Jin **going over the exam in class** on the Friday after Midterm 2 (Wednesday 10-21), in 6 handwritten pages, following the same convention as [[ECE451 Exam 1 - Instructor Solutions (Notes03F)|Notes03F]] for Exam 1. The notes contain **P2–P8, with P1 missing**: reading a [[Stability Margins|gain margin]] of $4.1522$ dB from a Nyquist plot · judging instability via $Z=N+P$ with $K$ · recovering $G=\frac{300s+72}{s+30}$ from an asymptotic [[Bode Plot|Bode]] plot · sinusoidal steady-state phase · inferring open-loop [[System Type|type]] 2 from the closed loop · [[Root Locus|root locus]] imaginary-axis crossing $\omega=4.3191$ · finding $\omega_n=12.4097$ for a given $\zeta=0.7071$. The raw note **independently recomputed all six solved problems, and all of them agree**; it also supplies P5, which he did not solve ($\phi=-109.54°$).

## Key Contributions / Claims

- **The question-writing profile matches Exam 1**: each problem asks for one number, with no plotting problems; **open-loop unstable plants appear three times** (P3 with $P=1$, P7, and P8 with negative coefficients in the denominator); **solving an equation by separating real and imaginary parts** appears twice (P7, P8) and is the single most heavily weighted technique on this exam.
- **Compared with the [[ECE451 Exam 2 - Review Outline (Notes09M)|review outline]]**: of its five blocks, PID/Z–N was not tested in P2–P8; sensitivity, breakaway points, departure/arrival angles, compensators, $M_r/\omega_r$/BW, and phase margin were not tested either (P1 unknown).
- ⚠️ **The figure and numbers in P4 are incompatible**: rising at $+20$ dB/dec from $(\omega=1,20\text{ dB})$ to the 40 dB plateau should end at $\omega=10$, but he wrote $q=30$ (which would put the plateau at 49.5 dB). The DC gain of $2.4$ that the problem asks for is independent of $q$ and is unaffected.
- ⚠️ **The pitfall in P5**: the real part of the denominator of $G(j10)$ is negative, so taking $\arctan$ directly gives an error of $180°$ — exactly a common way to lose points on [[Frequency Response|frequency response]] problems.
- In his first attempt at P8 he miscalculated $s_0^2$ ($(-\zeta+j\zeta)^2=-j$, not $-1$), then crossed out the whole section and redid it; he did not compute $K$, and the note adds $K=21.25$.
- The "9F" in the page header was added with a digital pen at 18:12 after class (4 blue `Ink` strokes); it is not a content annotation.

## Related Topics

- Concepts: [[Nyquist Stability Criterion]] · [[Stability Margins]] · [[Bode Plot]] · [[Frequency Response]] · [[System Type]] · [[Root Locus]]

## Related sources

- [[ECE451 Exam 2 - Review Outline (Notes09M)]] — the outline corresponding to this exam; its open item, "create a separate page after the exam", is closed by this card.
- [[ECE451 Exam 1 - Instructor Solutions (Notes03F)]] — the profile of the previous actual exam; this exam confirms its "three inferences about Exam 2".
- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] · [[ECE451 L19 - Nyquist Criterion Z = N + P]] — P2, P3.
- [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points]] · [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters]] — P7, P8.
- [[ECE451 L16 - Frequency Response - Sinusoid In, Same-Frequency Sinusoid Out]] · [[ECE451 L17 - Four Bode Building Blocks and Reading System Type at Low Frequency]] — P4, P5.

> For details, see the original: [[Exam2 - Instructor Solutions (Notes09F)]] in the vault (problem-by-problem transcription and recomputation, analysis of the P4 contradiction, and a table of outline hits).
