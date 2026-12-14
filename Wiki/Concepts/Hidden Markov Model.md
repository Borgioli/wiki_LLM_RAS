---
type: concept
aliases: [Hidden Markov Model, HMM, Factorial HMM, FHMM, Factorial Hidden Markov Model, State-Space Model]
domains: [Surgery Robotics, Robotics, Qualifying Exam]
tags: [concept, state-estimation, sequence-model, bayesian, filtering]
updated: 2026-09-22
sources: 1
---
A **Hidden Markov Model (HMM)** is a bivariate process: an unobservable Markov chain $(W_t)$ (the hidden process) and a sequence of observations $(D_t)$ (the observation process), where $D_t$, given $W_t$ at the same time step, is conditionally independent of everything else. Only three things are needed to define an HMM: the **initial distribution** $\lambda_0$, the **transition kernel** $p(W_{t-1},\cdot)$, and the **emission distribution** $g(W_t,D_t)$.

## Why it matters / Motivation

- **What problem it solves / where it comes from**: In sequence data, "the quantity we want to know" is usually invisible (a speaker's phonemes, the state of a cell, a robot's pose), and all we can see is a noisy projection of it. The HMM gives a minimal set of assumptions (first-order Markov + conditionally independent emissions) under which **filtering** ($W_t\mid D_{1:t}$), **smoothing** ($W_t\mid D_{1:T}$), and the **likelihood** can all be computed with forward/backward recursions in time **linear in $T$**.
- **What would happen if it disappeared** (counterfactual): [[Kalman Filter]] would lose the general framework it specializes -- the KF is precisely exact filtering on a "linear-Gaussian HMM"; particle filters, the forward-backward algorithm, and Viterbi would also lose their common language. More practically, the move of "modeling something unobservable as a hidden state evolving over time" would lose its ready-made inference machinery, and every new model would have to be derived from scratch.

## Prerequisites
- **Markov chain** → **conditional independence / Bayes' theorem** → (this concept) → [[Kalman Filter]]

Why the order cannot be reversed: all of the HMM's algorithmic efficiency comes from those two independence assumptions -- the transition depends only on the previous step, and the emission depends only on the current hidden state. Without first thoroughly digesting these two, the forward recursion $\pi_t=C_tP\pi_{t-1}$ looks like a trick rather than a direct consequence of the independence assumptions. Conversely, people who learn the KF before the HMM often mistakenly believe that "the state must be a continuous vector and must be Gaussian."

## Variants / Lineage
- **Discrete-state HMM**: the classical form (speech recognition, computational biology). Forward-backward + Baum-Welch (EM).
- **Linear-Gaussian = [[Kalman Filter]]**: the state is continuous, transition and emission are linear-Gaussian, and the filtering recursion has a closed form.
- **Factorial HMM (FHMM)** (Ghahramani & Jordan, 1997): the hidden state is split into multiple parallel chains that **evolve independently**, $p(W_{t-1},W_t)=\prod_v p^v(W^v_{t-1},W^v_t)$. The motivation is purely computational tractability -- the joint state space grows exponentially with the number of chains, and factorization brings it back down to linear.
- **Weights as the hidden state**: [[Hidden Markov Neural Networks (HMNN)|HMNN]] maps each chain of the FHMM to **one weight of a neural network**, and the emission distribution is the network itself, so "training" becomes "filtering".
- **Deep state-space models**: [[Recurrent State Space Model (RSSM)]] ([[PlaNet - Learning Latent Dynamics for Planning from Pixels|PlaNet]]) and others replace the transition and emission with neural networks and use [[Variational Inference]] in place of the exact recursion.

## vs.
- **Difference from [[Markov Decision Process (MDP)]]**: **the most easily confused**. An HMM has no actions and no rewards; it is purely a modeling/inference problem. An MDP has actions and rewards; it is a decision-making problem. Stacking the two gives a [[Partially Observable MDP (POMDP)]].
- **Difference from RNN / Transformer**: the hidden state of an HMM is a **distribution** (with explicit uncertainty), and the transition is a probability kernel; the hidden state of an RNN is a deterministic vector. The reason [[Recurrent State Space Model (RSSM)]] needs two paths, a "deterministic path + stochastic path", is precisely that each side is half right.
- **Difference from [[Kalman Filter]]**: the KF is a special case of the HMM (linear-Gaussian), not a parallel concept.

## Related
- [[Kalman Filter]] · [[Variational Inference]] · [[Bayesian Neural Network]] · [[Partially Observable MDP (POMDP)]]
- [[Recurrent State Space Model (RSSM)]] · [[Markov Decision Process (MDP)]] · [[Continual Learning]]

## Appears in
- [[Hidden Markov Neural Networks (HMNN)]] -- the hidden state is taken to be the network weights and the emission distribution to be the network itself; the factorization assumption (FHMM) is the key to keeping $|V|$-dimensional inference from blowing up, and the paper also rules out SMC on the grounds of the curse of dimensionality

## Next
- [[Kalman Filter]] -- the one special case of the HMM with a closed-form solution, and also the least effortful entry point for understanding the two steps, predict/correct.
