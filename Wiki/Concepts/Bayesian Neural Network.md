---
type: concept
aliases: [Bayesian Neural Network, BNN, Bayes by Backprop, BBP, Weight Uncertainty]
domains: [Surgery Robotics, LLM & Deep Learning]
tags: [concept, uncertainty, variational-inference, regularization]
updated: 2026-09-22
sources: 1
---
A **Bayesian Neural Network (BNN)** does not learn a single set of **point-estimate** weights $W$, but rather a **distribution** over the weights, $p(W\mid D)$; at prediction time it integrates over this distribution (in practice, by sampling multiple sets of weights and averaging), thereby obtaining both the prediction and its uncertainty. Since the exact posterior is intractable for any nonlinear network, BNNs are essentially a family of answers to the question "what should we use to approximate $p(W\mid D)$?".

## Why It Matters / Motivation

- **What problem it solves / where it comes from**: The softmax probabilities of an ordinary network are a distribution over **classes**, not a measure of "do I actually know this one or not" - the network will still produce high-confidence outputs in regions where training data is sparse. BNNs move the uncertainty from the output layer to the **parameters**, so that an "unseen input" manifests as mutually contradictory predictions from different sampled weight sets, i.e., high variance.
- **What would happen if it disappeared** (counterfactual): [[Uncertainty Quantification]] would be left with only approximate methods such as ensembles, MC-Dropout, and conformal prediction; and modeling approaches like [[Hidden Markov Neural Networks (HMNN)|HMNN]], which "treat the weights as a stochastic process evolving over time", would lose their foundation outright - without a weight distribution, there is nothing for a transition kernel to push forward. The BNN posterior is also the only route to interpreting **regularization** as a prior: $L_2$ regularization is equivalent to MAP under a Gaussian prior, an equality that is merely a coincidence from the point-estimate perspective.

## Prerequisites
- [[Backpropagation]] → [[Variational Inference]] → (this concept)

Why the order cannot be reversed: the feasibility of BNNs depends entirely on whether **variational approximation + reparameterization** can turn "taking gradients with respect to a distribution" back into "taking gradients with respect to a deterministic transformation". Only after understanding the ELBO and reparameterization in VI will Bayes by Backprop appear trivial (it is almost a textbook application of VI); conversely, if you look at the BNN algorithm first, you may mistake those sampling steps for some kind of heuristic.

## Variants / Lineage
- **Bayes by Backprop** (Blundell et al., 2015): the mainstream starting point. The variational family is a diagonal Gaussian (or with a scale mixture Gaussian prior), and the reparameterization $W=\mu+\sigma\odot\epsilon$ is used for unbiased, low-variance gradient estimation. It is the common baseline for the other variants on this page.
- **variational DropConnect** (proposed by [[Hidden Markov Neural Networks (HMNN)|HMNN]]): changes the variational family to a two-component Gaussian mixture with **shared variance and the mean zeroed with probability $1-\gamma^v$**, $W^v=\eta^v m^v+\xi^v s^v$ (Bernoulli × Normal). The novelty is that regularization is induced by **the choice of variational approximation itself**, rather than by bolting on a [[Dropout|DropConnect]] layer. $\gamma^v$ must be fixed and cannot be learned.
- **Time-varying weights (Bayesian filtering perspective)**: promotes $W$ from a "parameter to be estimated" to a "hidden state process", and recursively tracks $p(W_t\mid D_{1:t})$ using [[Kalman Filter|filtering]]. [[Hidden Markov Neural Networks (HMNN)|HMNN]] is the representative of this branch; AdaBayes (Aitchison 2018) uses Kalman-style updates but **does not model the change of weights over time**.
- **MC-Dropout / deep ensembles**: cheap approximate substitutes. The former interprets inference-time dropout as variational approximation (Gal & Ghahramani 2016), while the latter simply trains N networks. Both are common in engineering practice, but neither gives an explicit $q(W)$.

## vs.
- **Difference from [[Variational Autoencoder (VAE)]]**: **the most easily confused**. Both use the same ELBO + reparameterization machinery, but apply it to opposite objects - a VAE performs variational inference over the **latent variable** $z$ **of each data point** (the weights remain point estimates), whereas a BNN performs variational inference over the **weights** $W$ **shared by all the data** (there are no per-sample latent variables). "What is random" is the dividing line.
- **Difference from [[Uncertainty Quantification]]**: UQ is the demand (a confidence measure usable for downstream decisions is needed), and BNN is one implementation on the supply side. UQ also includes paths unrelated to Bayesian methods, such as calibration, OOD detection, and conformal prediction.
- **Difference from [[Dropout]]**: Dropout is a pure regularization technique that is turned off at inference; the randomness in a BNN is **the posterior itself** and must be retained at inference (otherwise it degenerates back to a point estimate).

## Related
- [[Variational Inference]] · [[Uncertainty Quantification]] · [[Kalman Filter]] · [[Hidden Markov Model]]
- [[Dropout]] · [[Variational Autoencoder (VAE)]] · [[Continual Learning]]

## Appears in
- [[Hidden Markov Neural Networks (HMNN)]] - promotes the BNN weights to the hidden state of an FHMM, and presents the sequential counterpart of Bayes by Backprop along with variational DropConnect

## Next
- [[Continual Learning]] - the most natural application setting for BNNs: the posterior can naturally serve as the prior for the next stage, which is precisely the common starting point of VCL and HMNN.
