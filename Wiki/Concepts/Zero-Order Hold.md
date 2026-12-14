---
type: concept
aliases:
  - Zero-Order Hold
  - ZOH
  - Sampled-Data System
domains:
  - Qualifying Exam
  - Robotics
tags:
  - concept
  - control
  - digital-control
updated: 2026-08-16
sources: 4
---

**Zero-Order Hold (ZOH)**: the simplest device for turning a discrete sequence back into a continuous signal -- it **holds the current sample value constant** over each sampling period, which is how a DAC behaves. Its impulse response is a rectangle of width $T$, and its transfer function is $\frac{1-e^{-sT}}{s}$.

Its core use is to **discretize** a continuous plant: when $G(s)$ is driven by a ZOH, the equivalent pulse transfer function is

$$G(z)=(1-z^{-1})\,\mathcal{Z}\left\{\frac{G(s)}{s}\right\}$$

Here $(1-z^{-1})$ comes from the holder itself, and $1/s$ is the integrator that shapes the holder's impulse response into a rectangle.

## Why It Matters / Motivation

- **What problem it solves**: a digital controller outputs a sequence of numbers, whereas a physical plant takes in a continuous signal. The ZOH is the bridge between the two, and it is also the **only** extra element that **must be modeled explicitly** when moving a continuous design into the discrete domain.
- **What would happen if it disappeared** (counterfactual): if you used $\mathcal{Z}\{G(s)\}$ directly (omitting $(1-z^{-1})$ and $1/s$), you would be modeling a plant driven by an **impulse train** -- an input that carries no energy and does not physically exist. The resulting $G(z)$ is numerically wrong, and a controller designed from it will not work on the real hardware. The ZOH also introduces an equivalent time delay of about $T/2$, which is the main source of phase margin loss in digital loops; choosing the sampling rate is essentially a trade-off between this phase loss and computational cost.

## Prerequisites

- [[Linear Time-Invariant System]] → [[Aliasing]] → (this concept)

The reason for listing [[Aliasing]] as a prerequisite is that the ZOH addresses the **reconstruction** side, while aliasing on the sampling side must be understood first; otherwise one may mistakenly believe that "the holder can recover the information lost in sampling". In fact, when the sampling theorem is violated, no reconstruction device can do anything about it (see the qualifying exam example in which a sinusoid aliases onto the Nyquist frequency and the reconstruction is identically zero).

## Variants / Lineage

- **First-order hold (FOH) / triangle hold**: uses linear interpolation instead of a constant value, with less phase loss but a more complex implementation; the `'foh'` option of MATLAB `c2d`.
- **Bilinear (Tustin) transform** $s=\frac{2}{T}\frac{z-1}{z+1}$: not a physical holder but a mapping that sends the entire left half-plane inside the unit circle, so it **preserves stability**; it is often used to convert a continuous controller directly into a discrete one (the ZOH does not guarantee this).
- **Matched pole-zero method**: maps the $s$-domain poles and zeros directly via $z=e^{sT}$.
- **Star transform / pulse transfer function**: the analysis tool for multi-loop sampled-data systems. The key rule is $[F(s)X^*(s)]^*=F^*(s)X^*(s)$, but $(FG)^*\ne F^*G^*$ -- whether a pulse transfer function exists is determined by the **location of the samplers**, not by the contents of the blocks.

## vs.

- Difference from the **bilinear transform**: the ZOH accurately models the physical process of "holding" and is the correct choice for **plant discretization**; Tustin is a mathematical mapping and is the common choice for **controller discretization** (stability-preserving, with no extra distortion from frequency folding, but subject to the frequency prewarping issue).
- Difference from the **ideal sampler**: the sampler is the $A/D$ and the holder is the $D/A$; the star transform models the former, and the ZOH models the latter. The two must appear as a pair.

## Related

- [[z-Transform]] (the $\mathcal{Z}\{\cdot\}$ in the formula on this page) · [[Aliasing]] · [[Linear Time-Invariant System]] · [[Root Locus]] · [[Routh-Hurwitz Criterion]] · [[Discrete Fourier Transform (DFT)]]

## Appears in

- [[QE Control Systems|QE Control Systems (2025)]] -- Problem 2 uses the ZOH formula to discretize $G(s)=\frac{2.23}{s+2.23}$ ($T=0.1$) into the remarkably clean $G(z)=\frac{0.2}{z-0.8}$ (because $e^{-0.223}=0.800$), then performs lead compensator pole placement in the $z$-domain.
- [[QE Control Systems|QE Control Systems (2026)]] -- Part (B) of Problem 2 specifically tests "which blocks need a ZOH": $D(s)$ and $G(s)$, which are driven by sampled signals, need one, whereas $H(s)$, which is driven by the continuous $y$, does not.
- [[QE Control Systems|QE Control Systems (2024)]] -- the sampling and reconstruction part of Problem 2.
- [[QE Control Systems - Syllabus]] -- official qualifying exam syllabus for Control Systems: digital control (zero-order/first-order hold)

## Next

- [[Aliasing]] -- why it is worth continuing: the holder only takes care of reconstruction, while whether the sampling rate is chosen correctly is determined by aliasing; the two must be considered together.
