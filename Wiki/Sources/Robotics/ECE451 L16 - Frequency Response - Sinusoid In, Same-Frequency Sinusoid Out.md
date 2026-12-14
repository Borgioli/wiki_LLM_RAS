---
type: source
domains: [Robotics]
source_path: "[[lecture_16_frequency_response_magnitude_phase]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 16 (Notes07M)
date: 2026-10-05
aliases: [ECE451 Lecture 16, ECE 451 Lecture 16, Notes07M]
tags: [course, control-systems, frequency-response, steady-state, lecture]
updated: 2026-10-17
---

## TL;DR

ECE 451 Lecture 16 (Monday of week 7, 4 handwritten pages). **Opening of [CT] Ch6, the third way of looking at a system in this course** — [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range|L05]] looked at where the poles are, L10–L15 looked at where the poles go as $K$ varies, and from this lecture on we look at **what the system does to each frequency**. The whole class proves just one thing: feed $e^{j\omega t}$ into $G$, and in the partial fraction expansion of $Y=G\cdot\frac{1}{s-j\omega}$, the group of terms from the system poles is the transient, while **the residue at the input pole is exactly $G(j\omega)$**; when the system is stable only that term remains ⟹ taking the real part gives $\cos\omega t\to|G(j\omega)|\cos(\omega t+\angle G)$. It defines the [[Frequency Response|frequency response]], magnitude response, and phase response.

## Key Contributions / Claims

- **"The frequency is unchanged" is a conclusion, not an assumption**: it comes from the input pole $\frac{1}{s-j\omega}$ remaining as it is in the partial fraction expansion, while the system poles are all transient. **An LTI system merely multiplies a complex exponential by a number.**
- **$A=G(j\omega)$ comes out in one step**: by the cover-up method, the other term $P(s)(s-j\omega)\big|_{s=j\omega}=0$, because $P$ has no pole at $j\omega$ (his page just writes a "0"; the note supplies the reason).
- ✅ **This time he wrote out the premise**: "If $G(s)$ is stable: $p_i$ have negative real part". ⚠️ Compare with [[ECE451 L07 - Sensitivity, Tracking, and System Type|L07]] — when that lecture used the final value theorem, **the premise was not mentioned at all**, which is a known gap in this course's lecture notes. Same person, same kind of steady-state argument, and **this time he wrote it**, which shows that he knows the premise and just does not always write it.
- **Two points added by the note**: ① if $j\omega$ **happens to be a pole of $G$**, the formula above fails (double pole ⟹ $t\cos\omega t$ ⟹ resonance), which is exactly why Example 2 of [[ECE451 L20 - Drawing Nyquist Plots - Bode Translation and Imaginary-Axis Pole Detours|L20]] must detour around $\pm3j$; ② real coefficients ⟹ $G(-j\omega)=\overline{G(j\omega)}$, and **the lower half of the Nyquist plot is filled in by this mirror image**.
- **$|G|$ and $\angle G$ are just the magnitude condition and angle condition of the [[Root Locus|root locus]]**, except that $s$ is pinned to run along the imaginary axis — the same $G$, viewed along a different path.

## Related

- Concepts: [[Frequency Response]] (where this concept is defined) · [[Linear Time-Invariant System]] (the basis for "same frequency") · [[Laplace Transform]] (partial fractions and residues) · [[BIBO Stability]] (the premise for a steady state to exist)
- Not covered: dB and logarithmic coordinates (in the missing `Notes07W`) · resonance · the meaning of negative frequencies.

## Related sources

- [[ECE451 L17 - Four Bode Building Blocks and Reading System Type at Low Frequency]] — **the next set of lecture notes**: puts the two plots from this lecture on logarithmic coordinates and breaks them into superposable building blocks. ⚠️ The `Notes07W` (10-07) in between is missing.
- [[ECE451 L18 - Nyquist Plots, Gain Margin, and Phase Margin]] — the same $G(j\omega)$ redrawn as a locus in the complex plane.
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] — time-domain specs and frequency-domain specs are two readings of the same set of poles.
- [[QE Control Systems|QE Control Systems (2024–2026)]] — the minimum bar for Category A frequency-domain questions.

> For details see the original: [[lecture_16_frequency_response_magnitude_phase]] in the vault (page-by-page transcription, supplementary proof of the residue step, the resonance exception, conjugate symmetry, four free sanity checks).
