---
type: concept
aliases: [Protein Language Model, PLM]
domains: [LLM & Deep Learning, Interview Prep]
tags: [concept, ai-for-bio, foundation-model, protein]
updated: 2026-06-08
sources: 1
---
A Protein Language Model (PLM) treats amino acid sequences as a "language" and uses a Transformer with self-supervised pretraining on massive numbers of protein sequences to learn evolutionary / structural / functional representations of proteins, which can be used to generate new sequences, predict properties, or serve as a prior for downstream design.

## Why it matters
- Protein sequences are natural sequences of discrete tokens, and PLMs carry the NLP paradigm of scaling + self-supervision over to biology, becoming the infrastructure layer for [[De Novo Protein Design]] and [[Drug Discovery]] (a class of biological [[Foundation Model]]).
- However, public sequences have "hit a wall": the training data is severely biased (e.g. 68% of SRA sequences come from only 5 species), and proprietary wet-lab / biodiversity data has become the new moat.

## Variants / lineage
- **ESM family** (Meta FAIR → EvolutionaryScale ESM3): joint reasoning over sequence + structure + function.
- **ProGen family** ([[Profluent Bio]] ProGen3, 46B parameters): autoregressive generative PLMs that drive usable outputs such as OpenCRISPR-1.
- **EDEN** ([[Basecamp Research]], GPT-4 scale): an evolutionary FM that bets on a proprietary biodiversity corpus.

## vs.
- Compared with [[AlphaFold]] / [[RFdiffusion]] (structure / diffusion approaches): PLMs are sequence-centric and can generate from sequence alone, whereas structure models explicitly model 3D geometry; the two are often combined (PLM generates sequences + structure model validates them).

## Related
- [[Foundation Model]] · [[De Novo Protein Design]] · [[Drug Discovery]]
- [[Profluent Bio]] · [[Basecamp Research]]

## Appears in
- [[AI for Bio 9 Companies Research]]
