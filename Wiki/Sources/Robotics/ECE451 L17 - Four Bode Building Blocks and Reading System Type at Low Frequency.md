---
type: source
domains: [Robotics]
source_path: "[[lecture_17_bode_plots_building_blocks_type_from_slope]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 17 (Notes07F)
date: 2026-10-09
aliases: [ECE451 Lecture 17, Notes07F]
tags: [course, control-systems, bode-plot, corner-frequency, system-type, error-constant, lecture]
updated: 2026-10-17
---

## TL;DR

ECE 451 Lecture 17 (week 7 Friday, 6 handwritten pages). The entire reason a [[Bode Plot]] can be drawn by hand is that **multiplication becomes addition** ($|G|_{dB}$ and $\angle G$ can be added and subtracted), so you only need to know four building blocks: ① $\frac sp+1$ (+20 dB/dec, $45°$@$\omega=p$, 3.01 dB deviation at the corner) ② $\frac{1}{\frac sp+1}$ (mirror image) ③ $s^k$ (slope $20k$, passes through $(1,0\,\text{dB})$, constant phase $90k°$) ④ second order ($-40$ dB/dec, corner at $\omega_n$, $|2\zeta|_{dB}$). ⭐ **The last page welds the frequency domain to the first half of the semester**: low-frequency slope $-20k$ ⟹ [[System Type|type]] $k$, and extrapolating the low-frequency asymptote to $\omega=1$ gives $K_{dB}$ ⟹ $e_{ss}$.

## Key contributions / claims

- **The corner frequency is one point that encodes three things**: the two asymptotes intersect here · the true value deviates from the asymptote by 3.01 dB · the phase is halfway through its change ($\pm45°$).
- ⭐ **Low-frequency band = steady-state error**: $K=s^kG(s)\big|_{s=0}$, $K_{dB}=\lim_{\omega\to0}\big(20k\log_{10}\omega+|G(j\omega)|_{dB}\big)$ ⟹ $e_{ss}=\frac1K$ ($k>0$) or $\frac{1}{1+K}$ ($k=0$), with the same $k$ and the same $K$ as in the definitions of [[ECE451 L08 - System Type, Error Constants, and Regulation|L08]]. **Even with only a Bode plot (no expression for $G$), the type and $e_{ss}$ can still be read off** —— this is a practical advantage of the frequency domain over the $s$-domain.
- ⚠️ **His $k\log_{10}\omega$ is missing a factor of 20** (it should be on the same scale as building block ③). This is the second dimensional/coefficient slip in the course notes (the previous one was $\frac{1}{T_D}s$ in [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning|L09]]).
- ⚠️ **$\frac{1}{2\zeta}$ is not the resonant peak**: it is the **exact value at** $\omega=\omega_n$; the true peak $M_r=\frac{1}{2\zeta\sqrt{1-\zeta^2}}$ occurs at $\omega_r=\omega_n\sqrt{1-2\zeta^2}$. The note gives five comparison cases: at $\zeta=0.1$ the difference is 0.04 dB (negligible), **at $\zeta=0.3$ the difference is 0.41 dB, and for $\zeta\ge0.707$ there is no peak at all**.
- **Phase is harder to draw than magnitude**: his page uses both $\pm180°$ and "0 or $360°$", which exposes the issue of **atan branch selection** —— the same kind of problem as the quadrant trap in [[ECE451 L13 - Breakaway Point Correction, Departure and Arrival Angles by Hand|L13]]. Within a single plot the branch must be chosen continuously, otherwise the Nyquist encirclement count will be wrong.

## Coverage

- Concepts: [[Bode Plot]] (primary source for this concept) · [[Frequency Response]] · [[System Type]] (low-frequency reading) · [[Second-Order System]] ($\zeta$ and the resonant peak)
- Not covered: the definition of dB itself (it is in the missing `Notes07W`) · non-minimum phase (RHP zeros) · comparison of the family of $\zeta$ curves.

## Related sources

- [[ECE451 L16 - Frequency Response - Sinusoid In, Same-Frequency Sinusoid Out]] —— the previous set of lecture notes, which gives the definition; this lecture gives the drawing method.
- [[ECE451 L20 - Drawing Nyquist Plots - Bode Translation and Imaginary-Axis Pole Detours]] —— **the only complete worked example of this lecture's four building blocks** is there (conversion to standard form + table of key frequencies).
- [[ECE451 L08 - System Type, Error Constants, and Regulation]] —— the half page at the end is the hard interface between the two lectures.
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] —— $\zeta$ shows up as overshoot in the time domain and as a resonant peak in the frequency domain.

> For details see the original: [[lecture_17_bode_plots_building_blocks_type_from_slope]] in the vault (page-by-page transcription, numerical tables for the four building blocks, five comparison cases for $M_r$, supplementary derivation of the low-frequency reading method, six free sanity checks).
