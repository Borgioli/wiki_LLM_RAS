---
type: concept
aliases:
  - Logprob
  - log probability
  - log prob
domains:
  - LLM & Deep Learning
  - Interview Prep
tags: []
updated: 2026-08-03
sources: 2
---

**Logprob (log probability)** is the natural logarithm, `log p(token)`, of the probability that a [[Large Language Model]] assigns to a given token at a given position. The model outputs logits, softmax turns them into a probability distribution, and taking the log yields the logprob. It is a real number from negative infinity to 0, and the closer it is to 0, the more confident the model is.

## Why it matters

Logprobs let you use a language model as a probability density, not just as a sampler. They are the foundation of numerical stability (log-sum-exp, see [[Numerical Stability]]), sequence scoring, confidence estimation, and [[Calibration]]. [[Anthropic Research Interview Organized Prep]] includes an assigned problem: design an **LLM binary classifier** using a logprob helper. You compare the logprobs of the candidate label tokens (such as "yes" / "no") and take the higher one as the prediction. This is the standard trick for turning a generative model into a discriminator zero-shot.


## Prerequisites

- [[Softmax]] → [[Numerical Stability]] → (this concept)

[[Numerical Stability]] is a true prerequisite rather than a companion topic: half the reason logprobs take the logarithm is **numerics** -- repeated multiplication of probabilities underflows quickly, and log-sum-exp is the computable form. Only once you understand that layer does the natural question "why not just use probabilities?" have an answer.

## Key variants / lineage

- **Sequence logprob**: the logprob of a whole piece of text = the sum of the per-token logprobs (conditional chain rule), used for scoring/reranking and perplexity (perplexity = exp(-mean logprob)).
- **constrained / label logprob**: looks only at the logprobs of a few candidate tokens to do classification or multiple-choice scoring.
- **Temperature scaling**: dividing by a temperature T before softmax adjusts how sharp the distribution is, a common technique in [[Calibration]].

## vs.

- **vs. sampled output**: sampling gives one concrete text; a logprob gives the likelihood of that text (or of a particular token), and can be used for evaluation rather than generation.
- **vs. raw logits**: logits are unnormalized scores; a logprob is the log taken after normalization, so it is comparable across positions/samples.

## Related

- [[Calibration]]
- [[Numerical Stability]]
- [[Causal Language Model]]
- [[Large Language Model]]
- [[Self-Consistency]]
- [[Chain-of-Thought]]
- [[Perplexity]]
- [[Maximum Likelihood Estimation (MLE)]]

## Appears in

- [[Anthropic Research Interview Organized Prep]]

## Next

- [[Perplexity]] -- defined directly from it: $\mathrm{ppl} = \exp(-\text{mean logprob})$.
- [[Calibration]] -- before using it as a confidence score, you must first ask whether it is accurate.
- [[Speculative Decoding]] -- a less obvious use: the accept/reject criterion compares precisely the per-token probabilities of the draft and the target.
