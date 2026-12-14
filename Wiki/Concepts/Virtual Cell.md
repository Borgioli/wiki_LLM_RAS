---
type: concept
aliases: [Virtual Cell, Virtual Human, AI virtual cell]
domains: [Interview Prep]
tags: [concept, ai-for-bio, single-cell, causal-biology]
updated: 2026-06-08
sources: 1
---
A virtual cell is a foundation model that uses AI to learn how cells respond to genetic / chemical perturbations and can "simulate" changes in cell state in silico. The goal is to bring mechanistic modeling / causal biology into the drug discovery loop.

## Why It Matters
- It pushes [[Drug Discovery]] from the "structure / molecular design front end" toward "mechanism / phenotype modeling": understanding the causal chain from perturbation → cellular response, rather than only predicting molecular structures.
- Data-driven: it depends on large-scale single-cell perturbation data (Perturb-seq / CRISPRi), and data scale itself is the core bet.

## Variants / Lineage
- **X-Cell** ([[Xaira Therapeutics]], 2026-03): a 4.9B-parameter diffusion LM trained on X-Atlas/Pisces, with 25.6 million perturbed single cells, that generalizes zero-shot to unseen contexts.
- **Virtual Human™** ([[insitro]] TherML): a causal biology representation integrating biobank genetics + imaging + genetic perturbations.
- Predecessors in the lineage: single-cell FMs such as scGPT / scFoundation.

## vs.
- Compared with phenomics (cell image phenotypes, e.g. Recursion): virtual cells lean toward transcriptome / perturbation response modeling, while phenomics leans toward image-based morphological screening. These are two "cell data" routes.

## Related
- [[Drug Discovery]] · [[Foundation Model]]
- [[Xaira Therapeutics]] · [[insitro]]

## Appears in
- [[AI for Bio 9 Companies Research]]
