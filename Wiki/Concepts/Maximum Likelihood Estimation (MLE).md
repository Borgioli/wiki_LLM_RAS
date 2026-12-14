---
type: concept
aliases: [Maximum Likelihood Estimation, MLE, Maximum Likelihood]
domains: [Interview Prep, LLM & Deep Learning]
tags: [concept, statistics, estimation, probability, interview]
updated: 2026-08-03
sources: 4
---
**Maximum Likelihood Estimation (MLE)** means "pick the parameter $\theta$ that makes the observed data most likely to occur": $L(\theta)=\prod_i p(x_i;\theta)$, $\hat\theta_{\text{MLE}}=\arg\max_\theta L(\theta)$. The standard recipe is to take the logarithm, turning the product into a sum $\ell(\theta)=\sum_i\log p(x_i;\theta)$, set the derivative to zero and solve for $\hat\theta$, then use the second derivative or the endpoints to confirm that it is a maximum rather than a minimum.

## Why it matters

It is **the bridge between statistical estimation and the training objective of deep learning**. [[Alisa Liu Interview Math Notes]] writes this as a one-line equivalence: model training that minimizes the [[Cross-Entropy Loss|CE loss]] $-\frac1N\sum_i\log p(x_i)$ **is the same as** maximizing the log-likelihood $\sum_i\log p(x_i)$ -- "make the observed data as likely as possible".

**What would happen without it**: the only explanation left for CE loss would be "a differentiable function that happens to work well". [[Perplexity]] is considered the most natural evaluation measure for language models ([[CS336 L12 - Model Evaluation]]: a language model is by essential definition a probability distribution $p(x)$ over token sequences, and the most natural way to evaluate a distribution is perplexity / log loss) precisely because the training objective is MLE in the first place -- what is evaluated and what is trained are the same quantity. The ELO of Chatbot Arena in the same lecture is also MLE: scores are fitted by **maximizing the probability of all observed pairwise preferences**. Without the language of MLE, these three things (training loss, perplexity, preference ranking) could only be discussed separately, each in its own terms.

## Variants / Family

- **Three examples you must memorize** (the original interview notes give full derivations): Bernoulli$(p)$ → $\hat p=k/n$, i.e. the **sample frequency**; Exp$(\lambda)$ → $\hat\lambda=n/\sum_i x_i$, i.e. the **reciprocal of the sample mean** (which makes sense, since the mean of $\mathrm{Exp}(\lambda)$ is $1/\lambda$); Uniform$(0,\theta)$ → $\hat\theta=\max_i x_i$.
- **The Uniform case is a counterexample to the "set the derivative to zero" recipe**: the likelihood is $1/\theta^n$ with the constraint $\theta\ge\max x_i$, it is not differentiable at the optimum, and the solution can only be read off directly from monotonicity. **When you encounter a distribution whose support depends on the parameter, check the constraint before you start writing.**
- **Three tiers of parameter estimation** (the "problem features → which tool to use" mapping table at the start of the notes): MLE / MAP / Bayesian update. MLE uses only the likelihood, MAP multiplies in a prior, and Bayesian keeps the entire posterior.
- **The accompanying evaluation framework**: $\mathrm{bias}[\hat\theta]=\mathbb E[\hat\theta]-\theta$, $\mathrm{var}(\hat\theta)$, and $\mathrm{MSE}(\hat\theta)=\mathrm{bias}^2+\mathrm{var}$. An estimator is a function of the data and the data are random, so $\hat\theta$ is itself a random variable -- this is the prerequisite for understanding bias-variance.

## vs.

- **vs. [[Cross-Entropy Loss]]**: two notations for the same objective. CE **minimizes** $-\frac1N\sum\log p$, MLE **maximizes** $\sum\log p$; they differ only in sign and $1/N$. Use the language of MLE when discussing "what distribution the model is fitting", and the language of CE when discussing "what gets backpropagated".
- **vs. [[Negative Log-Likelihood]]**: NLL is the **quantity** obtained by negating the MLE objective function; MLE is the **procedure** (argmax). The two are often used interchangeably, but one is a scalar and the other is an estimation principle.
- **vs. MAP / Bayesian**: MLE is the special case of MAP with a uniform prior; MAP gives a point estimate, while Bayesian inference gives a posterior distribution. With few samples MLE has high variance (the $\max x_i$ in the Uniform example systematically underestimates $\theta$, so it is biased), and this is when a prior matters.
- **vs. regression that minimizes MSE**: the two are equivalent under a Gaussian noise assumption, but this is a **coincidence brought about by the assumption**, not a definition -- switch to a Bernoulli likelihood and MLE gives CE rather than squared error.

## Related

- [[Cross-Entropy Loss]] · [[Negative Log-Likelihood]] · [[Logprob]] · [[Perplexity]]
- [[Chatbot Arena]] -- ELO scores are fitted precisely by MLE on pairwise preferences
- [[Uncertainty Quantification]] -- downstream of the bias / variance / MSE decomposition
- [[Markov Decision Process (MDP)]] · [[Dynamic Programming]] -- the other two main threads of the same interview notes

## Appears in

- [[Alisa Liu Interview Math Notes]]
- [[CS336 L12 - Model Evaluation]]
- [[QE Data Science - Syllabus]] -- qualifying exam Data Science syllabus: one of the core topics under statistical inference
- [[QE Information and Learning - Review Notes]] -- qualifying exam review: ML = MAP under a uniform prior; likelihood ratio tests and Neyman–Pearson
