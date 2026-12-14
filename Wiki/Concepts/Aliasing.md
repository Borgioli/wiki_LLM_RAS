---
type: concept
aliases:
  - Spectral Aliasing
  - Sampling Theorem
  - Aliasing
  - Nyquist Sampling Theorem
domains:
  - Qualifying Exam
  - Robotics
  - LLM & Deep Learning
tags:
  - concept
  - signal-processing
  - sampling
updated: 2026-08-16
sources: 4
---

**Aliasing**: when a continuous signal is sampled with period $T$, its spectrum is replicated with period $\omega_s=2\pi/T$. If the bandwidth of the original signal exceeds $\omega_s/2$ (the **Nyquist frequency**), adjacent replicas overlap, high-frequency components appear disguised as low frequencies, and this is **irreversible**.

**Sampling theorem**: a signal band-limited to $\omega_{\max}$ can be perfectly reconstructed from its samples if and only if

$$\omega_s>2\omega_{\max}\qquad(\textbf{strict}\ \text{inequality})$$

The corresponding rule in the digital domain: decimation by a factor of $M$ stretches the frequency axis by $M$ and then folds it back into $[-\pi,\pi]$, i.e. $\omega\mapsto M\omega\bmod2\pi$; before decimating, one must apply an anti-aliasing filter to $\pi/M$, and the noise floor rises by $10\log_{10}M$ dB.

## Why It Matters / Motivation

- **What problem it solves**: it delineates the boundary conditions under which "the continuous world can be faithfully represented by a digital system," and is therefore the foundation of all A/D conversion, digital control, image resampling, and audio processing.
- **What would happen if it disappeared** (counterfactual): without this boundary there would be no way to answer "what sampling rate should be used," and no way to explain why wheels appear to spin backward in video, why downscaled images show moiré patterns, or why a digital control loop that samples too slowly goes unstable for no apparent reason. More practically: the reason the anti-aliasing filter must be placed **before** the A/D converter (rather than remedying things in the digital domain) is precisely that aliasing is irreversible once it occurs — overlapping spectral components can never be separated again.

## Prerequisites

- **(No prerequisites — this concept is the root of the chain)**

It defines the interface between the discrete and the continuous, and is the common entry condition for both digital signal processing and digital control. Forcing on it a prerequisite along the lines of "first understand the Fourier transform" would only obscure its position as a foundation — the phenomenon of aliasing itself can be explained with nothing more than the single phrase "periodic replication of the spectrum."

## Variants / Lineage

- **Oversampling**: sampling far above the Nyquist rate, in exchange for a gentler anti-aliasing filter and (combined with noise shaping) a higher effective number of bits.
- **Undersampling / bandpass sampling**: **deliberate** aliasing. As long as a narrowband signal falls within a suitable Nyquist zone, it can be folded down to baseband using a sampling rate far below the carrier frequency — a standard technique in software-defined radio.
- **Dithering and noise shaping**: pushing quantization error out of the frequency band of interest.
- **Time-domain aliasing**: when the DFT length is insufficient, the tail of a linear convolution wraps around modulo $N$; this is the dual of the same phenomenon as frequency-domain aliasing (see [[Discrete Fourier Transform (DFT)]]).

## vs.

- Difference from [[Zero-Order Hold]]: aliasing is a problem on the **sampling** side, whereas the ZOH is a device on the **reconstruction** side. A hold circuit cannot recover information that sampling has already lost — once the sampling theorem is violated, no reconstruction can help.
- Difference from **leakage**: leakage comes from **windowing** (finite observation length) and manifests as main-lobe broadening and side lobes; aliasing comes from an **insufficient sampling rate** and manifests as frequencies being folded. Lengthening the record can mitigate leakage but does nothing for aliasing.

## Related

- [[z-Transform]] ($z=e^{sT}$ is a many-to-one mapping: every horizontal strip of width $2\pi/T$ in the $s$-plane maps onto the entire $z$-plane — aliasing is exactly the non-injectivity of this mapping) · [[Zero-Order Hold]] · [[Discrete Fourier Transform (DFT)]] · [[Power Spectral Density (PSD)]] · [[Linear Time-Invariant System]]

## Appears in

- [[QE Control Systems|QE Control Systems (2024)]] — Problem 2(B) is the sharpest question on this topic: $\sin6t$ is sampled at $\omega_s=4$, the aliasing lands exactly on the Nyquist frequency 2, the positive- and negative-frequency images have equal amplitude and opposite sign and **cancel exactly**, every sample is $\sin(3\pi k)=0$, and the reconstructed result is **identically zero** rather than the $\sin2t$ one would naively expect. This is precisely why the sampling theorem requires a strict inequality.
- [[QE Signal Processing|QE Signal Processing (2024)]] — Problem 3(4) tests the frequency mapping under 4x decimation; the tone is deliberately placed below $\pi/4$ so that the decimation is legitimate, checking whether students **verify** the anti-aliasing condition instead of reflexively answering "aliasing."
- [[QE Signal Processing|QE Signal Processing (2026)]] — Problem 1(f) derives the $2\pi$ periodicity of the DTFT from sampling.

## Next

- [[Discrete Fourier Transform (DFT)]] — why it is worth continuing: aliasing occurs in the frequency domain, and time-domain aliasing (circular convolution) is its dual; the picture is complete only when the two are viewed together.
