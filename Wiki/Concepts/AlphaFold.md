---
type: concept
aliases:
  - AlphaFold
  - AlphaFold 3
  - AF3
domains: [LLM & Deep Learning, Interview Prep]
tags:
  - concept
  - structural-biology
  - foundation-model
  - DeepMind
updated: 2026-08-03
sources: 3
---

A family of foundation models for protein structure prediction developed by [[Google DeepMind]]. In 2020, AF2 surpassed traditional experimental accuracy for the first time at CASP14; in 2024, AF3 extended to multimodal inputs such as small-molecule ligands, antibodies and nucleic acids, becoming core infrastructure for computational drug discovery.

## Why It Matters

- **AF2** (2020): introduced Evoformer + Structure Module, predicting all-atom coordinates end to end from an MSA
- **AF3** (2024): switched to a Diffusion decoder that handles protein-small molecule-nucleic acid complexes in a unified way, covering drug docking scenarios
- Spurred a wave of structure prediction / protein design companies: [[Isomorphic Labs]] (a drug discovery company spun out of DeepMind) and [[Chai Discovery]] (an independent structure prediction startup). Note that [[Xaira Therapeutics]] belongs to [[David Baker]]'s [[RFdiffusion]] lineage (de novo design), **not** the AlphaFold lineage -- see the distinction between the two major lineages in [[De Novo Protein Design]].


## Prerequisites

- [[Transformer]] → [[Denoising Diffusion Probabilistic Models (DDPM)]] → (this concept)

The two prerequisites correspond to two generations of architecture: AF2's Evoformer is a member of the Transformer family, while AF3 switched to a diffusion decoder to handle protein-small molecule-nucleic acid complexes in a unified way. **This lineage is itself a piece of evidence** -- general-purpose generative architectures can be carried straight into structural biology without having to build something separate.

## Variants / Lineage

| Version | Year | Core Innovation |
|---|---|---|
| AlphaFold 1 | 2018 | Distance matrix prediction |
| AlphaFold 2 | 2020 | Evoformer + MSA + recycling |
| AlphaFold 3 | 2024 | Diffusion decoder, multimodal ligands |
| AlphaFold Server | 2024 | Open web inference |

## vs. Adjacent Concepts

| | AlphaFold | [[World Model]] | [[Diffusion Policy]] |
|---|---|---|---|
| Output | 3D structure coordinates | Future states | Action sequences |
| Modality | Sequence + MSA | Video / sensors | Trajectories |
| Role of Diffusion | AF3 decoder | Generative backbone | Policy network |

## Related

- [[Google DeepMind]]
- [[Demis Hassabis]]
- [[Isomorphic Labs]]
- [[Chai Discovery]]
- [[Daphne Koller]]
- [[De Novo Protein Design]]
- [[David Baker]] — competing lineage (de novo design / RFdiffusion)
- [[Flow Matching]]
- [[Diffusion Policy]]
- [[AI Co-Scientist]]
- [[Med-PaLM]]
- [[Vivek Natarajan]]

## Appears in

- [[AI for Bio 9 Companies Research]]

## Next

- [[Drug Discovery]] -- the downstream industry: the technical starting point for companies such as [[Isomorphic Labs]].
- [[De Novo Protein Design]] -- ⚠️ mind the lineage distinction: [[Xaira Therapeutics]] belongs to [[David Baker]]'s [[RFdiffusion]] branch (design from scratch), **not** the AlphaFold branch (structure prediction).
- [[Foundation Model]] -- look back at where it sits in the paradigm: domain data + general-purpose architecture + scale.
