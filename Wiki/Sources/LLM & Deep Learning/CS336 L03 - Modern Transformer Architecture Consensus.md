---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_03_architectures_claude]]"
authors: Tatsu Hashimoto
venue: Stanford CS336 (LLM from Scratch), Spring 2026
date: 2026
tags: [course, transformer, architecture, hyperparameters, attention]
updated: 2026-08-03
---

## TL;DR

Tatsu opens by admitting that architecture is "inscrutable" even to him: there is no a priori theory from which one can derive which activation is better, and architectural knowledge is **a posteriori, empirical, and collective**. So the methodology of this lecture is not derivation but a **survey lens**: line up 19 recent, independently trained dense models as a cross-section and see where they **converge** (pre-norm, RMSNorm, no bias, SwiGLU, RoPE, GQA) and where things are still at the **frontier** (vocab size, aspect ratio, hybrid attention for long context). The explanatory framework running through the whole lecture is the resource ledger from the previous lecture: **the real motivation behind almost every "modernizing" change is systems (arithmetic intensity) or stability, not expressivity**.

## Key contributions / claims

- **RMSNorm replacing [[Layer Normalization]] has nothing to do with expressivity**: LayerNorm is strictly more powerful (it adds mean subtraction and a bias), but it is memory-bound: it accounts for only **0.17% of a transformer's total FLOPs, yet can eat 25% of wall-clock** (Ivanov 2023). Dropping bias follows the same logic: what you save is a tensor read and write, not a multiply-add. This is the cleanest instance of "FLOPs ≠ runtime".
- **Pre-norm is the only choice everyone agrees on, but its original selling point failed**: the initial motivation was to "remove warmup", which did not work in practice (modern LMs still need warmup); what actually made it win was an unexpected by-product: gradients do not decay with depth (Xiong 2020) and there are fewer spikes (Salazar 2019). The mantra is "keep your residual stream clean". The only counterexample is OPT-350M. Variants: non-residual post-norm (Grok / Gemma 2 / OLMo 2) and double norm; "when something goes wrong, sprinkle norms everywhere" has been repeatedly shown to work.
- **The 8/3 factor of \*GLU is a product of parameter matching**: GLU introduces a third matrix V, so to keep the parameter count equal, `d_ff` has to shrink from `4·d_model` to `(8/3)·d_model ≈ 2.67`. So a ratio ≈ 2.67 means a GLU model and 4 means it is not; LLaMA 2 70B uses 3.5 because the budget saved by GQA was reinvested into the MLP. There is no substantive difference between SwiGLU and GeGLU; which one you pick depends on lineage (forked from LLaMA or from T5).
- **Several rules of thumb are really the same "flat basin" phenomenon**: Kaplan 2020's sweep shows that loss barely changes for `d_ff/d_model` in the 1–10 range (so choosing 4 does not hurt, and it only degrades quadratically above 10); the neighborhood of `head_dim × n_heads / d_model ≈ 1` is likewise a wide basin. **These hyperparameters are forgiving: a wrong choice only costs a little, it does not make training fail**. T5's 64× ratio is the most famous counterexample; its systems argument (large matmuls are more efficient) is reasonable, but Google itself changed it back to 2.5 in T5 v1.1, implying that 64× was suboptimal.
- **An aspect ratio ≈ 100 is the result of systems and expressivity colliding**: too deep → a pipeline-parallel bubble nightmare; too shallow → not enough steps of logical reasoning. Most models fall in 80–200. Tay 2021 shows that at fixed FLOPs it has almost no effect on loss: **what you are really optimizing is utilization, not loss**.
- **All the magic of RoPE fits in one sentence, "inner products are invariant under rotation"**: split the d dimensions into d/2 pairs of 2D planes and rotate by position `θ_i = i·ω_k`; the inner product then depends only on `i−j`. Low-frequency pairs encode long range and high-frequency pairs encode near neighbors, essentially a Fourier basis. The key engineering point: **RoPE is applied to Q/K inside attention rather than at the embedding layer**, because every layer needs a clean positional signal re-injected. It came from a Chinese blog/paper that almost nobody noticed (Jianlin Su, RoFormer 2021) and only became standard by way of GPT-J and PaLM.
- **How to stop the bleeding in each of the two softmaxes**: output softmax → **z-loss** `α·(log Z)²`, which exploits the redundant degree of freedom that softmax is invariant to shifting the logits, at almost zero cost; attention softmax → **QK norm** (an RMSNorm layer on each of Q and K before they enter the softmax), migrated from the multimodal community (Idefics / Chameleon) back to language models and now standardized; only as a further fallback use the **logit soft-cap** `c·tanh(logits/c)` (Gemma family), but it **does cost performance**: the model can no longer express "extreme certainty".
- **The history of shrinking KV heads is driven by the arithmetic intensity of decode**: during training/prefill, attention is compute-bound, while **during decode it becomes memory-bound because every step rereads the entire [[KV Cache]] and the weights**. MQA (all heads share one set of KV) shrinks the cache by a factor of n_heads but loses expressivity; GQA with `n_kv_heads = 4~8` is the sweet spot; MLA (DeepSeek-V2) goes further and compresses KV into a low-rank latent. To clarify: MQA/GQA is **not** an inference-time switch; it is a training architecture baked in from day 0.
- **The counterintuitive state of regularization**: with single-epoch training, ML 101 says regularization should be unnecessary, and dropout has indeed receded (among recent models only Qwen 14B still uses it), **but weight decay is widely kept at 0.1**: Andriushchenko 2023 points out that here it is not suppressing overfitting but **interacting with LR decay** so that the final phase converges to a deeper minimum, an optimizer phenomenon rather than a generalization phenomenon.
- **Long context is the only battlefield in this lecture that has not converged**: Cohere Command A / LLaMA 4 / Gemma 3-4 / OLMo 3 all take the hybrid route of "many SWA layers + a full-attention layer inserted every few layers"; Command A further has the SWA layers use RoPE and the full layers use NoPE (pure content retrieval, avoiding the "wrap-around" of RoPE's high-frequency dimensions at long range); Qwen 3.5 simply replaces the local layers with Gated DeltaNet (SSM).

## Related

- Entities: [[Stanford University]] · [[LLaMA]] · [[GPT-2]] · [[Qwen Team]] · [[NVIDIA]] · [[EleutherAI]]
- Concepts: [[Transformer]] · [[Layer Normalization]] · [[Activation Function]] · [[Softmax]] · [[KV Cache]] · [[Flash Attention]] · [[Numerical Stability]] · [[Inference Efficiency]] · [[Scaling Laws]] · [[Large Language Model]]
- [[Gated Linear Unit (GLU)]]
- [[Grouped-Query Attention (GQA)]]
- [[RMSNorm]]
- [[RoPE (Rotary Position Embedding)]]
- [[Sliding Window Attention (SWA)]]
- [[Tatsunori Hashimoto]]
- [[Pipeline Parallelism]]

## Related sources

- [[CS336 L01 - Course Overview and Tokenization]] (opening lecture of the same course: the expressivity ↔ stability ↔ efficiency triangle is grounded item by item in concrete components in this lecture)
- [[CS336 L11 - Scaling in Practice and Hyperparameter Laws]] (the drift of optimizers and hyperparameters with scale, not covered in this lecture for lack of time, is filled in there)
- [[Lecture 10 - Reproducing GPT-2 124M]] (Karpathy's from-scratch implementation, useful for comparing the default architectures of 2019 vs 2026)

> For details, see the original: `source_path`.
