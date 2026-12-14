---
type: concept
aliases:
  - CVAE
  - Conditional VAE
  - Conditional Variational Autoencoder
domains:
  - Surgery Robotics
  - Robotics
  - LLM & Deep Learning
tags: []
updated: 2026-06-08
sources: 1
---

**CVAE (Conditional Variational Autoencoder)** is a generative model that introduces a condition variable c into the VAE: the encoder `q(z|x,c)` compresses the input into a posterior distribution over the latent variable z, and the decoder `p(x|z,c)` reconstructs/generates x given the condition. It is trained with the ELBO (reconstruction term + KL regularization that pulls the posterior toward the prior). It can model a "multimodal output distribution under a given condition".

## Why It Matters

CVAE is the generative backbone of the [[ACT (Action Chunking with Transformers)]] policy ([[ACT-ALOHA - Action Chunking with Transformers]]): human demonstrations are naturally multimodal/noisy, and the CVAE uses a **style latent z** to absorb this diversity. The condition c is the current observation, and the output is an action chunk for the next k steps. During training, the encoder infers z from the action sequence; **at deployment, z is simply set to 0, the prior mean**, yielding deterministic, smooth action predictions. This design is a classic way for [[Behavior Cloning]] to handle multimodal demonstrations, and it also inspired later, more powerful multimodal action modeling such as [[Diffusion Policy]].

## Key Variants/Lineage

- **Action-generation CVAE (ACT)**: z is the style latent, c is the observation, the decoder is a [[Transformer]], and the output is an action chunk.
- **CVAE vs diffusion policy**: [[Diffusion Policy]] models multimodality through iterative denoising, which is more expressive but slower at inference; CVAE needs a single forward pass and takes the mean at deployment, making it simple and fast.
- **General CVAE**: used for conditional image generation, completion, etc., where the condition can be a class, attributes, or partial observations.

## vs.

- **vs. plain VAE**: a VAE is unconditional; a CVAE injects the condition c into both the encoder and the decoder, modeling the conditional distribution `p(x|c)`.
- **vs. deterministic [[Behavior Cloning]]**: deterministic BC "averages" multimodal demonstrations into invalid actions; CVAE separates the modes with a latent variable, and can still give a feasible solution when taking the mean at deployment.

## Related

- [[Action Chunking]]
- [[ACT (Action Chunking with Transformers)]]
- [[Behavior Cloning]]
- [[Imitation Learning]]
- [[Diffusion Policy]]
- [[Transformer]]
- [[World Model]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[ACT-ALOHA - Action Chunking with Transformers]]
