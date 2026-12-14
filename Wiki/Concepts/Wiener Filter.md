---
type: concept
aliases:
  - Wiener Filtering
  - Wiener Filter
  - Minimum Mean Square Error Estimation
  - MMSE Estimation
  - Wiener-Hopf
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - signal-processing
  - estimation
updated: 2026-08-16
sources: 2
---

**Wiener Filter**: for $x[n]=d[n]+v[n]$ (signal plus uncorrelated noise, both zero-mean and wide-sense stationary), the **linear** filter that minimizes $E\{(d-\hat d)^2\}$. Without causality or length constraints, its frequency response is

$$H_{\text{opt}}(\omega)=\frac{R_d(\omega)}{R_x(\omega)}=\frac{R_d(\omega)}{R_d(\omega)+R_v(\omega)}\in[0,1]$$

The minimum mean square error is $\frac{1}{2\pi}\int_{-\pi}^{\pi}\frac{R_dR_v}{R_d+R_v}d\omega$.

Three immediate corollaries: **the gain never exceeds 1**; $H_{\text{opt}}$ is **real and even** (zero phase); hence $h_{\text{opt}}[n]=h_{\text{opt}}[-n]$, which is **noncausal**.

## Why It Matters / Motivation

- **What problem it solves**: it gives a closed-form answer to "what should the optimal linear denoiser look like when the frequency distribution of the signal-to-noise ratio is known". It turns denoising from parameter tuning into derivation: bands where the signal dominates are passed, and bands where noise dominates are **softly** attenuated according to the local SNR (automatically forming a notch), rather than hard-truncated.
- **What if it disappeared** (counterfactual): without the MMSE benchmark, there would be no way to judge "how far from optimal" any denoising algorithm is. The [[Kalman Filter]] is its recursive generalization to state-space and nonstationary settings, and spectral subtraction, Wiener deconvolution, and Wiener-deconvolution imaging are all derived from it. Conversely, its **noncausality** is precisely why Wiener–Hopf theory (spectral factorization + taking the causal part) exists.

## Prerequisites

- [[Power Spectral Density (PSD)]] → (this concept)

The order cannot be reversed: all the conclusions about $H_{\text{opt}}$ (bounded in $[0,1]$, zero phase, symmetric impulse response, when it degenerates to a constant) use only three properties of the PSD: it is **real, even, and nonnegative**. Without first establishing these three, the conclusions above can only be memorized as results; you cannot derive them yourself, nor can you answer disproof questions such as "can a response with a gain of 2 be a Wiener filter".

## Variants / Lineage

- **Causal Wiener (Wiener–Hopf)**: requires $h[n]=0,n<0$. It needs the spectral factorization $R_x(z)=\sigma^2Q(z)Q(z^{-1})$ ($Q$ minimum phase), followed by taking the causal part $\{\cdot\}_+$. It is a **fundamentally different and better** filter than the "truncated two-sided solution".
- **FIR Wiener**: under a finite-length constraint, solve the normal equations $R_{xx}\mathbf h=\mathbf r_{dx}$ (Yule–Walker form).
- **[[Kalman Filter]]**: recursive, able to handle time-varying and nonstationary cases, in state-space form. The two agree in the stationary limit.
- **Wiener deconvolution**: the generalization in which a known blur kernel also lies between $d$ and $x$, commonly used in imaging and inverse problems.

## vs.

- Difference from the [[Kalman Filter]]: Wiener is **frequency-domain, batch, and requires stationarity**; Kalman is **time-domain, recursive, and allows time variation**. Kalman needs neither the stationarity assumption nor spectral factorization, at the cost of requiring a state-space model.
- Difference from the **matched filter**: Wiener minimizes the mean square error (**estimating** the waveform); the matched filter maximizes the output SNR (**detecting** whether it is present). Their optimality criteria differ, and so do their solutions.
- Difference from a **simple low-pass filter**: the cutoff shape of the Wiener filter is determined by the **SNR** rather than specified by hand; when the SNR is the same at all frequencies, it degenerates to a constant scaling (i.e., no frequency shaping at all).

## Related

- [[Power Spectral Density (PSD)]] · [[Kalman Filter]] · [[System Identification]] · [[Discrete Fourier Transform (DFT)]]

## Appears in

- [[QE Signal Processing|QE Signal Processing (2025)]]: the four parts of Problem 3 build up the abstraction layer by layer: (a) qualitatively sketch the soft notch at $\pi/3$; (b) using only $0\le R_d/(R_d+R_v)\le1$, **disprove** a candidate response with a gain of 2, independently of the spectral characteristics of the two signals; (c) prove that $h_{\text{opt}}$ is symmetric and therefore noncausal; (d) characterize the only causal case, $R_v=\alpha R_d$ (the SNR is the same everywhere, and the filter degenerates to a constant scaling).

## Next

- [[Kalman Filter]]: why it is worth continuing: carrying the same MMSE idea into state space and making it recursive is the form in which it is actually used in engineering.
