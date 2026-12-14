---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/cs336_guest_dan_fu_claude]]"
authors: Dan Fu
venue: Stanford CS336 (LLM from Scratch)
date: 2026
tags: [course, llm, inference, gpu-kernels, architecture]
updated: 2026-08-03
---

## TL;DR

A CS336 guest lecture, with the speaker representing both Together AI and UCSD. The core tenet in one sentence: **if you understand inference and low-level GPU kernels, you can do full-stack innovation from algorithms to systems**. The whole lecture uses this tenet to string together three layers: it first traces the life of a token in a production inference system, then uses mega kernels to show the gains available at the kernel layer, and finally uses PARSE to show how this understanding can be worked backward into a **new architecture** — both research projects are products of "thinking upward from the hardware," rather than having an algorithm first and then looking for speedups.

## Key contributions / claims

- **Prefill and decode are two fundamentally different kinds of computation**: prefill is compute-bound (like the training forward pass), while decode is memory-bandwidth-bound (each step pulls the entire set of model weights from [[HBM]] only to emit a single token). Following this difference downward leads to disaggregated prefill-decode deployment; following it outward leads to the market for decode-specialized chips (Groq LPU / Cerebras).
- **Memory management for the [[KV Cache]] is highly isomorphic to classic OS virtual memory**: tiered GPU → CPU → SSD scheduling + LRU eviction, with prefix sharing eliminating repeated computation.
- **Cache-aware routing: two lines of routing code buy about 40% more throughput** — splitting requests according to cache hotness is a class of scheduling optimization complementary to continuous batching.
- **Production bugs all hide in extremely low-probability events**, and with a large enough token volume they are bound to be triggered; symptoms and root causes are often completely disconnected — Dan's example was "the model suddenly outputs Chinese," which, when traced down, turned out to be just a kernel off-by-one.
- **Mega kernel** (Stanford × Together AI): GPU idling in the decode phase stems from the one-kernel-per-operation paradigm — launch/teardown gaps + accumulated tail effects leave large numbers of SMs idle. With cross-operation fusion + SM-level scheduling, it reaches about **72% memory bandwidth utilization** on H100. The cost is extremely high: with Thunderkittens (lower-level than Triton, directly controlling SMs and shared memory), one person-year can cover only one kind of hardware, two or three models, and a limited set of batch sizes.
- **PARSE** (UCSD, led by the student Hayden) uses a **dynamical systems perspective** to identify the root cause of unstable training in loop transformers: the **spectral radius of the recurrence matrix $A$ is unconstrained**, so activations explode after repeated powers → loss spikes. The fix is not to add a norm hack, but to borrow from SSM theory and reparameterize $A$ as a negative diagonal matrix, forcing the spectral radius < 1.
- **PARSE's scaling law points to an overlooked dimension**: when increasing training data, one should **also increase recurrence (the number of loop iterations)**; yet the recurrence of all current mainstream LLMs is always 0 — which means existing models may all be stuck at a suboptimal point.
- **Small looped models bring system-level dividends on the inference side**: fewer parameters → more room for the KV cache and less multi-GPU communication; in the extreme case, a sufficiently small recurrent block can reside permanently in on-chip memory (such as the 250 MB of the Groq LPU), yielding nonlinear speedups. This is precisely the closed loop of "deriving architecture backward from inference."

## Related topics

- Entities: [[UC San Diego]] · [[Stanford University]] · [[NVIDIA]]
- Concepts: [[Inference Efficiency]] · [[KV Cache]] · [[Prompt Caching]] · [[CUDA]] · [[HBM]] · [[Transformer]] · [[Scaling Laws]]
- [[Dan Fu]]
- [[State Space Model (SSM)]]

## Related sources

- Same course: [[CS336 L10 - Inference Optimization and KV Cache]] (the official in-course lecture on inference; this lecture is its production-system and research-frontier version)
- Same course: [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]] (the systems perspective on the training side, complementing the inference side covered in this lecture)
- [[Modern GPU Programming for MLSys]] (the lineage of kernel programming to which Thunderkittens / Triton belong)
- [[Transformer Math 101 (Source Card)]] (how to calculate the memory and bandwidth budget for inference)

> For details, see the original text: `source_path`.
