---
type: concept
aliases: [IsoFLOP, IsoFLOPs, IsoFLOP Profiling, Equal-Compute Profile, Iso-FLOPs Curve]
domains: [LLM & Deep Learning]
tags: [concept, scaling-laws, methodology, compute-optimal, chinchilla]
updated: 2026-08-03
sources: 1
---
**IsoFLOP profiling** is the second of the three methods for fitting compute-optimal [[Scaling Laws]] (Chinchilla Method 2): **fix a set of compute budgets C, and within each budget sweep the model size N** (the data amount is automatically determined by `D = C/(6N)`), plot (N, terminal loss) as a parabola, **take the minimum of the parabola as $N^*(C)$**, and then fit $N^*(C)$ vs C as a power law. [[Tatsunori Hashimoto]] explicitly calls it his personal favorite.

## Why it matters

- **It replaces "extrapolation" with "interpolation + finding an extremum"**. What you actually measure at small compute is a visible lowest point, rather than judging from a family of curves which one counts, which one has not converged, and whether the warmup segment should be included — the latter is precisely the practical difficulty of Method 1 (lower envelope).
- **Counterfactual: what you pay for not using IsoFLOP has historical evidence**. In the Chinchilla paper, Method 3 (joint parametric fit `L(N,D)=A·N^{-α}+B·D^{-β}+E`) gave α≈0.46 / β≈0.54, inconsistent with the α≈β≈0.5 of Methods 1 and 2, with completely opposite implications ("the larger the scale, the more compute should go into D" vs "50/50 balance"), and **this matter remained stuck for three years without anyone being able to explain it**. It was only when Epoch AI (Besiroglu+ 2024) digitized the figures in the paper, reverse-engineered the training points and refit them that it was found that Method 3 in the original paper had **under-fit**; after refitting, it agreed completely with Methods 1 and 2, all giving D/N ≈ 20 — "the Chinchilla authors were more right than they themselves thought". Methods 1 and 2 never had this problem.
- **It comes with a built-in sanity check**: every IsoFLOP curve should look like a U. **If it does not look like a U, something is wrong at that budget** (run not converged, wrong learning rate, batch exceeding the [[Critical Batch Size]]), and the error is exposed on the spot instead of being smoothed away by least squares. This is something Method 3 structurally cannot provide.
- **Robust rather than clever**: the minimum of a fitted parabola is far less sensitive to noise than the lower envelope of a fitted family of curves.
- **It has already spilled beyond LMs**: image diffusion (Gulrajani+ 2023), MoE sparsity scaling (Abnar+ 2025), audio diffusion, and the Marin team's scaling-recipe pre-registration all use the IsoFLOP framework.

## vs.

- **vs. Method 1 (lower envelope of training curves)**: the conclusions of the two are highly consistent (in Hoffmann+ 2022, IsoFLOP gives 67B, matching Method 1), but the lower envelope requires a subjective judgment of "which point counts" across a pile of training curves; each budget in IsoFLOP is an independent experiment and requires no cross-run comparison.
- **vs. Method 3 (joint parametric fit)**: Method 3 uses all data points at once and can give analytical forms of both $N^*$ and $D^*$, at the cost of **tying the functional form assumption to the fit quality**, with no point-by-point visual check — this is how the three-year unsolved case above came about.
- **vs. sweeping hyperparameters directly at large scale**: this is the very reason IsoFLOP exists. 10000 B200s for a month (about 1e25 FLOPs) is only enough for one run, so a sweep is physically impossible; the promise of IsoFLOP is "experiment repeatedly at small scale, deploy once at large scale".
- **Note that it measures the recipe, not magic**: scaling laws are engineered — if the recipe is badly tuned (e.g., a fixed warmup causing small models to finish training before the warmup is complete), the curves will still deceive you. IsoFLOP merely exposes such failures earlier.

## Related

- [[Scaling Laws]] · [[Chinchilla Scaling]] · [[Critical Batch Size]] · [[Learning Rate Schedule]]
- [[Perplexity]] · [[Tatsunori Hashimoto]] · [[Mixture of Experts (MoE)]]

## Appears in

- [[CS336 L09 - Scaling Laws Basics]]
