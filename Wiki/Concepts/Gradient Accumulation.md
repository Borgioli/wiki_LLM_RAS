---
type: concept
aliases: [Gradient Accumulation]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-08-03
sources: 4
---
**Gradient Accumulation** is used when a large batch does not fit in GPU memory: split the large batch into several micro-batches, run forward and backward on them one by one while accumulating gradients, and perform a single optimizer update only once the target batch has been accumulated. It trades time for memory and equivalently simulates large-batch training.

## Why It Matters
- A large batch (e.g., GPT-2's 0.5M token/step) is infeasible in the memory of a single GPU; gradient accumulation lets even small-memory setups reproduce the effective batch size reported in papers.
- Key detail: before accumulating, each micro-batch loss must be scaled by the number of accumulation steps; otherwise it is equivalent to amplifying the learning rate.
- [[Andrej Karpathy]] used it when reproducing GPT-2 124M to match the target token/step on limited GPUs.

## vs.

- **vs. [[Activation Checkpointing]]**: the "two life-saving tricks" of CS336, but **they trade different resources** -- accumulation trades **time** for batch size (micro-batches run one by one, gradients are not zeroed), while checkpointing trades **compute** for activation memory (do not store, recompute when needed). The criteria also differ: use the former when a single step cannot hold the batch size you want; use the latter only when **the activations of a single step still do not fit even though the batch size is already very small**. Training at 1B+ almost always turns both on.
- **vs. [[Data Parallelism]]**: the two are mathematically equivalent -- both split a large batch, compute gradients, and then merge them. The difference is whether the split is across **time** or across **devices**. So be careful when stacking them: global effective batch = micro-batch × accumulation steps × DP degree, and this product is constrained by the [[Critical Batch Size]].
- **⚠️ The most common implementation error**: each micro-batch loss must be scaled by the number of accumulation steps before accumulating; otherwise the gradient is amplified $N$ times, which is equivalent to silently multiplying the learning rate by $N$ -- the symptom is diverging training, and you cannot see it by reading the code.

## Related
- [[Learning Rate Schedule]]
- [[Mixed Precision Training]]
- [[3D Parallelism]]
- [[nanoGPT]]
- [[Activation Checkpointing]]
- [[Critical Batch Size]]
- [[Hugging Face]]
- [[Data Parallelism]]
- [[Pipeline Parallelism]]

## Appears in
- [[Lecture 10 - Reproducing GPT-2 124M]]
