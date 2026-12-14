---
type: concept
aliases:
  - Haar Wavelet
  - Wavelet Transform
  - Multiresolution Analysis
  - MRA
  - Filter Bank
domains:
  - Qualifying Exam
  - LLM & Deep Learning
tags:
  - concept
  - signal-processing
  - transform
  - wavelet
updated: 2026-11-30
sources: 3
---

**Haar Wavelet**: the simplest orthogonal wavelet. The scaling function is $\phi=\mathbf 1_{[0,1)}$ (a box), and the wavelet $\psi$ takes $+1$ on $[0,\frac12)$ and $-1$ on $[\frac12,1)$.

The core structure of **multiresolution analysis (MRA)**:

$$V_{j+1}=V_j\oplus W_j,\qquad V_j\perp W_j,\qquad V_j\ \text{corresponds to sampling rate}\ f_s=2^j$$

$V_j$ holds the "local averages (approximation) at scale $j$", and $W_j$ holds the "details at that scale". The **two-scale (refinement) equations** link the continuous and the discrete:

$$\phi(t)=\sqrt2\sum_nh_0[n]\phi(2t-n),\qquad \psi(t)=\sqrt2\sum_nh_1[n]\phi(2t-n)$$

For Haar, $h_0=\frac{1}{\sqrt2}\{1,1\}$ (averaging) and $h_1=\frac{1}{\sqrt2}\{1,-1\}$ (differencing), satisfying $h_1[n]=(-1)^nh_0[N-1-n]$. The whole analysis boils down to one identity:

$$\text{avg}=\frac{a+b}{2},\quad \text{det}=\frac{a-b}{2},\quad a=\text{avg}+\text{det},\quad b=\text{avg}-\text{det}$$

## Why It Matters / Motivation

- **What problem it solves**: The Fourier basis is completely localized in frequency and completely unlocalized in time, so it represents **non-stationary** signals (edges, transients, piecewise-smooth signals) very inefficiently: a single jump has to be pieced together from infinitely many sinusoids. A wavelet basis is localized in both time and scale, which makes such signals **sparse**.
- **What would happen if it disappeared** (counterfactual): JPEG2000, wavelet denoising (soft thresholding) and multiscale edge detection would not exist; more importantly, the mechanism of "**vanishing moments**" would be missing: $\psi$ having $p$ vanishing moments means that it annihilates polynomials of degree $<p$, so the detail coefficients are approximately zero where the signal is locally smooth, and this is the entire principle behind wavelet compression and denoising. Conversely, the idea of multiscale decomposition is also the common ancestor of CNN pyramids, Laplacian pyramids, and the multiscale noise schedules of diffusion models.

## Prerequisites

- [[Discrete Fourier Transform (DFT)]] → (this concept)

The order cannot be reversed: wavelets were proposed on the basis of the diagnosis that "the Fourier basis is not good enough for non-stationary signals", and that diagnosis only holds once you understand the Fourier representation. Technically, the half-band filter criterion $P(z)+P(-z)=\text{const}$ and the spectral factorization $P=H_0(z)H_0(z^{-1})$ are also $z$-domain/frequency-domain tools.

## Variants / Lineage

- **Daubechies wavelet family**: obtained by spectral factorization of a half-band filter, assigning the zeros in a **minimum-phase** manner; compactly supported, with more vanishing moments. Haar is $\text{db1}$.
- **Biorthogonal wavelets**: give up orthogonality in exchange for symmetry (linear phase); the CDF 9/7 used in JPEG2000 belongs to this class.
- **Wavelet packets**: the high-frequency channel is also decomposed further, yielding an adaptive time-frequency tiling.
- **Lifting scheme**: an integer-to-integer, in-place, reversible implementation.
- **Construction procedure** (worth memorizing as a routine): half-band criterion → nonnegative on the unit circle → spectral factorization $P=H_0H_0(z^{-1})$ → orthogonal pairing $h_1[n]=(-1)^nh_0[N-1-n]$ → refinement equation → obtain $\phi$ via the cascade algorithm or an infinite product.

## vs.

- Difference from [[Discrete Fourier Transform (DFT)]]: the DFT basis consists of global sinusoids (frequency fully determined, time fully undetermined); the wavelet basis consists of translated and dilated local waves (with finite localization in both time and scale). The DFT suits stationary periodic signals, while wavelets suit transients and piecewise-smooth signals.
- Difference from **STFT / windowed Fourier**: the STFT uses a **fixed** window length, so the time-frequency resolution is the same across the whole band; wavelets use a window that **varies with scale** (short windows at high frequencies, long windows at low frequencies), which better matches the structure of natural signals.

## Related

- [[Discrete Fourier Transform (DFT)]] · [[Power Spectral Density (PSD)]] · [[Singular Value Decomposition (SVD)]]

## Appears in

- [[QE Signal Processing|QE Signal Processing (2026)]] -- Problem 4: projection onto $V_0$ (exact reproduction because $x\in V_0$), projection onto $W_0$ (necessarily zero; the structural reason matters more than the integral), cross-scale orthogonality $\phi\perp\psi(2t)$, $V_3\Rightarrow f_s=8$ Hz; (e) starts from the half-band filter $H(z)=z+2+z^{-1}$, performs spectral factorization, derives the Haar filter bank, and then returns to $\phi$ from the refinement equation by two routes, the cascade algorithm and the infinite product.
- [[QE Signal Processing|QE Signal Processing (2025)]] -- Problem 4 is a mirror-image variant of the same structure: $x(t)=-t$ is a ramp and is **not** in $V_0$, so the detail coefficients are nonzero ($d_0=\frac14$); (e) discusses the analysis filter bank and two normalization conventions.
- [[EndoWave - Rational-Wavelet 4D Gaussian Splatting for Endoscopic Reconstruction|EndoWave]] — rational-wavelet multi-band loss

## Next

- [[Singular Value Decomposition (SVD)]] -- Why it is worth continuing: wavelets are a **fixed** sparsifying basis, whereas the SVD is an optimal low-rank basis **learned from data**; the two form a "prior basis vs. data-driven basis" pair.
