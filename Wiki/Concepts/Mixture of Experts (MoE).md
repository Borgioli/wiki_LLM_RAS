---
type: concept
aliases: [Mixture of Experts, MoE]
domains: [LLM & Deep Learning]
tags: [concept, moe, architecture, sparsity, distributed-training]
updated: 2026-08-03
sources: 9
---
**Mixture of Experts (MoE)** is a structure that replaces the dense [[Multilayer Perceptron]] in the [[Transformer]] with "N small FFNs (experts) + one router, with only K of them activated per token". Tatsu Hashimoto's framing in CS336 L04 is extremely concise: **"MoEs are just a more efficient MLP."** Its entire point is to **decouple parameter count from FLOPs** -- the total parameters amount to N FFNs, but the forward and backward passes pay only for K FFNs.

## Why it matters

In the long-context era there are two sparsification fronts: on the attention path, stop having every token interact with every other token ([[Linear Attention]] / sparse top-K); on the MLP path, stop having each token pass through all the parameters -- the latter is MoE. The empirical evidence is that increasing N at the same active FLOPs usually lowers loss monotonically (Switch Transformer), and at the same wallclock time OlMoE's training loss drops about 2× faster than a dense model's ("training MoE for 1 day ≈ training dense for 2 days").

**What happens without it**: you can only buy capacity by making a dense model wider or deeper, and capacity is rigidly tied to inference cost -- if you want 671B worth of knowledge, you have to pay 671B worth of decode FLOPs. A configuration like DeepSeek-V3's 671B total / 37B active parameters simply does not exist in the dense world. Tatsu's industry observation is that "beyond a certain size, almost everything you can download from HuggingFace is MoE".

The costs are equally concrete, and they are precisely why it was proposed in 2017 but did not become widespread until 2024: expert parallel requires cross-device routing, the training objectives are all heuristics, memory has to hold all N experts (a small active count does not mean it fits), and fine-tuning overfits very easily (the countermeasure is to freeze the experts or pile up SFT data).


## Prerequisites

- [[Transformer]] → [[3D Parallelism]] → (this concept)

[[3D Parallelism]] is a prerequisite that is often skipped yet decisive: the benefit of MoE (more parameters at the same active FLOPs) is realized only **when you can spread the N experts across multiple GPUs**, and the interaction between expert parallel and TP/DP (EP splits only the experts and leaves attention alone, so attention and the MoE-MLP need different TP degrees) is one of the main reasons it was proposed in 2017 but did not become widespread until 2024. **It is a systems problem disguised as an architecture problem.**

## Variants / lineage

- **Routing**: token-choice top-K is the de facto standard (OlMoE ablations show it beats expert-choice; global assignment does not scale). Hashing is used only as a baseline, and RL routing was dropped because of excessive gradient variance.
- **Expert structure**: the early era was large+few (GShard 2048/2, Switch 64/1, Mixtral 8/2); starting with DeepSeek-V1 the field turned to fine-grained (64 routed/6 active + 2 shared; V3 is already at **256/8 + 1 shared**, fine-grain ratio 1/14). **Fine-graining was reproduced by both the DeepSeek and OlMoE ablations; shared experts were reproduced only by DeepSeek, not by OlMoE**.
- **Training**: top-K is non-differentiable, and the winning solution is the load balancing loss `L = α·N·Σᵢ fᵢpᵢ` -- its gradient with respect to `pᵢ` is proportional to `fᵢ`, i.e. "the more it is used, the harder it is suppressed", which directly chokes off the rich-gets-richer expert collapse (remove it and OlMoE ends up with only 2 experts in use). DeepSeek-V3's aux-loss-free approach instead learns a per-expert bias online, but **still keeps a seq-wise aux loss as a safety net**.
- **Where to put it**: almost all large models apply MoE only to the MLP; MoE for attention heads (ModuleFormer / JetMoE) has been tried a few times and is far less stable than the former.

## vs.

- **vs. dense MLP**: it is not a "stronger MLP" but an "MLP with more parameters at the same FLOPs". The gain in expressiveness comes from the parameters, not from the structure.
- **vs. [[Linear Attention]]**: the two are two fronts of the same war -- the former sparsifies the token-token dimension, MoE sparsifies the token-parameter dimension; modern frontier models often deploy both.
- **vs. [[Tensor Parallelism]]**: TP splits the hidden dimension of a single MLP matrix, while Expert Parallel splits "the entire MLP". Megatron's guidance is to prioritize EP for MoE -- EP does not disturb the shape of the matmul inside an expert, whereas a high TP degree chops the matrices into fragments. But EP and DP are not fully orthogonal (EP splits only the experts and leaves attention alone), and both Llama and DeepSeek have to configure different TP degrees for attention and the MoE-MLP.
- **vs. traditional ensemble**: an ensemble runs every member and then averages; the whole premise of MoE is to **run only K of them**.

## Related

- [[Linear Attention]] · [[Multi-head Latent Attention (MLA)]] -- the other two sparsification routes from the same lecture
- [[Collective Operations]] -- all-to-all dispatch / combine is a communication pattern specific to MoE; stragglers caused by hot experts make the whole training step wait on the slowest rank, and this is the real motivation for the balancing loss at the communication level
- [[3D Parallelism]] · [[Tensor Parallelism]] · [[Sequence Parallelism]] -- EP is an extra dimension in the composition diagram; [[GEMM]] -- MegaBlocks / grouped GEMM packs large numbers of small matmuls together
- [[DeepSeek-V3]] · [[DeepSeek]] -- the representative work for fine-grained + aux-loss-free
- [[Scaling Laws]] -- teams that switch to MoE all have to fit an additional sparsity scaling law (Kimi K2, Hunyuan's 96:1 data-to-active-param)
- [[Data Parallelism]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[Layer Skipping]]
- [[Pipeline Parallelism]]
- [[Token Pruning]]

## Appears in

- [[CS336 L04 - Attention Alternatives and MoE]]
- [[CS336 L07 - Intro to Parallelism and Collective Communication]]
- [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]]
- [[CS336 L11 - Scaling in Practice and Hyperparameter Laws]]
- [[CS25 L04 - Ultra-Scale Training and 5D Parallelism]]
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models

## Next

- [[Collective Operations]] -- the only user of all-to-all; the real motivation for the load balancing loss at the communication level is that "overall latency is determined by the slowest rank".
- [[Linear Attention]] -- the other front of the same war: the former sparsifies the token-token dimension, MoE sparsifies the token-parameter dimension, and modern frontier models often deploy both.
- [[DeepSeek-V3]] -- a complete implementation of fine-grained (256 routed / 8 active + 1 shared) and aux-loss-free routing.
