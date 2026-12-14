---
type: concept
aliases: [RMSNorm, RMS Norm, Root Mean Square Normalization]
domains: [LLM & Deep Learning]
tags: [concept, architecture, normalization, arithmetic-intensity, transformer]
updated: 2026-08-03
sources: 3
---
**RMSNorm** (Zhang & Sennrich 2019) strips out both the mean subtraction and the bias from [[Layer Normalization]], rescaling using only the second moment: `y = x / sqrt(mean(x²) + ε) · γ`. It is one of the five "almost untouchable" consensus choices for dense LMs in 2026 (pre-norm + RMSNorm + SwiGLU + RoPE + GQA).

## Why it matters

- **Its victory has nothing to do with expressiveness; quite the opposite**: LayerNorm is strictly more powerful (it adds mean subtraction and a bias), so from an expressiveness standpoint there is no reason to switch. The reason to switch is that **runtime ≠ FLOPs** -- LayerNorm accounts for only **0.17% of a transformer's total FLOPs, yet can consume 25% of wall-clock time** (Ivanov 2023). This is because everything it does is element-wise reduction, with extremely low [[Arithmetic Intensity]] (~1, far below the H100's critical value of ~295), so the GPU's compute units sit idle while all the time goes into moving data.
- **Counterfactual**: continuing to use LayerNorm and keeping the bias amounts to **throwing away 5–15% of wall-clock time in a place where removing it costs no performance** -- dropping mean subtraction saves one read pass over x, and dropping the bias saves the storage and read of one tensor, while each block calls norm at least 2 times and the whole model calls it dozens to hundreds of times. Narang 2020 measured that after switching to RMSNorm, steps/second went up and loss even dropped slightly (this "better" was a pleasant surprise that nobody had guaranteed). Removing the bias from all linear layers follows the same logic, with the added benefit of one fewer stability hazard caused by logit offsets.
- **It is the cleanest teaching example of "FLOPs ≠ runtime"**: the same transformer houses both compute-bound matmuls (which consume the FLOP budget) and memory-bound normalization (which consumes the wall-clock budget), and the battleground of architecture optimization is the latter.
- **An epistemological side note**: nobody could have deduced a priori that "removing the bias is fine". This kind of knowledge is **a posteriori, empirical, and collective** -- consensus only forms after the community has run hundreds of ablations, which is also why CS336 L03 presents architecture through a survey lens rather than through derivations.

## Variants / lineage

After LayerNorm → RMSNorm, norms actually got "sprinkled everywhere" in the transformer:
- **pre-norm** (the only placement that everyone agrees on, with the mantra "keep your residual stream clean"), the sole exception being OPT-350M;
- **non-residual post-norm** (Grok / Gemma 2 / OLMo 2) and **double norm** -- "if something goes wrong, add more norms" has been repeatedly validated as effective;
- **QK norm**: Q and K each pass through an RMSNorm layer before entering the softmax. It migrated from the multimodal community (Idefics / Chameleon) back to language models, is now standard, and is used to stop numerical blow-up in attention [[Softmax]].

## vs.

- **vs. [[Layer Normalization]]**: LayerNorm ⊃ RMSNorm (the former additionally has mean subtraction and a bias). The difference lies not in what they can express, but in how many tensors must be read and written on each call. The models still using LayerNorm are earlier ones such as OPT, GPT-J, and BLOOM.
- **vs. [[Batch Normalization]]**: BN computes statistics along the batch dimension, so its training/inference behavior is inconsistent and depends on batch size; RMSNorm, like LayerNorm, computes statistics along the feature dimension, independently for each sample -- this is the prerequisite for its use in autoregressive language models.
- **vs. stability techniques such as z-loss / logit soft-cap**: RMSNorm's motivation is first and foremost systems (saving memory movement), with stability as a by-product; z-loss (`α·(log Z)²`) and soft-cap (`c·tanh(logits/c)`) are purely for numerical stability, and soft-cap **does hurt performance** -- the model can no longer express "extreme confidence".

## Related

- [[Layer Normalization]] · [[Batch Normalization]] · [[Numerical Stability]] · [[Softmax]]
- [[Arithmetic Intensity]] · [[Transformer]] · [[Gated Linear Unit (GLU)]] · [[RoPE (Rotary Position Embedding)]]

## Appears in

- [[CS336 L03 - Modern Transformer Architecture Consensus]]
- [[QE Neural Networks - Week 7]] -- ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models
