---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS25-Transformer/cs25_v6_04_ultra_scale_claude]]"
authors: Nouamane Tazi (HuggingFace)
venue: Stanford CS25 (Transformers United) V6
date: 2025
tags: [course, distributed-training, parallelism, scaling, systems]
updated: 2026-08-03
---

> ⚠️ Contradiction: the header of the raw lecture notes for this lecture is marked **2025 Spring**, but [[CS25 L01 - Transformer Landscape Overview]], [[CS25 L02 - JEPA and World Models]] (slides marked April 6th 2026), [[CS25 L07 - In-Weights vs In-Context Generalization]] (May 7th 2026), and [[CS25 L09 - Natively Multimodal Intelligence]], which belong to the same CS25 V6 series, are all marked **2026**. `date:` retains 2025 as in the raw original, unchanged: the raw layer is read-only, and judging it to be a typo requires human confirmation.

## TL;DR

The classroom version of the HuggingFace Ultra-Scale Playbook: it breaks the problem of "1T parameters × 15T tokens × 1M context" into two fundamental pain points, **it does not fit in GPU memory** (1T parameters, with bf16 parameters + fp32 gradients + fp32 Adam states at roughly 14 bytes/parameter ≈ 14TB, is nearly 200 times more than a single 80GB card holds) and **serial execution on a single card is too slow**, and then argues that each of the five kinds of parallelism addresses only one of these bottlenecks. The position of the whole lecture is not "the more parallelism dimensions, the better", but rather that **every kind of parallelism trades communication for memory, and you should pick the smallest level that is sufficient**; moreover, all parallelisms are mathematically equivalent to single-card training, so once the loss curve deviates, the implementation has a bug.

## Key Contributions / Claims

- **The identity that runs through the whole lecture: `AllReduce = ReduceScatter + AllGather`**. ZeRO-1 (RS gradients → optimizer step → AG parameters) and Sequence Parallelism (replace the AllReduce at the TP exit with RS, and that at the entry with AG) are both obtained by splitting this one equation, with the total number of communicated bytes unchanged.
- **The three ZeRO levels each partition one more thing**: ZeRO-1 partitions optimizer states, ZeRO-2 additionally discards the gradient shards that are not needed, and ZeRO-3 (FSDP) partitions even the parameters, doing AllGather layer by layer, freeing each layer right after computing it + prefetching the next layer, so that at any moment there are at most two layers of full parameters in GPU memory. **An explicitly counterintuitive recommendation: if it fits with ZeRO-1, do not move to ZeRO-3**, since the memory saved has to be paid for with more communication.
- **The correctness criterion for TP is actionable**: whether a partitioning scheme is right comes down to asking "with this partitioning, can each GPU compute activations exactly identical to those without TP". Splitting along `head_dim` makes the softmax normalization denominator wrong (not equivalent); splitting along `num_heads` is strictly equivalent because the heads are independent of each other. This criterion can still be used for debugging on newer architectures such as MLA/GQA.
- **SP is nearly a free win**: activations outside the TP region (LayerNorm etc.) change from `[s,b,h]` to `[s/TP,b,h]`, and because the backward of AllGather is ReduceScatter, LayerNorm gradients are **synchronized automatically**, with no need to add an AllReduce by hand.
- **1F1B does not reduce the pipeline bubble** (the lecture notes, citing slide P74, explicitly correct this: "Still same pipeline bubble"); what it improves is memory usage. What actually compresses the bubble is DeepSeek's DualPipe (feeding data from both ends of the pipeline simultaneously). The bubble can only be amortized by using more micro-batches, and this in turn pushes up the global batch size, an inherent tension of PP.
- **CP and EP are "only if you need it"**: CP (Ring Attention passing K/V) is needed if and only if training with long context; EP is used only for MoE, and its real bottleneck is not All-to-All itself but the **CPU-GPU sync caused by the router results having to return to the CPU before the buffer size can be determined**, which can only be bypassed with IBGDA / RDMA (DeepEP), and not every cluster has this network.
- **"5D orthogonality" has one exception**: EP and DP are not fully orthogonal. EP only partitions the experts and does not touch attention, so to avoid duplicating the attention computation, the data still has to be sharded along the EP dimension.
- The engineering implementation rests on the process group abstraction: Nanotron / Megatron-LM / Torchtitan create `tp_group` / `dp_group` / `pp_group` at initialization, and thereafter each collective is issued only within the corresponding group. TP is generally recommended to be confined within the NVLink domain, with degree ≤ 8 (a recommendation, not a hard constraint: within a TPU pod it can go up to 32).

## Related Topics

- Entities: [[NVIDIA]] · [[Stanford University]] · [[HBM]] · [[CUDA]]
- Concepts: [[3D Parallelism]] · [[ZeRO Optimization]] · [[Gradient Accumulation]] · [[Mixed Precision Training]] · [[Transformer]] · [[Flash Attention]] · [[FLOPs]]
- [[Hugging Face]]
- [[Mixture of Experts (MoE)]]
- [[Tensor Parallelism]]
- [[Data Parallelism]]

## Related sources

- The foundational layer of the same "communication vs. memory" ledger: [[CS336 L02 - PyTorch and Resource Accounting]] (arithmetic intensity, Adam 12 bytes/param, why it does not fit on a single card)
- The dual problem on the inference side: [[CS336 L10 - Inference Optimization and KV Cache]]
- Adjacent lectures in the same course: [[CS25 L03 - SSM Trade-offs]] · [[CS25 L05 - Beyond Next-Token Pretraining]]
- The corresponding dedicated lectures on parallelism in CS336: [[CS336 L07 - Intro to Parallelism and Collective Communication]] · [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]]

> For the complete derivations of the five kinds of parallelism, the timeline diagrams, and the cheat sheet, see the original at `source_path`.
