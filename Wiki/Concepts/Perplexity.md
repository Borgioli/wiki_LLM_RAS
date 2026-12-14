---
type: concept
aliases: [Perplexity, PPL]
domains: [LLM & Deep Learning]
tags: [concept, evaluation, metric, language-modeling, scaling]
updated: 2026-08-03
sources: 1
---

**Perplexity** is the geometric mean of the inverse probability that a language model assigns to the test data: $\mathrm{ppl}(D) = (1/p(D))^{1/|D|}$. Intuitively, it equals "how many candidates, on average, the model is hesitating between at each token".

## Why It Matters

It is the only **natural** evaluation: a language model is by definition a distribution $p(x)$ over token sequences, and training is already minimizing perplexity on the training set, so measuring the same quantity on the test set is the obvious thing to do. Language modeling research throughout the 2010s did exactly this (Jozefowicz+ 2016 pushed 51.3 down to 30.0 on One Billion Word, the first clear result showing that "pure neural is the right direction").

**Counterfactual**: without perplexity, the research line of [[Scaling Laws]] could not have gotten off the ground. Its key property is that it **varies smoothly with scale**, so it can be fitted and extrapolated; downstream benchmark scores are step-like and emergent, and no curve can be fitted to them. More important is the sociology-of-science angle: before GPT-3, when the payoff from scaling was not yet obvious, it was precisely the belief that "perplexity is all you need" (driving ppl down to $\exp(H(t))$ means $p = t$, which means AGI) that rallied the effort of an entire field. Percy explicitly labels it **more faith than science**, but also acknowledges that without this North Star none of what came later would exist.

The downside is equally sharp: **perplexity is "more than you need"**. In the sentence "Stanford was founded in 1885", the token `1885` encodes world knowledge and deserves to be penalized, but the first word, and even `founded`, are not nearly as interesting. Perplexity charges a penalty for every bit of deviation, without distinction. The solution is **conditional perplexity**: condition on the prompt and measure only the response part.


## Prerequisites

- [[Causal Language Model]] → [[Logprob]] → (this concept)

It is the **only natural evaluation**: a language model is by definition a distribution over sequences, and training is already minimizing it. So of the two prerequisites, one answers "what is the model modeling" and the other answers "how do we compute it".

⚠️ Also keep both of its sides in mind: the key property is that it **varies smoothly with scale** (so it can be fitted and extrapolated, and the whole [[Scaling Laws]] line depends on this), but it is also "more than you need": it charges a penalty for every bit of deviation and does not distinguish world knowledge such as `1885` from function words at the start of a sentence.

## Variants / Lineage

- **In-distribution ppl** (train-test split on PTB / WikiText-103) → **the shift to OOD zero-shot brought by [[GPT-2]]**. One detail is easy to overlook: transfer only wins when the target dataset is **small**. GPT-2 scored 35 on PTB (SOTA at the time was 46), but on One Billion Word, where in-distribution data is plentiful, it actually fell short of the purpose-trained SOTA.
- **Perplexity disguised as something else**: LAMBADA (a cloze task scored by accuracy, but really next-token prediction, with items deliberately chosen at positions that can only be solved by relying on long context, which amounts to sharpening ppl onto the phenomenon you care about); HellaSwag (sentence completion in multiple-choice form).
- **conditional perplexity**: penalizes only the response, sidestepping incidental tokens.

## vs.

- **vs. [[Cross-Entropy Loss]]**: perplexity is the exponential of cross-entropy. Therefore the token entropy $H(t)$ is the lower bound of **cross-entropy**, and the lower bound of perplexity is $\exp(H(t))$. The lecture notes deliberately correct the colloquial misstatement on the slide, "best possible perplexity is $H(t)$".
- **vs. benchmarks ([[MMLU]] / [[GPQA]], etc.)**: perplexity measures **fit at the distribution level** and is suited to fitting scaling laws; benchmarks measure real task ability and are used to convince others. For believers in perplexity, a startlingly low number is enough; for non-believers, you must provide benchmarks.
- **vs. whether it can support a leaderboard**: this is the most practical distinction. A perplexity leaderboard **cannot be made to work**, because the contract is unverifiable: you must trust that the log-probs returned by the submitter really sum to 1, otherwise one could top the leaderboard by always returning probability 1, and this cannot be checked in a black-box manner (models such as VAEs that only give a bound additionally require trusting that the bound holds). A downstream task leaderboard, by contrast, can treat the model as a pure black box: I give the prompt, you give the response, and I compute accuracy myself. See [[Logprob]].
- **vs. [[Chatbot Arena]]-style human preference**: one measures the distribution, the other measures preference; the latter confounds style with correctness, while the former is unaffected by style but also pays no attention at all to usefulness.
- **Relationship to [[Benchmark Contamination]]**: **private data + perplexity is a naturally contamination-resistant combination**, since evaluating ppl only requires a dataset that has never been online (Percy's own example: a paper from grad school that was rejected and never released).

## Related

- [[Cross-Entropy Loss]] · [[Logprob]]: the mathematical and engineering interfaces
- [[Scaling Laws]] · [[Chinchilla Scaling]]: the biggest beneficiaries of perplexity's smoothness
- [[Benchmark Contamination]] · [[MMLU]] · [[GPQA]] · [[Chatbot Arena]]: neighbors in the evaluation lineage
- [[Tokenization]]: vocabulary design (especially `<UNK>`) can directly distort ppl
- [[GPT-2]] · [[Large Language Model]] · [[Percy Liang]]
- [[Maximum Likelihood Estimation (MLE)]]

## Appears in

- [[CS336 L12 - Model Evaluation]]

## Next

- [[Scaling Laws]]: the biggest user; downstream benchmark scores are step-like and cannot be fitted with a curve, only ppl can.
- [[Benchmark Contamination]]: when the test set leaks, ppl looks falsely better; this is its most common failure.
- [[Tokenization]]: ⚠️ comparing perplexity across tokenizers is invalid: the token count in the denominator differs.
