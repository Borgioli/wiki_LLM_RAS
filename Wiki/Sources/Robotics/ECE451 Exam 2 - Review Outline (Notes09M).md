---
type: source
domains: [Robotics]
source_path: "[[Exam2 - Review Outline (Notes09M)]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Midterm 2 review outline (Notes09M, Monday of week 9)
date: 2026-10-19
aliases: [ECE451 Exam 2 Review Outline, ECE 451 Midterm 2 Review Outline, Notes09M]
tags: [course, control-systems, exam, midterm, review, root-locus, bode-plot, nyquist-plot, lecture]
updated: 2026-11-01
---

## TL;DR

`Notes09M` is not a new lecture; it is the **Midterm 2 review outline** that Dr. Jin gave on Monday of week 9 (2026-10-19) (4 handwritten pages, **not a single worked example**): the exam is on Wednesday 10-21, **8 problems, "Open"**, covering "After Midterm 1 till now" = `Notes04M`…`Notes08F` = L07–L20. Five blocks: ① the four control objectives (stability / [[Sensitivity Function|sensitivity]] / tracking type and $e_{ss}$ / regulation type and $y_{ss}$) ② [[PID Control|PID]] + Ziegler–Nichols ③ [[Root Locus|root locus]] (table of properties, imaginary-axis crossings and breakaway points, choosing $K$ to meet requirements, multiple parameters) ④ [[Bode Plot|Bode]] (drawing asymptotes, recovering $G$ from the plot, $M_r/\omega_r/BW$, gain margin) ⑤ [[Nyquist Stability Criterion|Nyquist]] (open-loop and closed-loop $M_r$, $Z=N+P$ with $K$, GM/PM). **The five blocks correspond one-to-one to HW3–HW7**, and the raw note pins each outline item to the section of the per-lecture notes and to the homework problem number.

## Key Contributions / Claims

- **The format is the same as Exam 1** (8 problems, material from the last exam to now) ⟹ the [[ECE451 Exam 1 - Instructor Solutions (Notes03F)|Exam 1 profile]] (each problem computes one number, the numbers are clean, questions may be asked in reverse) is currently the best predictor for Exam 2.
- **Three places in the outline need to be filled in yourself**: ① $e_{ss}=\frac1K$ / $\frac1{1+K}$ omits the premise "input order $n=$ type $k$" ([[System Type]]); ② the Nyquist item says "$M_r,\omega_r$ of $\frac1{1+G}$" while the side note "nyquist(G) grid on" draws the M-circles $|\frac{G}{1+G}|$ — **the numerator $G$ was most likely left out**; ③ **BW was never covered in the lecture notes** (it only appears in HW6 Q2), so the note adds the second-order closed form and verifies it numerically ($\zeta=0.3/0.5/0.707$ give $1.4537/1.272/1.0\,\omega_n$ respectively).
- The gain margin he boxed is $G_m=-P$ ($P$ = the dB magnitude at $\pm180°$) ⟹ **it can be negative**; when the open loop is unstable (HW6 Q6 is exactly $P=2$) it indicates the margin by which the gain can still be turned down ([[Stability Margins]]).
- The criterion with $K$: $1+KG=0\Leftrightarrow G=-\frac1K$, **count the encirclements of $-\frac1K$**; "upper half-circle to the right = (+)" in his diagram is consistent with clockwise being positive as inferred in L19.
- The outline **does not list** the compensators of L14 (entirely qualitative, never tested in homework) ⟹ the risk is lowered but not zero.

## Topics Covered

- Concepts: [[System Type]] · [[Sensitivity Function]] · [[PID Control]] · [[Root Locus]] · [[Bode Plot]] · [[Frequency Response]] · [[Nyquist Stability Criterion]] · [[Stability Margins]]

## Related sources

- [[ECE451 Exam 2 - Instructor Solutions (Notes09F)]] — the in-class solutions for the exam this outline corresponds to; hit check: of the five blocks, PID/Z–N was not tested in P2–P8, while the other four blocks all had problems.
- [[ECE451 Exam 1 - Instructor Solutions (Notes03F)]] — the profile of the actual problems on the previous exam and the "three inferences for Exam 2"; this outline confirms the inferences about the number of problems and the scope.
- [[ECE451 L07 - Sensitivity, Tracking, and System Type]] · [[ECE451 L08 - System Type, Error Constants, and Regulation]] · [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] — outline blocks 1–2.
- [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points]] · [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters]] — the rules and design for block 3.
- [[ECE451 L17 - Four Bode Building Blocks and Reading System Type at Low Frequency]] · [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] · [[ECE451 L19 - Nyquist Criterion Z = N + P]] · [[ECE451 L20 - Drawing Nyquist Plots - Bode Translation and Imaginary-Axis Pole Detours]] — blocks 4–5.

> For details see the original: [[Exam2 - Review Outline (Notes09M)]] in the vault (page-by-page transcription, a cross-reference table of outline → note sections → homework problem numbers, three pitfalls, a 16-item pre-exam self-check).
