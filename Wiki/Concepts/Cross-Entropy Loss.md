---
type: concept
aliases: [Cross-Entropy, Cross-Entropy Loss]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-10-25
sources: 7
---
**Cross-Entropy Loss** measures the discrepancy between the predicted probability distribution and the target distribution; with one-hot labels it reduces to the negative log of the true-class probability, is exactly equivalent to [[Negative Log-Likelihood|negative log-likelihood]], and is the default loss for classification and language models.

## Why it matters
- PyTorch's `F.cross_entropy` fuses [[Softmax]] + log + NLL into a single step: it is numerically more stable (it applies log-sum-exp to the logits, subtracting the maximum, to avoid overflow), and it is faster because it skips explicit intermediate tensors.
- In the [[makemore]] MLP, [[Andrej Karpathy]] stresses using `F.cross_entropy` rather than a handwritten softmax+NLL, precisely for the sake of [[Numerical Stability|numerical stability]].

## vs.

- **vs. [[Negative Log-Likelihood]]**: **exactly equivalent** with one-hot labels -- in the cross-entropy $-\sum_i y_i \log \hat y_i$ only the true-class term is nonzero, which is precisely NLL. The only difference is the framing: cross-entropy starts from the **distance between two distributions** (and therefore naturally supports soft labels and knowledge distillation), whereas NLL starts from **likelihood**. PyTorch's `nll_loss` takes log probabilities, while `cross_entropy` takes logits and includes the softmax internally.
- **vs. MSE (mean squared error)**: using MSE for classification yields **nearly vanishing gradients** -- the derivative tends to zero in the saturation region of softmax, whereas the gradient of cross-entropy is exactly $\hat y - y$, which is clean in form and does not saturate. This is the substantive reason why classification defaults to cross-entropy rather than MSE, not mere habit.
- **vs. [[Perplexity]]**: two readings of the same quantity. Perplexity $= \exp(\text{mean cross-entropy})$ -- cross-entropy is measured in nats and is convenient for optimization, while perplexity converts it into "the effective number of equally probable choices" and is convenient for human reading.

## Related
- [[Negative Log-Likelihood]]
- [[Logprob]]
- [[Softmax]]
- [[Numerical Stability]]
- [[Multilayer Perceptron]]
- [[makemore]]
- [[Perplexity]]
- [[Cross-Entropy Method (CEM)]]
- [[Maximum Likelihood Estimation (MLE)]]

## Appears in
- [[Lecture 03 - makemore MLP Language Model]]
- [[A Fix for Softmax and Cross-Entropy]] — in standard CE, the target gradient $q_t-1$ on high-confidence samples is rounded to 0 and the gradients do not sum to 0; the fixed formulation is $L=\mathrm{softplus}(-m)$. Soft-target CE suffers from catastrophic cancellation when teacher and student are close, so $q-p$ must be computed directly from $z^S-z^T$ in log space using `expm1`/`log1p`
- [[QE Data Science - Syllabus]] -- Qualifying exam Data Science syllabus: information theory topics (cross-entropy, KL divergence)
- [[QE Information and Learning - Review Notes]] -- Information-theoretic view: the expected code length when encoding with the wrong distribution $q$ is $\approx H(p)+D(p\Vert q)$, i.e. the cross-entropy
