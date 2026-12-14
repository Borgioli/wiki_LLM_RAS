---
type: source
aliases:
  - SurgWM Source Card
  - SurgWM
  - SurgWM (Surgical Vision World Model)
domains: [Surgery Robotics]
source_path: "[[Notes_Surgical Vision World Model]]"
authors: Saurabh Koju, Saurav Bastola, Prashant Shrestha, Sanskar Amgain, Yash Raj Shrestha, Rudra P. K. Poudel, Binod Bhattarai
venue: MICCAI 2025 Workshop on Data Engineering in Medical Imaging (arXiv:2503.02904)
date: 2025-09-26
tags: [world-model, surgical-robotics, action-free, latent-action, genie-architecture, maskgit]
updated: 2026-11-20
---
## TL;DR

The first work to transfer the [[Genie]] paradigm of "inferring latent actions from unlabeled video" to the surgical domain. Three-module architecture: VQ-VAE Video Tokenizer + Latent Action Model (LAM) + MaskGIT Dynamics Model. Trained on SurgToolLoc-2022 videos without kinematic annotations, it can generate 9 subsequent frames; with only 12 latent action tokens, the LAM yields a controllability difference of about 2 dB PSNR. It is a foundational PoC for action-free surgical world models, but its visual fidelity (PSNR ~17 dB, 120×180) has been substantially surpassed by the concurrent Cosmos-H.

## Key Contributions / Claims

- The first surgical world model with no action supervision at all, introducing the latent action inference paradigm to the surgical domain
- A unified three-stage ST-Transformer framework (Tokenizer + LAM + Dynamics); the architectural prototype comes from [[Genie]]
- The LAM is essentially an unsupervised [[Inverse Dynamics Model (IDM)]] (looking at adjacent frames to infer backwards the inter-frame latent action), requiring no kinematic annotations
- A momentum-updated codebook replaces the standard VQ alignment loss

## Involves

- Entities: [[University of Aberdeen]] · [[Toshiba Europe]] · [[Genie]]
- Concepts: [[Surgical World Models]] · [[Latent Action Model]] · [[Inverse Dynamics Model (IDM)]] · [[VQ-VAE]] · [[MaskGIT]] · [[Action-Free Training]] · [[World Model]] · [[Surgical Phase Recognition]] · [[SurgToolLoc Dataset]]

## Related sources

- [[Cosmos-H-Surgical]] · [[Towards Suturing World Models]] · [[Notes - Predictive Latent World Models]]
- [[SurgCast]] — also a surgical video world model, but it takes an **explicit structural interface** (predicting the instrument skeleton) rather than action-free / latent action; the two are opposite poles on "where actions and structure come from"
- [[SurgTransfer - Multi-Step Latent Action Modeling for Action Transfer|SurgTransfer]] — **follow-up work from the same group** (2026-11): discrete LAM → continuous multi-step LAM, MaskGIT → SVD multi-frame dynamics, advancing the problem from generation to cross-scene action transfer

> See the original text for details.
> (2026-07-14 lint: this card merges the former [[SurgWM]] entity page with a duplicate source card (deleted); the aliases SurgWM / SurgWM (Surgical Vision World Model) are consolidated here, and all existing inbound links resolve to this card.)
