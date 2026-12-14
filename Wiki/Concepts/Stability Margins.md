---
type: concept
aliases:
  - Stability Margins
  - Gain Margin
  - Phase Margin
  - GM
  - PM
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - stability
  - frequency-domain
updated: 2026-11-01
sources: 6
---

**Stability Margins**: how far the closed-loop system still is from the critical point $-1$, measured along two directions.

- **Gain margin (GM)** $K_1$: at the frequency where the phase has already rotated to $-180°$, by what factor can the gain still be increased before reaching the critical condition. $1+K_1G(j\omega)=0\Rightarrow G(j\omega)=-\frac{1}{K_1}$ ⟹ $K_1=\dfrac{1}{|G(j\omega_{180})|}$; on a [[Nyquist Stability Criterion|Nyquist]] plot, when the negative-real-axis intersection is $P$, $K_1=-\frac1P$; on a [[Bode Plot|Bode]] plot, $K_1\big|_{dB}=-|G(j\omega_{180})|_{dB}$.
- **Phase margin (PM)** $A$: at the **crossover frequency** $\omega_c$, where the magnitude already equals 1 (0 dB), how many more degrees can the phase lag. $A=180°+\angle G(j\omega_c)$.

The two are **measured at different frequencies**; they do not share the same $\omega$.

## Why it matters / motivation

- **What problem it solves**: stability is binary, and margins make it **continuous**. A model always has errors (unmodeled high-frequency dynamics, time delay, parameter drift), and margins answer "how large can these errors be while the system remains stable"; they are also tied to damping (rule of thumb: $\zeta\approx\text{PM}/100$), so they are **performance** metrics as well, not only safety metrics.
- **What would happen if it disappeared** (counterfactual): design would degrade to "ship it if the calculation says it is stable", with no quantitative defense against model error; the practice in the second [[PID Control|Ziegler–Nichols]] method of "raising $K$ to sustained critical oscillation and then backing off" would also lose its explanation, since that $K_u$ **is the gain margin**.

## Prerequisites

- [[Frequency Response]] → [[Bode Plot]] → [[Nyquist Stability Criterion]] → (this concept)

The order cannot be reversed, and **the criterion must come before the margins**: the naive reading of margins ("safe as long as the curve does not encircle $-1$") **holds only when $P=0$ (open-loop stable)**. An open-loop unstable plant, by contrast, **must** encircle $-1$ a certain number of times to be stable, and looking at the margins alone then gives the opposite conclusion. Only with $Z=N+P$ in hand do you know under what premise the margins are usable.

## Variants / lineage

- **Vector margin / sensitivity peak** $\frac{1}{\max|S|}$: the **shortest distance** from the curve to $-1$, a single number that covers both the gain and phase directions, and is harder than GM/PM to fool in the case where "both margins are large but the curve grazes past $-1$".
- **Delay margin**: PM divided by the crossover frequency, $\tau_{\max}=\frac{A\cdot\pi/180}{\omega_c}$, which converts phase margin into "how many seconds of delay can still be tolerated".
- **Conditionally stable systems**: a gain that is **too small** actually causes instability (the worked example in this course is such a case), and the "gain margin" must then report both the upper and lower bounds.

## vs.

- Difference from [[Nyquist Stability Criterion]]: the criterion gives a binary conclusion ($Z=0$ or not), while margins give a distance. **The criterion is the premise of the margins** (see "Prerequisites").
- Difference from [[Root Locus]]: the critical $K$ on the root locus (where it crosses the imaginary axis) **is** the gain margin, just read off a different plot.
- Difference from [[Transient Response Specifications]]: margins are frequency-domain robustness metrics, while overshoot/settling time are time-domain performance metrics; the two are approximately linked through $\zeta$, but they are not the same quantity.

## Related

- [[Nyquist Stability Criterion]] · [[Bode Plot]] · [[Frequency Response]] · [[Root Locus]] · [[PID Control]] · [[Sensitivity Function]] · [[BIBO Stability]] · [[Second-Order System]]

## Appears in

- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] -- **the primary source for this concept**: definitions of the two margins and how to read them on three plots (rlocus / bode / nyquist), ⭐ recognizing them as **three faces of the same critical $K$**. Numerical examples: intersection $-3\Rightarrow K_1=\frac13$ (already past the limit), $-0.2\Rightarrow K_1=5$. ⚠️ The lecture notes assume $P=0$ by default without stating it.
- [[ECE451 L19 - Nyquist Criterion Z = N + P]] -- supplies that premise: in the worked example $P=2$, and the naive margin reading would give the reverse verdict.
- [[ECE451 L20 - Drawing Nyquist Plots - Bode Translation and Imaginary-Axis Pole Detours]] -- the intersection $-0.5$ in Example 1 ⟹ $K_1=2$, ✅ a three-way match with the closed-loop critical gain and the critical frequency $\sqrt{33}$.
- [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] -- the $K_u$ of the second Z–N method is the gain margin: there it is a physical operation, here it is a reading off a plot.
- [[ECE451 Exam 2 - Review Outline (Notes09M)]] -- the Exam 2 outline writes the gain margin as $G_m=-P$ ($P$ = the dB magnitude at $\pm180°$) ⟹ **it can be negative**; for an open-loop unstable system, a negative value indicates the remaining room for turning the gain down, so write the minus sign as is on the exam.
- [[ECE451 Exam 2 - Instructor Solutions (Notes09F)]] -- Midterm 2 P2: $K\cdot a=-1$, $a=-0.62$ ⟹ $K_{dB}=20\log_{10}\frac1{0.62}=4.1522$ (enter in dB).

## Next

- [[Sensitivity Function]] -- why it is worth continuing: the peak of $S=\frac{1}{1+L}$ is a more reliable single margin metric than GM/PM, and it connects robustness back to the lecture on [[ECE451 L07 - Sensitivity, Tracking, and System Type|sensitivity]].
