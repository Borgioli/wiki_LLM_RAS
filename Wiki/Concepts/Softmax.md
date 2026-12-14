---
type: concept
aliases: [Softmax, normalized exponential, soft maximum]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-10-25
sources: 7
---
**Softmax** takes a set of real-valued logits, exponentiates and then normalizes them into a probability distribution that sums to 1. It is the standard operation at the output layer of classification and language models.

## Why It Matters
- It converts a neural network's raw scores into probabilities that are interpretable and pair directly with [[Cross-Entropy Loss|cross-entropy loss]] / [[Negative Log-Likelihood|negative log-likelihood]].
- **Temperature**: divide the logits by T before softmax. The higher T is, the flatter the distribution (more random sampling); the lower, the sharper (more deterministic). It is a key knob in LLM sampling.
- **Numerical stability**: subtract the maximum logit before computing (the log-sum-exp trick) to avoid overflow in exp; correct usage also depends on `keepdim` in [[Tensor Broadcasting|tensor broadcasting]].


## Prerequisites

- [[Embedding]] → (this concept)

The prerequisites are shallow, but its dual identity is worth pointing out: softmax is both the **classification head** (turning logits into a distribution over the vocabulary) and the **weight normalization** inside attention. In this vault, the latter identity matters more: the entire [[Linear Attention]] line of work is defined by "throwing it away".

## vs.

- **vs. sigmoid**: sigmoid is elementwise and independent, with outputs that do not affect one another, which suits **multi-label** problems (something can be both a cat and black); softmax forces normalization so that classes compete, which suits **mutually exclusive single-label** problems. The consequence of misuse is very concrete: using softmax on a multi-label task makes the model learn that it "must pick one". The change from [[CLIP]] → SigLIP is exactly this case: replacing softmax with pairwise sigmoid decouples the loss from the batch size.
- **vs. [[Cross-Entropy Loss]]**: softmax is a **normalization operation**, cross-entropy is a **loss**. In practice the two are almost always fused into one step (`F.cross_entropy`), not for convenience but for [[Numerical Stability|numerical stability]]: computing them separately first materializes an intermediate exp result that may overflow.
- **vs. argmax**: softmax is a **differentiable relaxation** of argmax and degenerates to argmax as the temperature $T \to 0$. This is why it can sit on the backpropagation path, and it is also the physical meaning of the temperature knob.
- **vs. the softmax that gets thrown away in [[Linear Attention]]**: ⚠️ note that the softmax inside attention and the softmax at the output layer are **the same function in two different roles**. The former does weight normalization (discarding it gives $O(n)$ complexity at the cost of expressiveness), while the latter does the conversion to probabilities (it cannot be discarded, otherwise the output is not a distribution).

## Related
- [[Cross-Entropy Loss]]
- [[Negative Log-Likelihood]]
- [[Logprob]]
- [[Numerical Stability]]
- [[Tensor Broadcasting]]
- [[Transformer]]
- [[CLIP]]
- [[Kernel Fusion]]
- [[Linear Attention]]
- [[RMSNorm]]
- [[RoPE (Rotary Position Embedding)]]
- [[Triton]]

## Appears in
- [[Lecture 02 - makemore Bigram Language Model]]
- [[A Fix for Softmax and Cross-Entropy]] — ⚠️ **max-shift only prevents overflow and does not preserve precision**: when the margin $m>p\ln2$ (bf16 ≈ 5.5 / fp32 ≈ 16.6 / fp64 ≈ 36.7), $1+e^{-m}$ rounds to 1, and the gradient at the argmax slot becomes zero while the others do not (Softmax Collapse); the fix is to move the largest term out of the LSE, combine using softplus, and write a literal 0 into the target slot

## Next

- [[Flash Attention]] — online softmax is the mathematical precondition for its tiling to work: softmax can be computed incrementally in blocks without first seeing all the logits.
- [[Linear Attention]] — what you get after throwing away softmax ($O(n)$ and the duality with RNNs) and what you lose (this step is lossy).
- [[Calibration]] — whether the number output by softmax can be trusted as a probability is a separate question.
