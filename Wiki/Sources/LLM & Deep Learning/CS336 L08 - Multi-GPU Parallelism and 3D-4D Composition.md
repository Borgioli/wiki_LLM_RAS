---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_08_parallelism_2_claude]]"
authors: Tatsu Hashimoto
venue: Stanford CS336 (LLM from Scratch)
date: 2026
tags: [course, llm, systems, parallelism, distributed-training]
updated: 2026-08-03
---

## TL;DR

The second lecture of the CS336 systems unit. The main argument is a single sentence: "**there is no one strictly dominant parallelization strategy**" - FSDP cannot shard activation memory, TP gets crushed by the network across nodes, PP has a bubble, and EP is only useful for MoE. Every strategy has its fatal weakness, and the only way out is to **combine them hierarchically according to communication cost**. The lecture expands the one-dimensional path where Lecture 7 stopped at ZeRO into a high-dimensional resource allocation problem of DP × TP × PP × SP × EP × CP, and finally uses 8 public frontier training configurations to reverse-engineer the design intuition.

## Key contributions / claims

- **The new compute unit is the datacenter, not the GPU**: intra-node NVLink (B200 ~1.8 TB/s) is about **30×** faster than inter-node InfiniBand (~50 GB/s), and this ratio directly determines which network layer each kind of parallelism lives in.
- **`all_reduce ≡ reduce_scatter + all_gather`** is the source of ZeRO's free lunch: the total communication bytes of stage 1/2 are **exactly the same** as DDP; the extra ~0.5× of stage 3 (FSDP) is almost completely hidden by overlapping it with computation.
- **The memory budget is 16 bytes/param** (bf16 parameters 2 + gradients 2 + fp32 master 4 + Adam m/v 4 each, i.e. "5 copies"); pure bf16 + Kahan summation can bring it down to ≈12.
- **Two hard limits of DP**: the critical batch size limits the number of workers; **ZeRO does not shard activation memory**. These two push people from data parallelism toward model parallelism.
- **The full picture of activation memory, `34·s·b·h + 5·a·s²·b/h`**: TP only splits off 24·sbh, and the remaining 10·sbh (LayerNorm / Dropout / residual) must be split along the seq axis by **Sequence Parallel**; the PP bubble ratio = `(n_stages−1)/n_micro`, and zero-bubble flattens it out by decoupling ∂L/∂h from ∂L/∂W.
- **Assembly recipe**: TP or EP fills the NVLink domain (≤8) → PP or ZeRO-3 goes across nodes to fit the model → all remaining GPUs go to DP → if the batch is not large enough, [[Gradient Accumulation]] comes to the rescue.
- **Counterintuitive conclusion**: doing more activation recomputation (adding computation) actually raises overall throughput - the saved memory buys a larger batch, and a large batch drives down the PP bubble ratio; the selective recomputation of [[Flash Attention]] is almost free (the attention forward pass is memory-bound to begin with).
- **Fingerprints of real configurations**: Llama 3 405B = TP8 × PP16 × DP128 = 16384 cards (148 GPU errors during training); DeepSeek V3 = PP16 + **EP64**, TP=1; Gemma 2 follows the TPU philosophy and **uses no PP at all**; Olmo 7B gets through everything with the single move of pure FSDP. In common: TP is almost always ≤8, EP can be very large but is complex to engineer, and DP is where the remaining GPUs end up.
- **Hardware is being shaped by the workload**: in 2026 the topology of TPU 8i/8t is converging from a toroidal mesh toward a GPU-style switched tree, because frontier models have all become MoE, and the all-to-all of token routing forces the mesh to compromise.

## Involves

- Entities: [[NVIDIA]] · [[LLaMA]] · [[Qwen Team]] · [[Google DeepMind]] · [[Tensor Cores]] · [[HBM]]
- Concepts: [[3D Parallelism]] · [[ZeRO Optimization]] · [[Mixed Precision Training]] · [[Gradient Accumulation]] · [[Flash Attention]] · [[FLOPs]] · [[Scaling Laws]]
- [[DeepSeek-V3]]
- [[Mixture of Experts (MoE)]]
- [[Sequence Parallelism]]
- [[Tatsunori Hashimoto]]
- [[Data Parallelism]]
- [[Pipeline Parallelism]]

## Related sources

- Previous lecture: [[CS336 L07 - Intro to Parallelism and Collective Communication]] (DP / ZeRO basics; this lecture is its direct continuation)
- Next lecture: [[CS336 L09 - Scaling Laws Basics]] (the scaling recipe on the algorithm side, which needs this lecture's 4D puzzle to be put into practice)
- Same course: [[CS336 L05 - GPU and TPU Architecture]] (the hardware prerequisite for the network topology argument in §2.3 of this lecture)
- Guest lecture in the same course: [[CS336 Guest - Dan Fu Inference Systems and Recurrent Transformers]] (the same systems perspective of "thinking from the hardware up", but applied to the inference side)
- [[Transformer Math 101 (Source Card)]] (an independent derivation of the parameter / activation / optimizer memory budget, serving as a cross-reference with §3.2 of this lecture)
- [[Modern GPU Programming for MLSys]] (the next layer of detail at the kernel and GPU level)

> For details, see the original: `source_path`.
