---
type: concept
aliases:
  - 3D Parallelism
  - Data Parallelism
  - Tensor Parallelism
  - Pipeline Parallelism
  - Distributed Training
domains:
  - LLM & Deep Learning
  - Blog
tags: [distributed-training, parallelism, llm-infra]
updated: 2026-08-03
sources: 8
---

A combined strategy that partitions a single large-model training run across multiple GPUs along three orthogonal dimensions: **Data parallelism (Data) × Tensor/model parallelism (Tensor) × Pipeline parallelism (Pipeline)**. Stacked together, the three form a "parallelism grid", which is the standard practice for training LLMs that exceed the memory of a single GPU.

## Why it matters
When a large model does not fit on a single GPU, it must be partitioned. The three kinds of parallelism each address a different bottleneck and each carry a communication cost:
- **Data Parallelism**: splits the data across model replicas; each replica computes gradients and then performs AllReduce. It does not save per-replica memory, only increases throughput.
- **Tensor/Model Parallelism**: splits the parameters of a single layer across GPUs (intra-layer); communication-intensive and usually confined to within a node. Memory ≈ $\text{Model Memory}/(\text{Pipe}\times\text{Tensor})$.
- **Pipeline Parallelism**: splits the layers across GPUs by depth (inter-layer); requires buffering the activations of in-flight micro-batches.
- **DP Degree** $= \dfrac{\text{No. GPUs}}{\text{Pipe-Size}\times\text{Tensor-Size}}$, which determines the global batch size.


## Prerequisites

- [[Data Parallelism]] → [[Tensor Parallelism]] → [[Pipeline Parallelism]] → [[ZeRO Optimization]] → (this concept)

**This is the endpoint of this cluster, and none of the four prerequisites can be skipped** — 3D parallelism introduces no new mechanism; it only answers "how many ways to split each of the three dimensions". The upper limit on the split in each dimension is set by that dimension's own bottleneck: TP is confined to within a node by the [[GPU Interconnect]], PP is limited by the bubble and the number of micro-batches, and DP is limited by the [[Critical Batch Size]].

## Variants / lineage
- Combination with [[ZeRO Optimization]]: tensor/pipeline parallelism is compatible with all ZeRO stages; in EleutherAI's practice, a common setup is "inter-node pipeline + intra-node tensor + ZeRO-1", because ZeRO-3 is too communication-heavy on their hardware.
- Activations can also be partitioned: ZeRO-R / sequence parallelism, and activation recomputation (recomputation/checkpointing) trade compute for GPU memory.

## vs.
- Versus [[ZeRO Optimization]]: ZeRO partitions **optimizer states/gradients/parameters** (removing redundancy along the data-parallel dimension); 3D parallelism partitions the **layout of computation and parameters**. The two are orthogonal and often stacked.

## Related
- [[Inference Efficiency]]
- [[ZeRO Optimization]]
- [[Mixed Precision Training]]
- [[FLOPs]]
- [[Large Language Model]]
- [[Activation Checkpointing]]
- [[Collective Operations]]
- [[Critical Batch Size]]
- [[DeepSeek-V3]]
- [[GPU Interconnect]]
- [[Hugging Face]]
- [[Mixture of Experts (MoE)]]
- [[Sequence Parallelism]]
- [[Tatsunori Hashimoto]]
- [[Tensor Parallelism]]
- [[Data Parallelism]]
- [[Pipeline Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[Transformer Math 101 (Source Card)]]

## Next

- [[Mixture of Experts (MoE)]] — the fourth dimension of parallelism (expert parallelism), and also the current mainstream means of pushing parameter counts up.
- [[Collective Operations]] — once the three dimensions are stacked, the communication patterns become complex, and they ultimately have to be analyzed in terms of these few primitives.
