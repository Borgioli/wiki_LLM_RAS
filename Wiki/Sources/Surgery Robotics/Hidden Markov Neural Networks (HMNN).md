---
type: source
aliases:
  - HMNN
  - Hidden Markov Neural Networks
  - Rimella Whiteley HMNN
domains: [Surgery Robotics]
source_path: "[[Notes_Hidden Markov Neural Networks (HMNN)]]"
authors: Lorenzo Rimella, Nick Whiteley
venue: arXiv preprint 2004.06963 (v1 2020-04-15, v3 2025-01-16; no journal-ref marked in the PDF)
date: 2025-01-16
tags: [bayesian-neural-network, hidden-markov-model, variational-inference, bayesian-filtering, continual-learning, concept-drift, uncertainty-quantification, plwm-background]
updated: 2026-09-22
---
## TL;DR
Rimella (Torino) and Whiteley (Bristol) treat **each weight of a feedforward network as a hidden state of a [[Hidden Markov Model|Factorial HMM]]** and the data available at each time step as the observation, so that "training the network" becomes "**filtering** the weights" -- computing the time-varying posterior $\pi_t=p(W_t\mid D_{1:t})$. This recursion is intractable for any nonlinear network, so it is approximated by a **sequential [[Variational Inference|variational approximation]]** $\tilde\pi_t:=\mathcal V_{\mathcal Q}C_tP\tilde\pi_{t-1}$: the previous step's variational approximation is pushed one step forward through a **stochastic transition kernel** to serve as an "evolved prior", then corrected with the new data and projected back onto the variational family (i.e., assumed density filtering). Algorithmically, this is the sequential counterpart of Bayes by Backprop. A by-product is **variational DropConnect**: replacing the variational family with a two-component Gaussian mixture with "shared variance, mean set to zero with probability $1-\gamma^v$", which amounts to moving [[Dropout|DropConnect]] into the **very definition** of the variational approximation. The experiments all use small MLPs, but the conclusion is clear: on evolving-MNIST, where the labeling rule drifts back and forth, it beats EWC/VCL, pointing to a claim that runs counter to the continual learning mainstream -- **when drift is an intrinsic property of the generative process, "allowing forgetting" is the right objective**.

## Key Contributions / Claims
- **Weights as hidden states**: the transition kernel factorizes over weights, $p(W_{t-1},W_t)=\prod_v p^v(W_{t-1}^v,W_t^v)$, placing the model in the class of Factorial HMMs. This assumption is made not for brevity but for tractability -- the paper also points out that taking the particle filtering (SMC) route would run into the curse of dimensionality and is "not feasible even for simple network architectures".
- **All temporal structure is packed into a single substitution in the ELBO**: the object the KL term compares against changes from a fixed prior to $P\tilde\pi_{t-1}$ (the previous posterior propagated forward through the transition kernel). Setting the transition kernel to a Dirac delta reduces the method to VCL -- which makes VCL a clean control for understanding "what the transition kernel buys".
- **Transition kernel = an explicit forgetting knob**: a scale-mixture Gaussian $(\phi,\alpha,\sigma,c,\mu)$, where the mean term $\mu+\alpha(W_{t-1}-\mu)$ is an AR(1)/OU-style shrinkage; $\sigma$ is the big-jump and $\sigma/c$ the small-jump standard deviation, and $\phi$ multiplies the **big-jump** component. The authors spell out the trade-off: a kernel that is too conservative cannot learn new data, while one that is too flexible forgets all old knowledge.
- **variational DropConnect**: $q_\theta^v=\gamma^v\mathcal N(m^v,(s^v)^2)+(1-\gamma^v)\mathcal N(0,(s^v)^2)$, reparameterized as $W^v=\eta^v m^v+\xi^v s^v$ (Bernoulli × Normal). $\gamma^v$ **must be fixed and not learnable** (otherwise the distribution of $\epsilon$ depends on a learnable parameter and the gradient derivation breaks down).
- **Numbers**: MNIST $\gamma^v=0.25$ → 0.9838 vs BBP ($\gamma^v=1$) 0.9814 (best-run basis); time-averaged accuracy on evolving-MNIST: HMNN 0.786 / Kurle 0.784 / seq BBP 0.780 / EWC 0.760 / VCL 0.744 / full-data BBP 0.503. ⚠️ **The top three are nearly tied** -- the real watershed lies between the "anti-forgetting camp" and the "forgetting-allowed camp", not in HMNN winning on its own.
- **Waving-flag video one-step-ahead**: $M$ = 0.1891 (HMNN) < 0.1932 (BBP) < 0.2063 (DropConnect) < 0.2080 (LSTM) < 0.2162 (trivial). Qualitatively more important: LSTM/DropConnect, which lack [[Uncertainty Quantification|UQ]], overfit the sliding window and degenerate into copying the previous frame, whereas HMNN produces blur where change is expected. The authors word this causal link as *probably due to*, and no ablation was done.
- **Limitations acknowledged by the authors**: no theoretical guarantee on the rate at which approximation error accumulates; no smoothing (so hyperparameters can only be searched by hand, and the EM route is blocked); architectures go no further than MLPs; not a single experiment runs on a real, naturally occurring non-stationary data stream.

## Involves
- Entities: [[University of Bristol]]
- Concepts: [[Bayesian Neural Network]] · [[Hidden Markov Model]] · [[Variational Inference]] · [[Continual Learning]] · [[Kalman Filter]] · [[Uncertainty Quantification]] · [[Dropout]] · [[Variational Autoencoder (VAE)]] · [[Covariate Shift]]

## Related sources
- [[PlaNet - Learning Latent Dynamics for Planning from Pixels]] -- **the most valuable comparison**: the same predict/correct variational filtering mathematics, but PlaNet applies it to the **hidden state** (with fixed weights), while HMNN applies it to the **weights** (with no hidden state). Reading the two side by side draws a clear line between "what is a state and what is a parameter".
- [[DDPM - Denoising Diffusion Probabilistic Models]] -- shares the toolchain of variational lower bound + reparameterization gradient
- [[Notes - Predictive Latent World Models]] -- survey of this domain
- [[_PLWM (subtopic)]] -- the subtopic it belongs to (this paper is a side-branch supplement and is not among the 30 papers of the introductory roadmap)

> For the derivation of the filtering operators, the full transcription of Eq.(1)–(17), the complete hyperparameter settings of the five experiment groups, and the 7 manually curated Relevant Citations, see the raw notes. alphaxiv has not generated an overview for this paper; the notes are based entirely on the PDF.
