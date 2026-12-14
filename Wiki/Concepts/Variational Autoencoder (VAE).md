---
type: concept
aliases:
  - VAE
  - Variational Autoencoder
domains:
  - LLM & Deep Learning
  - Robotics
  - Surgery Robotics
tags: [concept, generative-model, latent-variable, representation]
updated: 2026-09-22
sources: 8
---

A **VAE (Variational Autoencoder)** uses an encoder $q_\phi(z\mid x)$ to compress the input into a **distribution** over latent variables (rather than a single point), and a decoder $p_\theta(x\mid z)$ to reconstruct $x$ from a sampled $z$. The training objective is the evidence lower bound (ELBO):

$$\mathcal{L} = \underbrace{\mathbb{E}_{q_\phi(z\mid x)}[\log p_\theta(x\mid z)]}_{\text{reconstruction}} - \underbrace{D_{\mathrm{KL}}\big(q_\phi(z\mid x)\,\|\,p(z)\big)}_{\text{regularization}}$$

## Why it matters

**This is where the term "latent space" acquired a definite meaning in deep learning.** An ordinary autoencoder also has an intermediate layer, but that space comes with no structural guarantees — interpolating between two codes may decode into garbage. The KL term of a VAE pulls the posterior toward the prior (usually $\mathcal{N}(0,I)$), so the latent space becomes **continuous, sampleable and interpolable**: draw any $z$ from the prior and decode it, and you get a plausible sample rather than noise.

**Counterfactual**: without this building block of "compress into a well-behaved low-dimensional distribution and then decode back", a large part of this vault would simply collapse —

- The word "latent" in [[Latent Video Diffusion]] refers precisely to the 4–8× spatial compression provided by the VAE; the diffusion process itself is not responsible for dimensionality reduction.
- The stochastic latent component of the [[Recurrent State Space Model (RSSM)]], and the entire training objective of [[PlaNet - Learning Latent Dynamics for Planning from Pixels|PlaNet]] / [[Dreamer]], are variants of the ELBO.
- [[CVAE]] is the VAE with conditioning added, and [[VQ-VAE]] is the VAE with the continuous latent space swapped for a discrete codebook — both are built on it.
- [[ACT (Action Chunking with Transformers)]] uses a style latent to absorb the multimodality of human demonstrations, relying precisely on the VAE-style reading that "latent variables carry the unobservable variation".

## Prerequisites

- [[Embedding]] → [[Self-Supervised Learning]] → (this concept)

[[Embedding]] provides the premise that "dense vectors can carry semantics", and [[Self-Supervised Learning]] provides the paradigm that "reconstructing oneself can serve as the training signal". **The real barrier is on the mathematical side**: the ELBO is a variational lower bound on the intractable $\log p(x)$, and the reparameterization trick ($z = \mu + \sigma\odot\epsilon$) is the key to making the sampling step backpropagatable. Without understanding these two points, one will mistake the KL term for an arbitrarily added regularizer, when in fact it is a term that necessarily appears in the derivation of the lower bound.

## Variants / Lineage

| Variant | What changed | Cost / Benefit |
|---|---|---|
| **β-VAE** | KL term weighted by $\beta>1$ | Gains disentangled representations at the expense of reconstruction fidelity |
| **[[CVAE]]** | Both encoder and decoder accept a condition $c$ | Models $p(x\mid c)$; it is the generative backbone of [[ACT (Action Chunking with Transformers)]] |
| **[[VQ-VAE]]** | Latent space replaced by a finite codebook + nearest-neighbor quantization | Yields discrete tokens that can feed a [[Transformer]] / [[MaskGIT]]; but introduces the risk of codebook collapse |
| **VAE-as-tokenizer** | Used only for compression, with generation left to another model | Standard practice in Stable Diffusion / [[Latent Video Diffusion]] |
| **Sequential VAE (the RSSM family)** | Latent variables transition over time | The probabilistic form of [[Latent Dynamics]] |

⚠️ **Posterior collapse**: when the decoder is too powerful, $q_\phi(z\mid x)$ degenerates into the prior, $z$ is ignored entirely, and the model becomes an unconditional generator. This and the [[Representation Collapse]] faced by [[JEPA (Joint Embedding Predictive Architecture)]] are two different failures — in the former the latent variables lose their information content, while in the latter the representations lose their discriminability.

## vs.

- **vs. ordinary autoencoder**: an AE learns a deterministic code and only guarantees that it "can reconstruct"; a VAE learns a distribution and additionally guarantees that "the latent space can be sampled". The difference lies not in the architecture but in that KL term in the loss.
- **vs. [[Denoising Diffusion Probabilistic Models (DDPM)]]**: both can be viewed as latent variable models, but a VAE goes from $x$ to $z$ in **one step**, whereas diffusion adds noise gradually over **thousands of steps**. The costs are symmetric — a VAE samples in a single forward pass but its samples tend to be blurry, while diffusion samples are sharp but expensive to generate. In practice the two are often chained: the VAE reduces dimensionality, and diffusion generates in the compressed space.
- **vs. GAN**: a GAN has no encoder and no likelihood, only a discriminator that forces realism; a VAE has an explicit (lower-bound) likelihood and an inference network, and trains stably but tends to be blurry. "Blur vs. collapse" has long been the division of labor between these two lines.
- **vs. [[JEPA (Joint Embedding Predictive Architecture)]]**: **this is the contrast most worth thinking through**. A VAE places the loss on **reconstruction** and is therefore forced to encode every pixel detail; JEPA does away with reconstruction altogether and computes the prediction error only in representation space. JEPA thus escapes the problem of "wasting capacity on modeling the jitter of tree leaves", at the cost of losing reconstruction as an anchor against collapse.

## Related

- [[Variational Inference]] — the parent method: the VAE loss is the special case of the ELBO under the structure of "one latent variable per data point" (the two aliases `ELBO` / `evidence lower bound` were moved to that page on 2026-09-22; before that, no page linked to them)
- [[Bayesian Neural Network]] — the same ELBO + reparameterization, but performing inference over **weights** rather than per-sample latent variables
- [[CVAE]] · [[VQ-VAE]] — the two direct descendants
- [[Latent Dynamics]] · [[Recurrent State Space Model (RSSM)]] · [[Dreamer]] — the sequential forms
- [[Latent Video Diffusion]] — the largest arena for its use as a compressor
- [[Embedding]] · [[Representation Learning]] · [[Self-Supervised Learning]]
- [[Uncertainty Quantification]] — posterior variance is one of the earliest implementations of "the model knows it is uncertain"

## Appears in

- [[Hidden Markov Neural Networks (HMNN)]] — the reverse usage: the same reparameterization tool, but with the latent variables taken to be the network weights rather than a per-sample latent; it is the best contrast for clarifying the line of "what is random"
- [[World Models (Ha & Schmidhuber)]]
- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]]
- [[DreamerV3 - Mastering Diverse Domains through World Models]]
- [[ACT-ALOHA - Action Chunking with Transformers]]
- [[Genie - Generative Interactive Environments]]
- [[QE Neural Networks - Week 6]] — ECE/CS 559 Fall 2026 Week 6: from autoencoders to VAEs (reparameterization / ELBO)

## Next

- [[VQ-VAE]] — the discretization branch, and also the starting point of the whole action-free line of [[Genie]] / [[Latent Action Model]].
- [[Latent Video Diffusion]] — the concrete realization of the contemporary standard combination of "VAE dimensionality reduction + diffusion generation".
- [[JEPA (Joint Embedding Predictive Architecture)]] — the opposing position: what is gained and what is lost once reconstruction is removed.
