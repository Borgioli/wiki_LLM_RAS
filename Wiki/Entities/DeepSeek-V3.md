---
type: entity
category: system
aliases: [DeepSeek-V3, DeepSeek V3, DeepSeek third generation]
domains: [LLM & Deep Learning]
tags: [entity, model, moe, parallelism, deepseek]
updated: 2026-08-03
sources: 1
---
**DeepSeek-V3** is [[DeepSeek]]'s 671B-parameter MoE frontier model, which the systems unit of CS336 treats as **the "standard specimen of a frontier MoE parallelism configuration"**: its parallelism fingerprint forms the sharpest contrast with contemporaneous dense models ([[LLaMA]] 3 405B, Gemma 2).

## Key Facts

- **Scale and structure**: a [[Mixture of Experts (MoE)]] model with 671B total parameters; the expert configuration is **256 routed experts + 1 shared expert, with 8 activated per token**, for a fine-grain ratio of about 1/14.
- **Parallelism configuration: PP=16, EP=64 (across 8 nodes), ZeRO-1, TP=1**. The absence of tensor parallelism is deliberate: 64-way expert parallel has already chopped up the MLP, while attention runs in replicated mode. This does not contradict the industry consensus that "TP is almost always ≤ 8 (filling the NVLink domain)"; rather, it hands that entire budget to EP.
- **The price of EP=64 is cross-node all-to-all**. DeepSeek developed its own **1F1B + A2A overlap** pipeline schedule to hide this communication inside computation; the lecturer [[Tatsunori Hashimoto]]'s assessment is that "almost only the DeepSeek team has made this path work".
- **EP ≤ DP is a hard constraint**: to turn on EP=64, the degree of data parallelism must also be at least 64, and this restriction directly constrains how the whole GPU allocation table can be drawn up.
- **Architectural moves**: [[Multi-head Latent Attention (MLA)]] (compresses KV into a low-dimensional latent, relieving [[KV Cache]] pressure) + MTP (multi-token prediction, in practice D=1, which both gives the main head an extra training signal and can serve as a speculative draft at inference) + **aux-loss-free load balancing** (uses online-learned per-expert biases in place of the main auxiliary loss, but still keeps a sequence-wise aux as a fallback), with top-K selection using sigmoid scoring + softmax normalization.
- **The evolution across three generations is a microcosm of "deep learning × systems co-design"**: V1 proposed fine-grained + shared expert (DL side), V2 added device / communication balancing (systems side), and V3 brought in MLA + MTP + aux-loss-free (DL × inference). What each generation added was architectural innovation forced out by system constraints.
- **It is, in turn, shaping hardware**: in 2026 TPU topology converged from a toroidal mesh toward a GPU-style switched tree, precisely because, once frontier models had widely moved to MoE, the all-to-all of token routing made the mesh untenable.

## Related

- [[DeepSeek]] · [[DeepSeek-R1]] · [[Mixture of Experts (MoE)]] · [[Multi-head Latent Attention (MLA)]]
- [[3D Parallelism]] · [[Tensor Parallelism]] · [[ZeRO Optimization]] · [[GPU Interconnect]]
- [[LLaMA]] · [[Qwen Team]] · [[KV Cache]]

## Appears in

- [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]]
