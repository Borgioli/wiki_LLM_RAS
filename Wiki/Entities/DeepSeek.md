---
type: entity
category: org
aliases: [DeepSeek, DeepSeek-AI]
domains: [LLM & Deep Learning]
tags: [entity, org, moe, open-weights, china]
updated: 2026-08-03
sources: 1
---
A Chinese frontier lab for open-source models. In the CS336 architecture lecture, it is treated as **the best embodiment of "deep learning × systems co-design"**: every step of the three-generation MoE evolution added not mere model-level tricks but **architectural innovations driven by systems constraints**.

## Key Facts

- **DeepSeek MoE V1** (16B total / 2.8B active, early 2024): Tatsu calls it the *Platonic ideal of a modern MoE*. It was the first to systematically propose **fine-grained experts** (64 routed / each cut to 1/4 size, K=6) + **shared experts** (2 always-on), with two-level aux-loss balancing, per-expert + per-device. All later MoEs are fine-tunings of its template.
- **V2** (236B / 21B active): 160 routed + 2 shared, K=6; adds a **communication balancing loss** (balancing in/out traffic across devices) and **top-M device routing** (select devices first, then experts).
- **V3** (671B / 37B active, late 2024): **256 routed + 1 shared, K=8**, with the fine-grain ratio pushed to 1/14; top-K uses **sigmoid scoring + softmax normalization**; **aux-loss-free balancing** (a per-expert bias learned online replaces the main aux loss), but it **still keeps a seq-wise aux loss as a backstop**. Tatsu's comment: *never trust a system that claims to be entirely free of regularization*.
- **Where the two ablations diverge**: DeepSeek's own experiments support both fine-grained and shared experts; OlMoE reproduced the gain from fine-grained experts but **did not reproduce that of shared experts**. The conclusion is that fine-grained is a robust gain, while shared expert is *might help, might not*.
- **[[Multi-head Latent Attention (MLA)]]** (V2/V3): represents K/V as a low-dimensional latent $c_{KV}$; $W_{UK}$ can be pre-merged into $W_Q$, so only $c_{KV}$ needs to be cached. The RoPE rotation breaks this merge, and the compromise is to **keep a small number of non-latent dimensions dedicated to rotation**.
- **MTP (multi-token prediction)**: V3's actual configuration is D=1, mainly providing an extra training signal to the main head, and it can also serve as a speculative draft at inference time (a close relative of [[Speculative Decoding]]).
- **DSA (DeepSeek Sparse Attention)**, deployed in V3.2: a lightweight indexer `relu(Q_lite K_liteᵀ)·w` (which can run in fp4/fp8) selects the top-K (several hundred to one or two thousand) for each query, and normal attention is performed only on that sparse subset. It is still quadratic overall, and the win is in the constant. It can also be **bolted on post hoc to an already pretrained dense model** (inserted during the long-context extension stage). GLM-5 validated this independently.
- **[[GRPO]] originated in DeepSeekMath** and became the de facto standard algorithm for open-source RLVR; the minimalist R1-Zero recipe (V3 base + GRPO + accuracy reward + format reward, **without process supervision**) approaches o1, greatly weakening the speculation that "o1 must rely on MCTS / a [[Process Reward Model]]".
- MoE fine-tuning is prone to overfitting, and DeepSeek's countermeasure is to pile on data: V1 used **1.4M SFT samples**.

## Related

- [[DeepSeek-V3]] · [[DeepSeek-R1]]: two generations of flagships
- [[Mixture of Experts (MoE)]] · [[Multi-head Latent Attention (MLA)]] · [[Linear Attention]]
- [[GRPO]] · [[Proximal Policy Optimization (PPO)]] · [[Reinforcement Learning from Verifiable Rewards]]
- [[KV Cache]] · [[Inference Efficiency]] · [[Collective Operations]]: the all-to-all dependency of MoE
- [[Qwen Team]]: the other main line of Chinese open-source MoE in the same period

## Appears in

- [[CS336 L04 - Attention Alternatives and MoE]]
