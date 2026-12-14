---
type: concept
aliases: [Gated Linear Unit, GLU, SwiGLU]
domains: [LLM & Deep Learning]
tags: [concept, transformer, architecture, activation, ffn]
updated: 2026-08-03
sources: 1
---
**The Gated Linear Unit (GLU)** is not an activation function but a **structural modification** of the FFN: it changes `FFN(x) = σ(xW₁)·W₂` into `FFN(x) = (σ(xW₁) ⊗ (xV))·W₂`, introducing an extra matrix `V` of the same shape as `W₁` to act as a per-dimension "gate". The heuristic behind it sits one level above activation functions: **gating is often very helpful in architecture design**.

## Why It Matters

It is among the most convergent items in CS336 L03's "cross-section of 19 independent dense models": pre-norm, [[RMSNorm]], no bias, **SwiGLU**, RoPE, GQA. Tatsu's takeaway is that *almost all credible modern language models use a gated linear unit of some kind*. Shazeer 2020 and Narang 2020 (the same group reproducing the result on the T5 architecture) both show that **under parameter-matched comparison, SwiGLU / GeGLU achieve consistently better PPL than a ReLU FFN**. The margin is small, but almost every downstream task improves, and FLOPs do not increase, so it is treated as a free win.

**What happens without it**: the model still trains. Counterexamples are readily available: GPT-3 uses GeLU and Nemotron 340B uses Squared ReLU, and both are usable models. In Tatsu's words: *GLU isn't necessary for a working model. But it's rare to see others.* This is exactly the theme that recurs throughout this lecture: **architecture choices are forgiving; a wrong choice costs only a little, it does not make the model fail to train**.

What can really go wrong is the **8/3 constant**. GLU adds a matrix V, so the parameter count goes from `2·d_model·d_ff` to `3·d_model·d_ff`; to parameter-match, `d_ff` must be scaled down to 2/3, i.e. `(8/3)·d_model ≈ 2.67`. Skip this step and your ablation is comparing not activation schemes but parameter counts, which would invalidate all of Shazeer's conclusions. Conversely, this is also a **diagnostic tool for reading papers**: if you see `d_ff/d_model ≈ 2.67`, it is a GLU model; if you see 4, it is not. LLaMA 2 70B uses 3.5 because the budget saved by [[Grouped-Query Attention (GQA)]] was reinvested in the MLP.

## Variants / Lineage

`ReLU → GeLU (an extra small dip near 0; Adam-like optimizers are more sensitive to second derivatives) → Swish (x·sigmoid(βx))` is the "progressive smoothing" line; GLU is **a separate, orthogonal line** that wraps any of the above nonlinearities in a gated structure:

| Name | First-branch nonlinearity | Formula | Main users |
|---|---|---|---|
| ReGLU | ReLU | `max(0, xW₁) ⊗ xV` | Early experiments |
| GeGLU | GeLU | `GeLU(xW₁) ⊗ xV` | T5 v1.1, Gemma 2/3/4, Phi 3 |
| SwiGLU | Swish | `Swish(xW₁) ⊗ xV` | LLaMA 1/2/3, PaLM, Mistral, OLMo |

There is no substantive difference between SwiGLU and GeGLU; **which one you pick depends on lineage** (whether you forked from LLaMA or T5). As for why they are better, the sentence at the end of Shazeer's paper, *"We offer no explanation. We attribute their success, as all else, to divine benevolence."*, remains the official answer to this day.

## vs.

- **vs. [[Activation Function]]**: an activation function is a pointwise nonlinearity, and swapping it does not change the parameter count; GLU changes the **connection structure** of the FFN (one more matrix, one more element-wise multiplication) and must be paired with 8/3 scaling for a fair comparison. Calling SwiGLU "an activation function" is common but misleading.
- **vs. [[Mixture of Experts (MoE)]]**: both modify the MLP path, and both are "gating". The difference lies in granularity and sparsity: GLU is a **dense soft gate per hidden dimension** (each dimension has its own pass-through rate, and all parameters are used); MoE is a **discrete top-K hard gate per token** (non-differentiable, requiring a load balancing loss as a safeguard), whose purpose is to decouple parameter count from FLOPs.
- **vs. switching to a cheaper activation (e.g. Squared ReLU)**: from the perspective of [[Arithmetic Intensity]], element-wise operators are all memory-bound, and the compute complexity of the activation function has almost no effect on end-to-end latency. So GLU's gains cannot come from "computing better"; they can only come from the expressive structure.

## Related

- [[Activation Function]] · [[Multilayer Perceptron]] · [[Transformer]]
- [[RMSNorm]] -- also on the "modern Transformer consensus" list
- [[Grouped-Query Attention (GQA)]] -- the reason LLaMA 2 reinvested the saved budget in the MLP
- [[Mixture of Experts (MoE)]] · [[FLOPs]] · [[LLaMA]]

## Appears in

- [[CS336 L03 - Modern Transformer Architecture Consensus]]
