---
type: concept
aliases:
  - Bode Plot
  - Bode Diagram
  - Corner Frequency
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - frequency-domain
updated: 2026-11-01
sources: 6
---

**Bode Plot**: draw the [[Frequency Response|frequency response]] as two graphs -- magnitude $|G(j\omega)|_{dB}=20\log_{10}|G(j\omega)|$ versus $\log\omega$, and phase $\angle G(j\omega)$ versus $\log\omega$. The two logarithms **turn multiplication and division into addition and subtraction**, so any rational transfer function can be decomposed into a **superposition** of a few standard building blocks and sketched by hand with straight-line segments.

Four building blocks: $\frac sp+1$ ($+20$ dB/dec, $45°$@$\omega=p$) · $\frac{1}{\frac sp+1}$ (mirror image) · $s^k$ (slope $20k$, passes through $(\omega{=}1,\,0\,\text{dB})$, phase constant at $90k°$) · second-order $\frac{\omega_n^2}{s^2+2\zeta\omega_ns+\omega_n^2}$ ($-40$ dB/dec, corner at $\omega_n$).

## Why it matters / Motivation

- **What problem it solves**: in the era without computers, it made frequency-domain design **doable with a pencil**. The maximum error of the straight-line approximation is only 3 dB (at a first-order corner), yet it shows bandwidth, slope, [[System Type|system type]] and [[Stability Margins|margins]] at a glance. It remains the default language of frequency-domain design today: the effect of a compensator appears directly as "raising or lowering the curve over a certain frequency range".
- **What would happen if it disappeared** (counterfactual): the only frequency-domain information left would be the single curve of the [[Nyquist Stability Criterion|Nyquist]] plot -- which can determine stability but does not reveal "in which frequency band the problem lies", leaving compensator design with no starting point; and the route of **reading system type and error constants directly from measured frequency-sweep data** (the low-frequency asymptote method) would no longer exist.

## Prerequisites

- [[Laplace Transform]] → [[Frequency Response]] → (this concept)

The order cannot be reversed: a Bode plot is merely one layout of $G(j\omega)$. Without first understanding that "the physical meanings of $|G|$ and $\angle G$ are gain and phase shift, respectively", the straight-line segments are just meaningless lines -- which is also why the first question when reading a plot is always "is this the open-loop or the closed-loop $G$".

## Variants / Lineage

- **Asymptotic (straight-line) Bode plot vs exact curve**: use the former for hand sketching, and correct at the corners by 3 dB (first order) or $\frac{1}{2\zeta}$ (second order).
- **Non-minimum phase**: an RHP zero has the same magnitude as an LHP zero but drops the phase by an extra $180°$ ⟹ **they cannot be distinguished from the magnitude plot alone**, which is an inherent blind spot of the Bode plot (the Bode gain-phase relationship holds only for minimum-phase systems, [CT] §6.5).
- **Nichols chart**: plots magnitude against phase (with $\omega$ as a parameter), lying between Bode and Nyquist.

## vs.

- Difference from the [[Nyquist Stability Criterion|Nyquist plot]]: **two layouts of the same information**. Bode keeps $\omega$ as the horizontal axis (convenient for reading a particular frequency, for hand sketching and for superposition), while Nyquist hides $\omega$ as a parameter in exchange for the ability to **count encirclements**. Use the latter to determine stability, and the former for design and diagnosis.
- Difference from [[Root Locus]]: the coordinates of the root locus are those of the $s$ plane, with $K$ as the parameter; the horizontal axis of a Bode plot is frequency, and $K$ merely shifts the entire magnitude curve up or down (the phase does not move). **"Larger $K$ = the magnitude curve shifts up as a whole" is the most frequently used intuitive bridge between the two plots.**

## Related

- [[Frequency Response]] · [[Nyquist Stability Criterion]] · [[Stability Margins]] · [[System Type]] · [[Second-Order System]] · [[Transient Response Specifications]] · [[Root Locus]] · [[PID Control]]

## Appears in

- [[ECE451 L17 - Four Bode Building Blocks and Reading System Type at Low Frequency]] -- **the primary source for this concept**: magnitude/phase/corner frequency of the four building blocks, the decomposition rule (dB and angles can be added and subtracted), and **reading the [[System Type|type]] and error constants from the low-frequency range** (slope $-20k$ ⟹ type $k$; extrapolating the low-frequency asymptote to $\omega=1$ gives $K_{dB}$ ⟹ $e_{ss}$). ⚠️ The formula in the lecture notes is missing the factor of 20; ⚠️ the $\frac{1}{2\zeta}$ he labels is the value at $\omega_n$, not the true resonant peak.
- [[ECE451 L20 - Drawing Nyquist Plots - Bode Translation and Imaginary-Axis Pole Detours]] -- the **only complete worked example** of the four building blocks: rewrite $\frac{s+12}{s^2-2s+9}$ as $\frac43\cdot\frac{s/12+1}{(s/3)^2-2(1/3)(s/3)+1}$, read off the key frequencies, and then translate them into a Nyquist curve.
- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] -- on a Bode plot, the two margins are simply two vertical lines (read the magnitude at $-180°$, and the phase at 0 dB).
- [[ECE451 Exam 2 - Instructor Solutions (Notes09F)]] -- Midterm 2 P4 recovers $G=K\frac{s/p+1}{s/q+1}$ from an asymptotic magnitude plot; ⚠️ the $q=30$ in the lecture notes is incompatible with the 40 dB plateau in the figure (it should be 10), but the DC gain of 2.4 asked for is unaffected.
- [[QE Control Systems - Syllabus]] -- official Qualifying Exam syllabus for Control Systems: frequency-domain methods (not tested in the past three years' actual exams)

## Next

- [[Stability Margins]] -- why it is worth continuing: once you can draw the plot, its first real use is to measure on it "how much more gain can be applied, and how much more lag can be tolerated".
