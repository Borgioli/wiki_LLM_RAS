---
type: concept
aliases:
  - Parallel Masked Generative Transformer
  - Masked Generative Image Transformer
  - MaskGIT (Masked Generative Image Transformer)
domains:
  - LLM & Deep Learning
  - Surgery Robotics
tags: []
updated: 2026-06-08
sources: 2
---

**MaskGIT (Masked Generative Image Transformer, a parallel masked generative Transformer)** is a discrete token generation paradigm based on a bidirectional Transformer: during training, a random subset of tokens is masked and the model restores them in parallel (BERT-like); at inference, it starts from a fully masked state and runs **multiple iterations, each decoding in parallel the batch of tokens with the highest confidence**. Compared with autoregressive token-by-token generation, it needs far fewer steps and generates faster, and it is commonly applied to image/video tokens quantized by a [[VQ-VAE]].

## Why It Matters

In [[SurgWM (Surgical Vision World Model)]], MaskGIT serves as the **dynamics model**: conditioned on the latent actions provided by the [[Latent Action Model]], it uses parallel masked decoding to generate the discrete tokens of subsequent video frames, which are then decoded back to pixels by the [[VQ-VAE]]. This makes the world model much faster than purely autoregressive video generation without sacrificing too much quality, which is attractive for real-time surgical prediction. The same paradigm is used by the [[Genie]] series for video dynamics.

## Variants / Lineage

- **Original MaskGIT**: used for image generation (Google, 2022).
- **Video/world model dynamics**: [[Genie]] and [[SurgWM (Surgical Vision World Model)]] use it as a token-level dynamics predictor.

## vs.

- **vs. autoregressive Transformer**: autoregressive models generate token by token, which is serial and slow; MaskGIT generates many tokens in parallel over only a few iterations.
- **vs. [[Denoising Diffusion Probabilistic Models (DDPM)]]**: DDPM denoises in continuous pixel/latent space; MaskGIT performs mask filling in discrete token space, and can be viewed as a discrete version of iterative refinement.

## Related

- [[VQ-VAE]]
- [[Latent Action Model]]
- [[Genie]]
- [[World Model]]
- [[Denoising Diffusion Probabilistic Models (DDPM)]]
- [[SurgWM (Surgical Vision World Model)]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[Surgical Vision World Model (SurgWM)]]
