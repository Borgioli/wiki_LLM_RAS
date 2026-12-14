---
type: concept
aliases: [Muon, Muon optimizer]
domains: [LLM & Deep Learning]
tags: [optimizer, training, scaling, matrix, llm]
updated: 2026-08-03
sources: 1
---
**Muon** is an optimizer that acts only on **matrix-valued parameters**: instead of adding the momentum matrix directly to the parameters, it first orthogonalizes it (conceptually, take the SVD, set all singular values to 1, and use $UV^\top$), approximated in practice by a **Newton-Schulz iteration that involves only matrix multiplications**. Proposed in a 2024 blog post by Keller Jordan, it was first used for the nanoGPT speedrun.

## Why it matters

A contrast in intuition best explains what it does: AdaGrad / Adam divide by the gradient scale, so **each coordinate** ends up at roughly the same scale; Muon works on the spectral norm, so **each direction** becomes unit-sized. This only makes sense for matrices -- singular value decomposition is only defined for matrix-valued quantities -- so vector parameters (such as the learnable gain in RMSNorm) still go through AdamW, and the two coexist within the same training run.

**Counterfactual**: if you do not treat a matrix as a matrix, all you have is per-coordinate adaptivity, and the degree of freedom given by the parameters' **spectral structure** goes completely unused; and if you skipped Newton-Schulz and dutifully computed the SVD, the whole idea would be dead on arrival as systems-infeasible -- SVD is not fast on GPUs, whereas Newton-Schulz is just a finite number of matmuls, at the cost of inexact orthogonalization. Tatsu breaks Muon into three "clever puzzle pieces": the very idea of treating a matrix as a matrix, orthogonalization, and the systems piece of implementing it with Newton-Schulz. Take away any one of them and it does not work.

**Its real teaching value is as a case study in "stunning at small scale, uncertain at large scale"**: on the [[nanoGPT]] speedrun it gave about a 35% improvement over AdamW and was no slower than Adam; but scaling studies show that the relative speedup **diminishes with scale** (Tatsu says "this is not the plot you want to see"); then the entire Kimi K2 model was trained purely with Muon (with a pile of bells and whistles added to keep it from blowing up), the model was outstandingly good and the training curves reasonable -- but **no ablation was done**. The conclusion can only stop at: "It worked at scale, but is it better than Adam? We don't know."

## Variants / lineage

- **Intellectual origin**: approximate orthogonalization via Newton-Schulz can be traced back to Bernstein & Newhouse 2024, where it was originally meant for computing Shampoo's preconditioner.
- **Adoption**: nanoGPT speedrun → several scaling studies → Kimi K2 (the first large model trained entirely with Muon). CS336's criterion for including a new optimizer is precisely "has it been in a real large training run", and Muon now ticks that box.
- **A warning from the same family**: symbolic optimizers (Lion) rely on the sign of the gradient, and Tatsu says sign-gradient is "similar in spirit to ideas like Muon" -- and Lion breaks [[Maximal Update Parametrization (muP)]], so this family's compatibility with μP has to be verified separately for each member.

## vs.

- **vs. AdamW**: coordinate-wise vs direction-wise normalization; Muon covers only matrix parameters and must be mixed with AdamW in practice, so it is not a replacement.
- **vs. Shampoo / second-order preconditioning**: they share the Newton-Schulz tool, but Muon uses it only for orthogonalization and does not maintain a full preconditioner -- trading precision for GPU-friendliness.
- **vs. [[Maximal Update Parametrization (muP)]]**: μP changes the **parametrization** (making the optimal LR scale-invariant), while Muon changes the **update rule**. Their goals are orthogonal, but they interfere with each other -- and when judging Muon's gains you must look at both the compute axis and the **Chinchilla ratio (token-to-param)** axis, the latter being very easy to overlook.
- **vs. claims of the "speedup from switching optimizers" kind**: the counterexample in *Fantastic Pretraining Optimizers* is even more jarring -- the so-called 1.4–2× mostly comes from poorly tuned baseline hyperparameters plus limited evaluation; after a fair comparison the real speedup is about 1.1×, and the advantage shrinks further as the model gets larger.

## Related

- [[nanoGPT]] -- Muon's birthplace and the speedrun culture
- [[Maximal Update Parametrization (muP)]] -- another route to handling scale-sensitive hyperparameters
- [[Scaling Laws]] · [[Chinchilla Scaling]] · [[IsoFLOP Profiling]]
- [[Hyperparameter Tuning]] · [[Learning Rate Schedule]] · [[WSD Learning Rate]]
- [[RMSNorm]] -- its learnable gain is a vector parameter and still belongs to AdamW

## Appears in

- [[CS336 L11 - Scaling in Practice and Hyperparameter Laws]]
