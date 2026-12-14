---
type: concept
aliases:
  - Sphere Decoding
  - MIMO Detection
  - Integer Least Squares
domains:
  - Qualifying Exam
  - LLM & Deep Learning
tags:
  - concept
  - signal-processing
  - optimization
  - communications
updated: 2026-08-20
sources: 2
---

**Sphere Decoding**: a branch-and-bound algorithm that solves the **exact** maximum-likelihood problem of MIMO detection

$$\min_{\mathbf s\in\mathcal{S}^n}\|\mathbf y-\mathbf{Hs}\|$$

After a QL decomposition $\mathbf H=\mathbf{QL}$ ($\mathbf L$ lower triangular), the objective separates layer by layer, $\|\widetilde{\mathbf y}-\mathbf{Ls}\|^2=\sum_kf_k(s_1,\dots,s_k)$, with every branch metric $f_k\ge0$, so the **cumulative metric is monotonically non-decreasing** along the depth of the tree. This monotonicity is the correctness certificate for pruning: once the metric of some partial path exceeds the radius $R$, its entire subtree can be safely discarded.

## Why it matters / motivation

- **What problem it solves**: the objective is a convex quadratic that would otherwise have a closed-form solution; **all the difficulty comes from the constraint** $\mathbf s\in\mathcal{S}^n$ (a finite alphabet), which turns the problem into NP-hard integer least squares, where the number of candidates $|\mathcal{S}|^n$ grows exponentially with the number of layers (16-QAM with $n=8$ already gives $4.3\times10^9$). Sphere decoding greatly cuts the number of nodes actually visited **while preserving exact optimality**.
- **What would happen if it disappeared** (counterfactual): MIMO receivers could only fall back on **suboptimal approximations** such as ZF / ZF-DF / SDR / lattice reduction, with markedly worse bit error rates; more importantly, we would lose a clean example showing that "**reducing complexity $\ne$ approximating**" -- a distinction that matters whenever any algorithm's performance is reported.

## Prerequisites

- [[Singular Value Decomposition (SVD)]] → (this concept)

The order cannot be reversed: the feasibility of sphere decoding depends entirely on the **condition number** of $\mathbf H$ -- when well-conditioned and at high signal-to-noise ratio, the expected complexity is close to polynomial, and when ill-conditioned it degenerates to brute force. To understand "why the same algorithm is sometimes fast and sometimes slow", one must first have the language of singular values / condition numbers. (The QL decomposition itself is another member of the family of orthogonal decompositions.)

## Variants / lineage

- **ZF / ZF-DF**: a one-shot linear solve / layer-by-layer decision feedback, $O(n^3)$ but suboptimal; the ZF-DF solution is often used to initialize the sphere radius $R$, because it guarantees reachability.
- **FCSD (fixed-complexity sphere decoding)**: enumerate all $|\mathcal{S}|^r$ nodes at layer $r$ and use ZF-DF below it, which **caps** the workload. The motivation is precisely that the complexity of sphere decoding is a random variable and hard to fit into fixed-latency hardware.
- **Semidefinite relaxation (SDR)**: relaxes the finite-alphabet constraint into a semidefinite program; polynomial time but suboptimal.
- **Lattice reduction (LR)-aided detection**: first transform $\mathbf H$ into a better-conditioned equivalent lattice, then perform simple detection.

## vs.

- Difference from **ZF / SDR / LR** (the most important one): sphere decoding is **exact ML**, as long as the radius is properly initialized and updated whenever a better leaf is found; the others are all **approximations**. Both are legitimate engineering responses to NP-hardness, but confusing them leads to incorrect performance claims.
- Difference from **exhaustive search**: it returns the same solution, and only declines to examine candidates that are provably worse. The worst case is still $|\mathcal{S}|^n$.
- Difference from **Viterbi**: both are tree/trellis searches, but Viterbi achieves polynomial complexity through state merging (dynamic programming), whereas sphere decoding relies on bound-based pruning and remains exponential in the worst case.

## Related

- [[Singular Value Decomposition (SVD)]] · [[Dynamic Programming]]

## Appears in

- [[QE Signal Processing|QE Signal Processing (2024)]] -- Problem 4 is an **open-book article-reading** question (Larsson, *IEEE SP Magazine*, 2009) whose three parts test, respectively: that the difficulty comes from the constraint rather than the objective and that the scale is $|\mathcal{S}|^n$; that the monotonicity of the cumulative metric **is** the correctness proof for pruning (this is also the common structure of all branch-and-bound); and that sphere decoding is indeed exact ML, but the number of leaves that must be visited is a **random variable** depending on $R$, the signal-to-noise ratio and the condition number of $\mathbf H$ (at least 1, at worst $|\mathcal{S}|^n$).
  - The source card now embeds all five pages of the original article (Larsson 2009, pp. 91–95). The article **never explicitly says that SD is optimal** -- that inferential step is exactly what part 3 tests; what the article does say explicitly is that FCSD is "strictly speaking not sphere decoding, but rather a clever combination of brute-force enumeration and a low-complexity approximate detector". Leaf-count comparison in Fig. 2 ($n=3$, BPSK, 8 leaves in total): ZF-DF visits 1 leaf and obtains metric 5 (suboptimal) · SD without pruning visits 8 leaves · SD with pruning visits 4 leaves, and the latter two both obtain the optimal metric 4.

## Next

- [[Dynamic Programming]] -- why it is worth continuing: it is likewise a method for avoiding exhaustive search on trees/trellises, but it relies on optimal substructure rather than bound-based pruning, and the comparison makes clear the respective conditions under which each class of technique applies.
