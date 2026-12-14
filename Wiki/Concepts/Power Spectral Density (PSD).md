---
type: concept
aliases:
  - Power Spectral Density
  - Power Spectrum
  - PSD
  - Autocorrelation
  - Wiener-Khinchin Theorem
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - signal-processing
  - stochastic
updated: 2026-08-16
sources: 2
---

**Power Spectral Density (PSD)**: the distribution of a wide-sense stationary random process's power over frequency. By the **Wiener–Khinchin theorem**, it is the Fourier transform of the autocorrelation sequence:

$$R(\omega)=\sum_k r[k]e^{-j\omega k},\qquad r[k]=E\{x[n]x[n-k]\}$$

For a **real** wide-sense stationary signal, $r[k]$ is real and even, so $R(\omega)$ is **real, even, and non-negative**. These three properties look trivial, but they are the entire basis of many conclusions.

## Why It Matters / Motivation

- **What problem it solves**: random signals have no Fourier transform (they are not square-integrable, and sample paths are not repeatable). The PSD provides a **deterministic** object describing their frequency content, which allows filter design ([[Wiener Filter]]), [[System Identification]], and noise analysis to be carried out in the frequency domain.
- **What would happen if it disappeared** (counterfactual): we could not define "white noise", "band-limited noise", or "$1/f$ noise", could not state the optimal filtering problem, and could not explain why white noise is the best identification excitation. **The single Wiener–Khinchin duality carries a great deal of reasoning**: a narrow spectrum $\iff$ a wide autocorrelation, and vice versa. From this one can conclude, without looking at any plot, that "the autocorrelation of two sinusoids never decays" and "the autocorrelation of white noise is a delta".

## Prerequisites

- [[Discrete Fourier Transform (DFT)]] → (this concept)

The order cannot be reversed: in practice the PSD is always **estimated**, and the estimators (periodogram, Welch) are themselves applications of the DFT. Without first understanding the DFT and windowing, one cannot understand why the raw periodogram is an **inconsistent** estimator (its variance does not decrease as the data grow) or why segment averaging is necessary.

## Variants / Lineage

- **Periodogram**: $\frac1N|X[k]|^2$. The most direct but **inconsistent** — the variance stays constant and does not decay.
- **Welch's method**: segment, window, and average, trading resolution for variance. The three spectrum plots in the qualifying exam were estimated this way, and the small visible ripples are exactly the residual variance.
- **Parametric methods (AR / MUSIC / ESPRIT)**: assume a model structure and can break the Fourier resolution limit, at the cost of model mismatch risk.
- **Cross-spectrum $S_{xy}$ and coherence function**: system identification uses $\widehat H=S_{xy}/S_{xx}$, and coherence measures how trustworthy the linear relationship is.

## vs.

- Difference from the **energy spectrum**: the PSD is for **power** signals (infinite energy, finite average power, e.g. stationary noise); the energy spectral density $|X(\omega)|^2$ is for **energy** signals (finite energy, e.g. transient pulses).
- Difference from **autocorrelation**: **two representations of the same information** (a Wiener–Khinchin pair). Their widths are reciprocally related — this lets many matching questions be solved by making one judgment and then deducing the other half in reverse.
- Relationship to [[Aliasing]]: $M$-fold decimation raises the noise floor by $10\log_{10}M$ dB, which is exactly the result of adding the power of the folded spectral segments.

## Related

- [[Wiener Filter]] · [[Discrete Fourier Transform (DFT)]] · [[System Identification]] · [[Aliasing]] · [[Kalman Filter]]

## Appears in

- [[QE Signal Processing|QE Signal Processing (2024)]] — Problem 3 gives three Welch spectra (two-tone / white noise / speech) and three autocorrelation plots to be matched, and asks "which is best suited as a pilot signal for system identification" (white noise, because of **persistent excitation**) and "which is worst" (the two-tone signal, which probes only two frequencies). Part 5 can be deduced backward from Part 1 using Wiener–Khinchin alone.
- [[QE Signal Processing|QE Signal Processing (2025)]] — all conclusions in Problem 3 ($0\le H_{\text{opt}}\le1$, $h_{\text{opt}}$ symmetric, the causalization condition) use only the three properties that the PSD is real, even, and non-negative.

## Next

- [[Wiener Filter]] — why it is worth continuing: the first major use of the PSD is writing down the optimal linear estimator.
- [[System Identification]] — why it is worth continuing: the spectrum and cross-spectrum directly give an estimate of the frequency response and lead to the persistent excitation condition.
