---
type: concept
aliases:
  - DFT
  - Discrete Fourier Transform
  - FFT
  - Fast Fourier Transform
  - Circular Convolution
domains:
  - Qualifying Exam
  - LLM & Deep Learning
tags:
  - concept
  - signal-processing
  - transform
updated: 2026-08-16
sources: 2
---

**Discrete Fourier Transform (DFT)**: maps $N$ time-domain samples to $N$ frequency-domain samples,

$$X[k]=\sum_{n=0}^{N-1}x[n]e^{-j2\pi kn/N},\qquad k=0,\dots,N-1$$

Among the five common transforms, it is **the only one that is finite in both domains**, and therefore the only one that can be evaluated exactly on a computer. The **FFT** is an $O(N\log N)$ algorithm for computing it (not a different transform).

**The most crucial property**: $X[k]H[k]$ corresponds to the **circular** convolution $x\circledast_Nh$, **not** the linear convolution.

## Why It Matters / Motivation

- **What problem it solves**: it turns $O(N^2)$ convolution into $O(N\log N)$, making real-time filtering, spectral analysis, OFDM, and fast polynomial multiplication possible.
- **What would happen if it disappeared** (counterfactual): all fast frequency-domain algorithms would vanish; long filters could only be applied by direct convolution; communication schemes such as OFDM, which use the DFT as the core of modulation, would not exist. More subtly, without the DFT as the extreme case that is discrete at both ends, the duality "discreteness $\iff$ periodicity" would not appear so complete.

## Prerequisites

- [[Aliasing]] → (this concept)

The order cannot be reversed: the two major pitfalls of the DFT -- **time-domain aliasing** (an insufficient DFT length causes the tail of the linear convolution to wrap around) and **spectral resolution** (determined by the observation length, not the DFT length) -- are both direct corollaries of the sampling/aliasing way of thinking, "finite $\Rightarrow$ periodization in the other domain". If you understand aliasing first, these two things are two applications of the same principle; if you do not, you can only memorize the rules by rote.

## Variants / Family

- **DTFT**: the frequency axis is not sampled, giving a continuous spectrum in $\omega$ with period $2\pi$. The DFT is its sampling at $N$ equally spaced points.
- **Zero padding**: pad the sequence to length $m>n$ and then take the DFT. The effect is to sample **the same DTFT** more densely (the interpolation kernel is the Dirichlet kernel $D_n(\theta)=\frac{\sin(n\theta/2)}{n\sin(\theta/2)}$); it **adds no information and does not improve resolution**.
- **overlap-add / overlap-save**: split a long stream into blocks and perform FFT convolution on them, with bounded latency and memory.
- **Real-valued FFT / DCT / MDCT**: exploit symmetry to save half the computation; commonly used in audio coding.

## vs.

- Difference from the **DTFT**: the DFT is finite and computable; the DTFT is infinite and can only be treated analytically. The DFT coefficients completely determine the DTFT (a sequence of length $n$ has only $n$ degrees of freedom), which is exactly why zero padding can only interpolate.
- Difference from the $\mathcal{Z}$ **transform**: $\mathcal{Z}$ comes with a region of convergence and can determine **stability**; the DFT cannot. To know whether a system is stable, you must use $\mathcal{Z}$ (the DTFT of an unstable system does not exist at all, so it cannot be used to test stability).
- **Circular vs. linear convolution** (the most important distinction): the linear convolution has length $L_x+L_h-1$; multiplying $N$-point DFTs yields the result wrapped around modulo $N$. The fix is to zero-pad to $N\ge L_x+L_h-1$.

## Related

- [[z-Transform]] (the DTFT is its restriction to the unit circle, and the DFT further discretizes the unit circle into $N$ points; the radial dimension is unique to the z-transform) · [[Aliasing]] · [[Power Spectral Density (PSD)]] · [[Haar Wavelet]] · [[Zero-Order Hold]]

## Appears in

- [[QE Signal Processing|QE Signal Processing (2025)]] -- Problem 2 uses $h[n]=\delta[n-2]$ to isolate the structural difference "linear convolution = shift, circular convolution = rotation" so that no arithmetic is involved; (e) goes one step further: when $N=4$, $-2\equiv+2$, so advancing and delaying are the same operation.
- [[QE Signal Processing|QE Signal Processing (2026)]] -- Problem 2 fully derives the Dirichlet interpolation kernel of zero padding and uses it to argue that "zero padding $\ne$ resolution"; Problem 1 places the DFT in a classification table of the five transforms.
- [[QE Signal Processing|QE Signal Processing (2024)]] -- Problem 3 reads the spectrum using a Welch periodogram.

## Next

- [[Power Spectral Density (PSD)]] -- Why it is worth continuing: the DFT is a tool for estimating spectra, and spectral estimation has its own consistency and variance problems (the periodogram is inconsistent).
- [[Haar Wavelet]] -- Why it is worth continuing: when a signal is nonstationary and time-frequency localization is needed, the Fourier basis should be replaced by a wavelet basis.
