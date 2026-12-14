---
type: concept
aliases: [Continual Learning, Incremental Learning, Lifelong Learning, Catastrophic Forgetting, Concept Drift]
domains: [Surgery Robotics, LLM & Deep Learning]
tags: [concept, non-stationary, forgetting, bayesian, open-problem]
updated: 2026-09-22
sources: 2
---
**Continual Learning** studies the setting where data is not given all at once but **arrives in stages** (task sequences, time series, continuously updated data streams), and the model must learn the new while retaining what is useful from the old. Its signature failure mode is called **catastrophic forgetting**: a few rounds of gradient descent on new data, and performance on old tasks collapses.

## Why it matters / Motivation

- **What problem it solves / where it comes from**: Standard supervised learning assumes data is i.i.d. and can be resampled repeatedly. In reality, data arrives over time and old data may not be allowed to be stored (privacy, storage), so the universal answer of "just retrain on the full dataset" is ruled out.
- **What would happen if it disappeared** (counterfactual): Any model update would degenerate into "retraining from scratch", with cost accumulating linearly over time; and in scenarios where **historical data cannot be revisited** (federated, medical, online deployment), there would be no solution at all.
- **⚠️ However, this field has a blind spot pointed out by [[Hidden Markov Neural Networks (HMNN)|HMNN]]**: mainstream methods (EWC, VCL, Online Laplace) uniformly define the goal as **preventing forgetting**. When distribution drift is an **intrinsic property** of the generative process (concept drift), retaining all old knowledge is actually harmful, because the old rules no longer hold. HMNN's evolving-MNIST is a counterexample constructed for exactly this: the labeling rule switches back and forth between two mappings, and EWC/VCL, by desperately preserving the old task, mix the two sets of rules together, scoring lower than sequential Bayes by Backprop, which has no mechanism at all. **"How much to remember" and "how much to forget" are two independent knobs, and most methods only have the former.**

## Prerequisites
- [[Backpropagation]] → [[Covariate Shift]] → (this concept)

The reason the order cannot be reversed: catastrophic forgetting is not a bug of the optimizer but a consequence of "the distribution changed, and the loss surface changed with it". Only by first understanding the class of distribution shift problems can one avoid mistaking forgetting for a tuning problem of learning rate or regularization strength.

## Variants / Lineage
Divided by "what means is used to constrain the relationship between new and old":
- **Regularization school**: **EWC** (Kirkpatrick et al., 2017) uses a Fisher-weighted $L_2$ to tether the new weights near the old weights. Non-Bayesian, but can be interpreted as a Laplace approximation.
- **Bayesian school**: **VCL** (Nguyen et al., 2017) takes the posterior of the previous stage **completely unchanged** as the prior of the next stage, which amounts to setting the transition kernel to a Dirac delta. **Online Laplace** (Ritter et al., 2018) recursively updates the parameters of a Gaussian approximation using the Hessian.
- **Forgetting-permitted school**: Kurle et al. (2019) use a stochastic kernel (OU process) to let the weights drift actively; [[Hidden Markov Neural Networks (HMNN)|HMNN]] generalizes it into the transition kernel of an [[Hidden Markov Model|FHMM]], so that $(\phi,\alpha,\sigma,c,\mu)$ become **explicit, tunable forgetting knobs with a probabilistic interpretation**.
- **Rehearsal school**: store a small portion of old data (coreset) and mix it into new batches. The most effective and also the most "cheating": it sidesteps the constraint of "no looking back".

## vs.
- **Difference from concept drift**: **the most easily confused; this page places the two side by side, but they are different**. Concept drift describes a **property of the data** (the generative distribution changes over time); continual learning describes the **training setup** (data arrives in stages). The two often occur together, but a task sequence can have no drift (each task is internally stationary), and a data stream can drift without being divided into tasks. When choosing a method, first ask which one it is.
- **Difference from [[Covariate Shift]]**: covariate shift specifically refers to the input marginal distribution $p(x)$ changing while $p(y\mid x)$ stays the same; concept drift usually means $p(y\mid x)$ changes too. HMNN's evolving-MNIST belongs to the latter (images unchanged, labeling rule changes).
- **Difference from online learning**: online learning cares about regret and single-pass efficiency; continual learning cares about the balance between **retention** and **forgetting** across stages.

## Related
- [[Bayesian Neural Network]] · [[Variational Inference]] · [[Hidden Markov Model]] · [[Covariate Shift]]
- [[Uncertainty Quantification]] · [[Kalman Filter]]

## Appears in
- [[Hidden Markov Neural Networks (HMNN)]] - argues for "allowing forgetting" rather than "preventing forgetting"; the contrast VCL = transition kernel taken as a Dirac delta is the cleanest entry point for understanding the value of the transition kernel. ⚠️ On its evolving-MNIST, HMNN(0.786)/Kurle(0.784)/seq BBP(0.780) are nearly tied; the real watershed lies between the two schools rather than in any particular method
- [[InnerLogic-Surg]] - continued pretraining from DINOv3 into the surgical domain; forgetting not measured, no natural-image replay

## Next
- [[Bayesian Neural Network]] - the most self-consistent path in continual learning: the posterior is naturally the prior for the next stage, and "how much to remember" becomes a distribution that can be written down rather than a regularization coefficient.
