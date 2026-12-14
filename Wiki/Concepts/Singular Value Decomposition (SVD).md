---
type: concept
aliases:
  - SVD
  - Singular Value Decomposition
  - Low-Rank Approximation
  - Eckart-Young
domains:
  - Qualifying Exam
  - LLM & Deep Learning
  - Robotics
tags:
  - concept
  - linear-algebra
  - dimensionality-reduction
updated: 2026-08-16
sources: 2
---

**Singular Value Decomposition (SVD)**: any $\mathbf Y\in\mathbb{R}^{m\times t}$ can be decomposed as

$$\mathbf Y=\sum_i\sigma_i\mathbf u_i\mathbf v_i^\top,\qquad \sigma_1\ge\sigma_2\ge\cdots\ge0$$

where $\{\mathbf u_i\}$ and $\{\mathbf v_i\}$ are the orthonormal eigenvectors of $\mathbf{YY}^\top$ and $\mathbf Y^\top\mathbf Y$ respectively, and $\sigma_i^2$ are the corresponding eigenvalues.

**Eckart–Young–Mirsky theorem**: the best rank-$r$ approximation in the Frobenius (and spectral) norm is simply the truncation to the first $r$ terms, with error $\sum_{i>r}\sigma_i^2$.

## Why It Matters / Motivation

- **What problem it solves**: it gives the **unique and optimal** answer to the task of "explaining a matrix with low-rank structure". For any modeling of the form "the data lie approximately in a low-dimensional subspace" -- PCA, latent semantic analysis, recommender systems, model compression, [[LoRA]] -- the optimality argument goes back to Eckart–Young.
- **What would happen if it disappeared** (counterfactual): low-rank approximation would be left with only heuristics; the condition number of a matrix, the pseudoinverse, and numerically stable solutions of least squares (all defined or implemented via the SVD) would lose their common foundation. Equally important, it provides the language of **identifiability**: in the rank-one model $\mathbf Y=\mathbf s\mathbf a^\top$, only the **directions** of $\mathbf s$ and $\mathbf a$ are identifiable, while scale and sign are not -- an observation that holds for every bilinear or factorization-type model.

## Prerequisites

- **(No prerequisites -- this concept is the root of the chain)**

It is a foundational theorem at the level of linear algebra, following directly from the spectral theorem, and does not depend on any signal processing or learning concepts. Forcing in a prerequisite such as "understand PCA first" would get things backwards -- PCA is an application of the SVD, not a premise for it.

## Variants / Family

- **PCA**: center the data first, then apply the SVD; the principal components are the right singular vectors.
- **Truncated / randomized SVD**: computes only the first $r$ triplets, in $O(mnr)$ or less; the standard practice for large matrices. **Never** explicitly form $\mathbf{YY}^\top$ just to obtain $\mathbf u_1$ -- doing so squares the condition number.
- **Power iteration / Lanczos**: iterative methods for finding the leading singular triplet; this is the same thing as maximizing the Rayleigh quotient.
- **Pseudoinverse and least squares**: $\mathbf Y^+=\sum\sigma_i^{-1}\mathbf v_i\mathbf u_i^\top$ gives the minimum-norm solution of underdetermined/overdetermined equations.
- **Matrix completion / robust PCA**: low-rank + sparse decomposition, where the nuclear norm is the convex relaxation of the rank.

## vs.

- Difference from **eigendecomposition**: eigendecomposition applies only to square matrices and is not necessarily orthogonal or even existent; the SVD exists for **any** matrix and is orthogonal on both sides. The two coincide for symmetric positive semidefinite matrices.
- Difference from [[Haar Wavelet]]: wavelets are a **fixed prior basis** (independent of the data, with a fast transform); the SVD is the **optimal basis learned from the data** (optimal for that matrix, but costs $O(mn\min(m,n))$ and cannot be reused across datasets).
- Difference from **NMF**: the SVD allows negative values, yields orthogonal factors, and has a unique optimal solution; NMF enforces nonnegativity and is more interpretable, but is nonconvex and its solution is not unique.

## Related

- [[Haar Wavelet]] · [[Power Spectral Density (PSD)]] · [[Discrete Fourier Transform (DFT)]] · [[LoRA]]

## Appears in

- [[QE Signal Processing|QE Signal Processing (2026)]] -- Problem 3 derives the rank-one approximation from scratch: (a) with $\mathbf u$ fixed, the optimal $\mathbf c=\mathbf Y^\top\mathbf u$; (b) substituting back reduces the problem to a Rayleigh quotient, so $\widehat{\mathbf u}$ is the principal eigenvector of $\mathbf{YY}^\top$; (c) recognizing that this is exactly Eckart–Young, the error $\sum_{i\ge2}\sigma_i^2$ comes for free; (d) discusses the scale and sign ambiguity of $\mathbf s\mathbf a^\top$ -- normalization removes the magnitude but not the sign, and only the direction is identifiable. This technique of "eliminating one set of variables (variable projection)" is also the common backbone of alternating least squares and the power method.

## Next

- [[LoRA]] -- Why it is worth continuing: a direct payoff of the SVD's low-rank idea in LLM fine-tuning (constraining weight updates to a low-rank subspace); it is the shortest edge from this page to the research line.
- [[Principal Component Analysis (PCA)]] -- Why it is worth continuing: the most common statistical guise of the SVD, translating "optimal low rank" into "directions of maximum variance". (**To be written**: this knowledge base does not have this page yet; per §4, the red link is kept as a marker.)
