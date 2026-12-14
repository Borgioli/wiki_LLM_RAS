---
type: concept
aliases: [Critical Batch Size, CB]
domains: [LLM & Deep Learning]
tags: [concept, scaling-laws, optimization, batch-size, distributed-training]
updated: 2026-08-03
sources: 1
---
**Critical Batch Size (CB)** is the inflection point of the returns from increasing batch size: it is the boundary between the **noise-limited regime** (gradient noise is still the bottleneck, and each additional sample improves optimization efficiency linearly) and the **bias-limited regime** (variance is already very low, but the local descent direction is inherently biased relative to the global optimum, so returns decay sharply). McCandlish+ 2018 defines it as $B_{crit} = E_{min}/S_{min}$: the minimum number of samples needed to reach a target loss ÷ the minimum number of steps.

## Why It Matters

Tatsu lists batch size and learning rate as **the two knobs that "must never be cargo-culted and have to be redesigned"**: the batch LLaMA used does not necessarily suit your small 8M-token dataset.

**Counterfactual**: if you don't know your own CB, you can fail in both directions. **Above CB**, each additional sample brings almost no benefit, a pure waste of compute; **below CB**, the number of steps is needlessly stretched. And the most expensive failure is already part of history: Kaplan 2020 ran all scales with **one fixed large batch**, and the CB of the small models was far smaller than that value, which amounted to training them with a too-large batch throughout, wasting samples and leaving their loss systematically high. This is one of the **three small things** that mistuned $N^*\propto C^{0.73}$ away from Chinchilla's $C^{0.5}$ (the other two: excluding the embedding and final softmax from N, and a fixed LR warmup that let small models finish training before they finished warmup). None of them is fatal on its own; the three combined created a three-year unsolved case.

On the systems side, CB is also **one of the two hard limits of data parallelism** (the other being that ZeRO cannot shard activation memory): the number of workers is bounded by CB, and beyond that you should turn to model parallelism.


## Prerequisites

- [[Data Parallelism]] → [[Backpropagation]] → (this concept)

[[Data Parallelism]] is a hard prerequisite: CB is **one of the two hard limits of DP** (the other being that ZeRO cannot shard activation memory). The number of workers is bounded by it, and beyond that you should turn to model parallelism. Outside the multi-GPU context, "how large a batch is appropriate" looks like just a hyperparameter tuning question, but it actually determines the shape of the entire parallelism strategy.

⚠️ The most expensive failure is already part of history: Kaplan 2020 ran all scales with one fixed large batch, so the small models had a too-large batch throughout. This is one of the three small things that mistuned $N^*\propto C^{0.73}$ away from Chinchilla's $C^{0.5}$.

## Variants / Lineage

Two ways to estimate it:
1. **Sweep method**: fix a target loss → sweep batch size B → record the number of steps S and samples E = S×B needed to reach that loss → fit the asymptotic $S_{min}$ and $E_{min}$ → $B_{crit}=E_{min}/S_{min}$. What this picks is **the sweet spot where you pay about 2× on each side**: you pursue neither the fewest steps (which would require an infinite batch) nor the fewest samples (which would require the smallest batch).
2. **Shortcut formula (no sweep needed)**: $B_{crit} \approx \mathrm{Tr}(\mathrm{Cov}(g)) / \|\mathbb{E}[g]\|^2$, i.e., noise magnitude ÷ signal magnitude. The stronger the signal is relative to the noise, the less you can benefit from a large batch; the noisier it is, the larger the batch you can use.

The key scaling property, and the reason it appears in the scaling laws lecture: **$B_{crit}$ and target loss also follow a power law, and the lower the target loss, the larger the CB**. The intuition is that the finer the difference you want to resolve (loss from 2.1 to 2.05), the larger the ratio of noise to true signal. The engineering implication: the effective batch of frontier training reaching **4M–16M tokens/step** is not a matter of taste; the loss they are chasing is already low enough. This also incidentally explains why data parallelism is naturally feasible at large scale.

## vs.

- **vs. [[Gradient Accumulation]]**: GA is the implementation means of **assembling** the target global batch (especially when the pipeline bubble forces you to use a large batch); CB is the **upper bound** of that target itself. GA helps you reach CB but cannot help you break through it.
- **vs. [[Learning Rate Schedule]]**: LR is the twin of batch size, and the two must be tuned together. But LR has theories for cross-scale transfer such as [[Maximal Update Parametrization (muP)]], whereas CB has none and can only be measured.
- **vs. [[Chinchilla Scaling]]**: Chinchilla answers "how many tokens in total and how large a model", while CB answers "how many tokens to feed at each step". The two are entangled in the Kaplan case: a wrongly set CB directly contaminates the compute-optimal curve you fit.
- **vs. ordinary batch size tuning**: CB is not "the B that measures best" but **the inflection point between the noise and bias segments**. Even if gradient variance is reduced to 0, an SGD step still only moves in the local descent direction, and this bias is the real ceiling for large batches.

## Related

- [[Scaling Laws]] · [[Chinchilla Scaling]] · [[IsoFLOP Profiling]]
- [[Learning Rate Schedule]] · [[Maximal Update Parametrization (muP)]] · [[Hyperparameter Tuning]]
- [[Gradient Accumulation]] · [[3D Parallelism]] · [[Tensor Parallelism]]
- [[Tatsunori Hashimoto]]: lead instructor of the CS336 scaling unit
- [[FLOPs]]
- [[Data Parallelism]]
- [[Fully Sharded Data Parallel (FSDP)]]

## Appears in

- [[CS336 L09 - Scaling Laws Basics]]

## Next

- [[Chinchilla Scaling]]: the other end of that three-year unsolved case.
- [[3D Parallelism]]: where to go after hitting CB.
- [[Policy Gradient]]: the shortcut estimate $B_{\mathrm{crit}} \approx \mathrm{Tr}(\mathrm{Cov}(g))/\|\mathbb{E}[g]\|^2$ is just "noise ÷ signal", the same intuition as variance reduction in RL.
