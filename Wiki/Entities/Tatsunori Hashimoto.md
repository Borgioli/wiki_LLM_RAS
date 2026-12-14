---
type: entity
category: person
aliases: [Tatsunori Hashimoto, Tatsu Hashimoto, Tatsu]
domains: [LLM & Deep Learning]
tags: [entity, person, stanford, llm, scaling-laws]
updated: 2026-08-03
sources: 3
---
[[Stanford University]] professor and co-instructor of CS336 (Language Modeling from Scratch), dividing the work with [[Percy Liang]]: Percy covers resource accounting / kernels / evaluation / data, while Tatsu is responsible for the main threads of **architecture, hardware, multi-GPU parallelism, scaling laws, and post-training**.

## Key Facts

- **In CS336 he is the main lecturer for L03 (architecture consensus), L05 (GPU/TPU architecture), L08 (cross-GPU parallelism), L09 (Scaling Laws), and L15 (Mid/Post-training)**, and is the author of the course's "think upward from the hardware" chain of argument.
- **Methodological stance: architecture knowledge is a posteriori, empirical, and collective.** L03 opens with the self-mocking title "Everything you didn't want to know about LM architecture and hyperparameters", and he admits that architecture is "inscrutable" even to him; the remedy is a **survey lens** -- lay out 19 recent, independently trained dense models as a cross-section and see where they converge (pre-norm / [[RMSNorm]] / SwiGLU / [[RoPE (Rotary Position Embedding)]] / [[Grouped-Query Attention (GQA)]]) and where things are still at the frontier. He states explicitly that one person researching behind closed doors cannot reach a conclusion such as "removing bias is fine"; you have to wait for the community to run hundreds of ablations.
- **His recurring catchphrase is "there is no dominant strategy"**: the main argument of L08 is that "there is no one strictly dominant parallelization strategy"; [[Tensor Parallelism]] / PP / [[Sequence Parallelism]] / EP each have a fatal weakness and can only be combined hierarchically according to communication cost (see [[3D Parallelism]]). He is also particular about terminology: "3D or 4D, I don't think there's 5D".
- **He is candid about where he stands relative to systems**: L05 opens with "I am not a systems person", and the lecture notes are what he digested from reading Horace He's blog, GPU Mode materials, and Google's TPU/GPU book. The judgment he draws from this is all the sharper -- **"any future ML architecture that can scale with compute must contain matmul"**, because what makes matmul win is silicon ([[Tensor Cores]]) rather than mathematical elegance.
- **View on scaling laws** (L09): **a scaling law is not magic but engineered** -- what it measures is whether your particular recipe can scale, and if the recipe is badly tuned, the curve will deceive you. His favorite is [[IsoFLOP Profiling]] (Chinchilla Method 2), because it is robust to noise and comes with a built-in sanity check; he also lists [[Critical Batch Size]] and LR as the two knobs you "absolutely must not cargo cult".
- **View on post-training** (L15): the whole lecture is organized around a distinction he draws -- **[[Supervised Fine-Tuning]] is generative modeling (fitting a reference distribution), whereas [[RLHF]] is optimization (maximizing reward)**; the former can only *extract* behaviors already internalized during pre-training. The open question left at the end, "is there some reward under which we would not overoptimize", points directly to RLVR.
- He has run experiments on [[TPU]] hands-on: because the MXU is a small number of huge systolic arrays that force large matmuls, the batch size sweep in his own paper could only go down to 64.

## Related

- [[Percy Liang]] -- CS336 co-instructor, with a complementary division of work
- [[Stanford University]]
- [[Scaling Laws]] · [[Chinchilla Scaling]] · [[IsoFLOP Profiling]] · [[Critical Batch Size]]
- [[3D Parallelism]] · [[Tensor Parallelism]] · [[Sequence Parallelism]]
- [[Post-Training]] · [[Mid-Training]] · [[Direct Preference Optimization (DPO)]]
- [[Transformer]] · [[Kernel Fusion]]

## Appears in

- [[CS336 L03 - Modern Transformer Architecture Consensus]]
- [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]]
- [[CS336 L15 - Mid-training and Post-training]]
