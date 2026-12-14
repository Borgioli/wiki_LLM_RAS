---
type: concept
aliases: [De Novo Protein Design]
domains: [Interview Prep]
tags: [concept, ai-for-bio, protein, generative-model]
updated: 2026-06-08
sources: 2
---
De Novo Protein Design refers to using generative models to directly design new proteins that do not exist in nature (such as binders, antibodies, enzymes, and scaffolds), without relying on known natural templates, and often conditioned on a specified target / epitope / function.

## Why It Matters
- It is the core wedge for antibody / binder drugs: it crosses from "predicting existing structures" to "generating entirely new molecules," directly underpinning [[Drug Discovery]].
- Two major lineages: the [[David Baker]] line ([[RFdiffusion]] / RFantibody, diffusion-based generation) and the DeepMind line ([[AlphaFold]] → AlphaProteo), which spawned [[Xaira Therapeutics]] and [[Latent Labs]] / [[Isomorphic Labs]], respectively.

## Variants / Lineages
- **Diffusion / structure generation**: [[RFdiffusion]] (backbone diffusion) + ProteinMPNN (sequence design); [[Latent Labs]] Latent-X (atom-level seq+struct co-sampling).
- **Generative PLM**: [[Profluent Bio]] ProGen3 performs design through sequence generation (see [[Protein Language Model]]).
- **Zero-shot antibody generation**: Chai-2 (~16% hit rate), Latent-X2, RFantibody.

## vs.
- Compared with structure prediction ([[AlphaFold]] predicts the structure of existing sequences): de novo design works in reverse, generating new sequences / structures that satisfy constraints: "AF3 is prediction, Chai-2 / RFdiffusion is generation."

## Related
- [[RFdiffusion]] · [[David Baker]] · [[Protein Language Model]] · [[Drug Discovery]]
- [[Xaira Therapeutics]] · [[Latent Labs]] · [[Profluent Bio]]
- [[AlphaFold]]
- [[AI Co-Scientist]]
- [[Vivek Natarajan]]

## Appears in
- [[AI for Bio 9 Companies Research]]
