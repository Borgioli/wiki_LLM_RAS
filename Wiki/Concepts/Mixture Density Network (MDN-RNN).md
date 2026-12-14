---
type: concept
aliases:
  - MDN-RNN
  - Mixture Density Network
  - MDN
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-06-23
sources: 1
---

A **Mixture Density Network (MDN)** is a class of architectures in which a neural network outputs the **parameters of a Gaussian mixture distribution** (the mean, variance, and mixture weight of each component) rather than a point estimate (Bishop, 1994). An **MDN-RNN** attaches it to the output layer of an RNN (LSTM) to model **stochastic, multimodal time series**. In [[World Models (Ha & Schmidhuber)|World Models (2018)]], it is the M module, which predicts the probability distribution $P(z_{t+1}\mid a_t, z_t, h_t)$ of the next latent $z_{t+1}$.

## Why It Matters

Real environments are stochastic and multimodal: whether a monster "decides" to fire or stay still requires multiple modes in a mixture distribution to express a fork such as "either fire or don't fire", which a single Gaussian cannot express. MDN-RNN gives the world model a **probabilistic premonition** of the future and controls sampling randomness through the **temperature $\tau$** knob. This is the core weapon of [[World Models (Ha & Schmidhuber)|World Models]] against model exploitation (training a more robust policy inside a noisier dream). It is the spiritual predecessor of the stochastic latent variable in the [[Recurrent State Space Model (RSSM)]].

## Variants / Lineage

- **SketchRNN (Ha & Eck, 2017)** / **Graves (2013) handwriting generation**: precedents for MDN-RNN in sequence generation; the M module of World Models borrows their temperature sampling directly.
- **RSSM stochastic latent variable**: [[PlaNet]] / [[Dreamer]] upgrade the idea of "a distribution rather than a point estimate" into a jointly trained latent state with a deterministic $h$ + a stochastic $z$.
- **Discrete tokens + autoregressive Transformer** (IRIS / STORM): replace the LSTM with a more powerful sequence model, and replace the Gaussian mixture with discretization.

## vs.

- **vs. deterministic RNN prediction**: a deterministic RNN bets on a single future, and in stochastic/multimodal environments it averages everything into a blur; an MDN explicitly models multiple modes.
- **vs. [[Recurrent State Space Model (RSSM)]]**: in MDN-RNN, V (the VAE) and M are trained separately; RSSM welds representation and stochastic dynamics into one jointly optimized latent state model.

## Related

- [[World Model]]
- [[Recurrent State Space Model (RSSM)]]
- [[Latent Dynamics]]
- [[Negative Log-Likelihood]]
- [[David Ha]]
- [[Jürgen Schmidhuber]]

## Appears in

- [[World Models (Ha & Schmidhuber)]]
