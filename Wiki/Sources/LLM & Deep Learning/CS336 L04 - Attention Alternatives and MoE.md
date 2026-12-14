---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_04_attention_alternatives_claude]]"
authors: Tatsu Hashimoto
venue: Stanford CS336 (LLM from Scratch) Spring 2026
date: 2026
tags: [course, moe, linear-attention, sparse-attention, architecture]
updated: 2026-08-03
---

## TL;DR

L03 covered "how to tweak the basic [[Transformer]]"; this lecture covers "how to swap out the skeleton". The main thread is to read the advanced architectures of contemporary frontier models uniformly as **two fronts of sparsification**: on the attention path, tokens no longer interact pairwise (linear attention / hybrid / sparse top-K); on the MLP path, tokens no longer pass through all the parameters (MoE). The driving force is one and the same: long context pushes attention from a secondary cost to the dominant cost, while [[Flash Attention]] only won the constant-factor front; pushing to 5–10M tokens requires changing the asymptotics themselves. The two fronts ultimately converge on the same primitive: **non-differentiable top-K + auxiliary loss**, and what makes it trainable is heuristics rather than principled methods.

## Key Contributions / Claims

- **The entire content of linear attention is one line of associativity**: $QK^\top V = Q(K^\top V)$ compresses $O(n^2 d)$ into $O(n\,d_k d_v)$, at the price of having to discard [[Softmax]] (lossy in expressiveness, not a lossless equivalence). Unrolled over time steps, it is a nonlinearity-free RNN $S_t = S_{t-1} + k_t v_t^\top$ — which yields the **parallel/recurrent duality**: training uses the dense form to fully exploit matmul, inference uses the RNN form with a fixed-size state and no [[KV Cache]] growth. This duality is the fundamental reason it can scale.
- **Mamba-2 = linear attention + per-position forget gate $\gamma_t$; Gated DeltaNet further adds a $\beta_t$ input gate and a $(I-\beta_t k_t k_t^\top)$ erase projector** ("before writing a new key, first erase the old value in this direction", isomorphic to associative memory). Hard constraint: the gates can only be input-dependent; once they depend on the state, you fall back to an LSTM that must run serially, and the duality disappears. The Gated DeltaNet update rule and the optimal rule obtained by the fast weight programmers line of work from solving online least squares **independently converge to the same formula**.
- **Pure linear has still not been proven viable at production scale**: Minimax M1 is a 1:7 hybrid, while Nemotron 3 and Qwen 3.5/Qwen Next are both 1:3 hybrids. The controlled study by ByteDance Seed × UCSC puts the sweet spot at a **full attention share of 1/4 ~ 1/8** — low ratios lose almost nothing, degradation is significant past that line, and pure RNN collapses on precise long-context recall (needle-in-a-haystack), because the fixed-size state is the upper bound on recall capacity.
- **DSA is a completely independent, separate route**: a lightweight indexer (`relu(Q_lite K_liteᵀ)·w`, runnable in fp4/fp8) scores keys for each query and selects the top-K (a few hundred to one or two thousand), then normal attention is done only on this sparse subset. Overall it is **still quadratic**, and the win is in the constant — but it can be **post-hoc bolted on to an already pretrained dense model** (inserting the indexer during the long-context extension stage), with no need to redo pretraining. Deployed in DeepSeek-V3.2, independently validated by GLM-5.
- **MoE = "a more efficient MLP"**: N experts + a router, with only K activated per token, so **parameter count and FLOPs are decoupled**. The configuration trend has moved from large+few (GShard 2048/2, Switch 64/1, Mixtral 8/2) to fine-grained (DeepSeek V1 64 routed/6 active + 2 shared → V3 **256/8 + 1 shared**, fine-grain ratio 1/14). Fine-grained is a stable gain reproduced by both the DeepSeek and OlMoE ablations; **the shared expert, however, was only reproduced by DeepSeek, not by OlMoE**.
- **How to train a non-differentiable top-K**: RL routing (REINFORCE, gradient variance too high) and stochastic perturbation (Shazeer's Gaussian noise, later shown to be more stable when removed) were both tried and eliminated; the winner is the **load balancing loss** $L=\alpha N\sum_i f_i p_i$ — its gradient with respect to $p_i$ is proportional to $f_i$, i.e. "the more it is used, the harder it is suppressed", directly strangling rich-gets-richer expert collapse (OlMoE ablation: without it, only 2 experts end up actually being used). DeepSeek-V3's aux-loss-free approach replaces the main loss with an online-learned per-expert bias, but **still keeps a seq-wise aux as a backstop**.
- **System constraints are part of architecture design**: once the all-to-all of expert parallelism cannot be overlapped, it becomes the critical path, and Nemotron 3 first down-projects before communicating, cutting communication volume by an order of magnitude; MegaBlocks/grouped GEMM packs large numbers of small matmuls (see [[GEMM]]); early expert capacity limits caused the real production bug where "other people's queries would squeeze out your tokens", which modern dropless implementations have fixed; the router runs in fp32 + Z-loss suppresses logit magnitude to cure NaN spikes. MoE fine-tuning is prone to overfitting; the countermeasures are freezing the experts or piling on SFT data (V1 used 1.4M samples).
- **MLA / MTP are extensions of the same philosophy**: MLA expresses K/V as a low-dimensional latent $c_{KV}$, and $W_{UK}$ can be pre-merged into $W_Q$, so only $c_{KV}$ is cached (key to [[Inference Efficiency]]); the RoPE of the [[Transformer]] breaks this merge, and DeepSeek's compromise is to **keep a small number of non-latent dimensions dedicated to rotation**. MTP adds lightweight heads to predict further-ahead tokens (V3 actually uses D=1), providing an extra training signal, and can also serve as a speculative draft at inference time.

## Involves

- Entities: [[Stanford University]] · [[NVIDIA]] · [[Qwen Team]] · [[Large Language Model]]
- Concepts: [[Transformer]] · [[Flash Attention]] · [[KV Cache]] · [[Softmax]] · [[Multilayer Perceptron]] · [[GEMM]] · [[3D Parallelism]] · [[Inference Efficiency]]
- [[DeepSeek]]
- [[Linear Attention]]
- [[Mixture of Experts (MoE)]]
- [[Multi-head Latent Attention (MLA)]]
- [[Speculative Decoding]]
- [[State Space Model (SSM)]]

## Related sources

- Previous lecture: [[CS336 L03 - Modern Transformer Architecture Consensus]]; next lecture: [[CS336 L05 - GPU and TPU Architecture]] (the "why choose MoE / hybrid" question planted in this lecture is answered at the systems level)
- Another perspective on the same trade-off: [[CS25 L03 - SSM Trade-offs]] (Albert Gu frames SSM vs Transformer as a matter of "the nature of the autoregressive state", while this lecture derives the same family of methods backward from attention cost)
- Systems-side companion: [[Modern GPU Programming for MLSys]] (the kernel / block-sparse matmul layer repeatedly mentioned in this lecture)

> For details, see the original: `source_path`.
