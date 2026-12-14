---
type: concept
aliases: [NLL, Negative Log-Likelihood]
domains: [LLM & Deep Learning]
tags: [concept, deep-learning]
updated: 2026-08-03
sources: 2
---
**Negative Log-Likelihood (NLL)** is the standard training loss for language models and probabilistic classifiers: take the logarithm of the probability the model assigns to the true label, negate it, and average over the data. Minimizing it is equivalent to maximum likelihood estimation (MLE).

## Why It Matters
- It translates "make the model assign high probability to the training data" into a differentiable scalar objective that can be optimized by gradient descent; taking the log turns a product into a sum and avoids underflow from multiplying probabilities.
- For next-token prediction, the average NLL is the core evaluation metric for a [[Large Language Model|language model]], and its exponential is the perplexity.
- When paired with [[Softmax]], it is the [[Cross-Entropy Loss|cross-entropy loss]]; the two are exactly equivalent under one-hot labels.

## vs.

- **vs. [[Cross-Entropy Loss]]**: **exactly equivalent** under one-hot labels; the only difference is the starting point -- NLL starts from **likelihood** (maximizing the probability the model gives to the data), while cross-entropy starts from **the distance between two distributions** (and therefore naturally supports soft labels and knowledge distillation). At the API level, `nll_loss` takes log probabilities, whereas `cross_entropy` takes logits and includes [[Softmax]] internally.
- **vs. [[Perplexity]]**: $\mathrm{ppl} = \exp(\text{average NLL})$ -- two units for the same quantity. NLL is measured in nats and is convenient to optimize; perplexity converts it into "the equivalent number of equally likely choices", which is easier for humans to read and compare.
- **vs. MSE**: MSE corresponds to a Gaussian likelihood, while NLL is the more general form (swapping the distribution yields a different loss). The problem with using MSE directly for classification is that the gradient vanishes in the saturated region of [[Softmax]], whereas the gradient of NLL is exactly $\hat y - y$.

## Related
- [[Cross-Entropy Loss]]
- [[Softmax]]
- [[Large Language Model]]
- [[makemore]]
- [[Maximum Likelihood Estimation (MLE)]]

## Appears in
- [[Lecture 02 - makemore Bigram Language Model]]
