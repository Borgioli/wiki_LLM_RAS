---
type: concept
aliases:
  - Mechanistic Interpretability
  - Mech Interp
domains: [LLM & Deep Learning, Interview Prep]
tags:
  - concept
  - interpretability
  - AI-safety
  - Anthropic
updated: 2026-08-03
sources: 3
---

A research direction that seeks to understand model behavior by reverse-engineering the internal circuits of neural networks. The Mech Interp team at [[Anthropic]] (Chris Olah et al.) is a core force in this field. The interview has a dedicated take-home problem covering experimental design + random matrix theory + regularization.

## Why It Matters

- One of the core levers for **[[AI Safety]]**: if we can understand "why" a model makes a given decision, it becomes easier to identify and fix dangerous behaviors
- In [[Anthropic]] interviews, the topics tested in the Mech Interp team's take-home include:
  - **double descent experimental design**: reproduce grokking / double descent curves and understand generalization phase transitions
  - **random matrix theory**: spectral analysis of weight matrices to assess the information density of a layer
  - the effect of **Regularization** (L1/L2/dropout) on superposition


## Prerequisites

- [[Transformer]] → [[AI Safety]] → (this concept)

[[AI Safety]] comes first because it provides the **motivation**: understanding why a model makes a given decision is the lever for identifying and fixing dangerous behaviors. [[Transformer]] comes first because the entire line of circuit analysis (induction head, IOI circuit) is built on the specific structure of attention and the residual stream — this is not an architecture-agnostic set of methods.

## Variants/Lineage

| Direction | Representative Work |
|---|---|
| Circuit Analysis | Induction heads, IOI circuit |
| Superposition | Toy Models of Superposition (Anthropic 2022) |
| Sparse Autoencoders (SAE) | Decomposing residual stream features |
| Probing | Using linear probes to localize concept representations |
| Activation Patching | Causal tracing (ROME) |

## vs. Adjacent Concepts

| | Mech Interp | [[AI Safety]] | [[RLHF]] |
|---|---|---|---|
| Method | Reverse-engineering circuits | Training objective design | Preference alignment |
| Depth of understanding | Mechanism level | Behavior level | Behavior level |
| Relationship to training | Analyzes trained models | Guides the training process | Modifies the training objective |

## Related

- [[Anthropic]]
- [[AI Safety]]
- [[Transformer]]
- [[Batch Normalization]]
- [[Layer Normalization]]
- [[RLHF]]
- [[Scaling Laws]]

## Appears in

- [[Anthropic Research Interview Organized Prep]]

## Next

- [[Double Descent]] —— belongs to the same class of questions, "what happens in training dynamics", and is also a common topic tested by this team.
- [[Embedding]] —— the battleground of superposition: why a high-dimensional space can pack in more features than it has dimensions.
- [[Hallucination]] —— one of the phenomena people most want to explain with it, and also one of those it currently struggles most to explain.
