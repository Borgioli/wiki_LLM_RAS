---
type: entity
category: system
aliases: [RFdiffusion, RF diffusion]
domains: [Interview Prep]
tags: [entity, ai-for-bio, de-novo-protein, diffusion-model]
updated: 2026-06-08
sources: 1
---
A diffusion-based generative model for protein structure design developed by [[David Baker]]'s lab (UW IPD) (Nature 2023). It is a representative method of [[De Novo Protein Design]] and also the core of [[Xaira Therapeutics]]' technology lineage.

## Key facts
- **Method**: performs denoising diffusion on the RoseTTAFold structural backbone, generating new protein backbones directly from noise; often paired with ProteinMPNN (sequence design) + structure prediction validation for end-to-end de novo design of binders / scaffolds.
- **Lineage**: the Baker line (RFdiffusion → RFantibody, Nature 2025) and the DeepMind line [[AlphaFold]] stand as the two major routes in AI protein design; [[Latent Labs]]' Latent-X is ~10× faster than RFdiffusion on mini-binder benchmarks.
- **Commercialization**: [[Xaira Therapeutics]] uses RFdiffusion / RFantibody + ProteinMPNN as the core of its generative design platform, which is the technology wedge behind its $1B entry.

## Related
- [[David Baker]] — head of the lab where the model originated
- [[De Novo Protein Design]] — the method paradigm it belongs to
- [[Xaira Therapeutics]] — vehicle for commercialization
- [[AlphaFold]] · [[Latent Labs]] — comparison / competitors

## Appears in
- [[AI for Bio 9 Companies Research]]
