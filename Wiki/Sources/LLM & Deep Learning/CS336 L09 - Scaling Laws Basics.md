---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_09_scaling_laws_claude]]"
authors: Tatsu Hashimoto
venue: Stanford CS336 (LLM from Scratch), Spring 2026
date: 2026
tags: [course, scaling-laws, chinchilla, compute-optimal, batch-size]
updated: 2026-08-03
---

## TL;DR

The scenario: someone hands you 10000 B200s for a month (about 1e25 FLOPs), and you get only **one** shot at deciding N, D and the full set of hyperparameters; the old route of sweeping hyperparameters on the large model is now physically impossible. The promise of scaling laws is "experiment repeatedly at small scale, deploy once at large scale". This lecture thoroughly covers where power laws come from, how to fit them and when they deceive you, landing on a counterintuitive conclusion: **scaling laws are not magic but engineered**. What they measure is whether your particular recipe can scale; if the recipe is badly tuned, the curve will mislead you. The historical puzzle of Kaplan vs Chinchilla is the best case study for this statement.

## Key contributions / claims

- **The intuition for power laws comes from statistics, not mysticism**: taking the log of the mean-estimation error $\sigma^2/n$ gives a scaling law with slope -1; anything of the form `1/n^α + constant` is a straight line on log-log axes. However, the measured exponents for neural LMs are only **-0.1 to -0.3** (Hestness 2017: speech ≈ -0.1, MT ≈ -0.3; Kaplan 2020: LM ≈ -0.1), corresponding to "something like nonparametric estimation in a 10-dimensional space" (the interpretation of Bahri 2021, which Tatsu says he "doesn't quite buy").
- **"The slope almost never changes; interventions only shift the intercept"**: an empirical regularity that recurs throughout the lecture. Even an intervention as drastic as SGD vs Adam only shifts the intercept. Corollary one: the thing to worry about with a new trick is not whether it can gain some points, but **whether it can change the slope**, and changing the slope is extremely rare. Corollary two: data mixing laws are not used much in industry, because since the mix only changes the intercept, "pick the best mix at small scale and scale it up directly" is good enough; **here the scaling law has become a tool for proving that it need not be used**.
- **The sweet spot for repetition is about 4 epochs** (Muennighoff+ 2023): within it, repeated data is almost equivalent to fresh data; beyond it, the effective data $D + U_d(1-e^{-R/R_d^*})$ saturates quickly. The deeper implication is that the data strategy itself should switch with scale.
- **The optimal strength of a data filter is a function of compute**: with little compute, filter aggressively; frontier labs, by contrast, have to relax the filter (otherwise the high-quality data is not even enough for one pass). A static filter is necessarily suboptimal under scaling.
- **Critical batch size** (McCandlish+ 2018): the inflection point between the noise-limited and bias-limited regimes, $B_{crit} = E_{min}/S_{min}$, with the quick estimate $\approx \mathrm{Tr}(\mathrm{Cov}(g))/\|\mathbb{E}[g]\|^2$. The counterintuitive part: **the lower the target loss, the larger the CB**. This is exactly why the effective batch in frontier training reaches 4M–16M tokens, and it also explains why data parallelism is feasible at large scale.
- **The root cause of Kaplan (N\* ≈ C^0.73) vs Chinchilla (N\* ≈ C^0.5, D/N ≈ 20) is three small things compounding** (Pearson & Song 2024 / Carmon's group): (1) N excluded both the input embedding and the final softmax (which make up a large share at small scale, so N is systematically underestimated); (2) a fixed LR warmup meant that small models finished training before completing warmup, so their losses were uniformly too high; (3) a single large batch size exceeded the CB of the small models, wasting samples. None of them is fatal on its own, but the three combined created a three-year puzzle. More strikingly, Pearson & Song **did not train a single model**, and proved using simulation alone that "restricting to a low-compute range + excluding the embedding" inevitably yields a Kaplan-like exponent.
- **The three Chinchilla methods and the vindication of Method 3**: lower envelope / **IsoFLOPs** (Tatsu's favorite: fix C, sweep N, fit the minimum of a parabola; robust to noise and comes with a built-in sanity check) / joint parametric fit. For years Method 3 gave α≈0.46 and β≈0.54, inconsistent with the first two methods; Epoch AI (Besiroglu+ 2024) **digitized the figures** in the paper to recover the training points and refit them, and found that the original had under-fit: "the Chinchilla authors were more right than they themselves thought".
- **Over-training is now the industry norm**: tokens/param has gone from 3 for GPT-3 → 20 for Chinchilla → 110 for Mistral 7B → **215 for Llama 3 70B**. This is because the objective has long since ceased to be `loss ↓ s.t. train_compute ≤ C`, and is now the total cost of training + inference over the whole lifecycle. The more a model is used, the more it pays to spend on training cost up front.
- **Two disciplines**: do scaling on the upstream metric (perplexity) and study transfer to downstream separately (Tay 2023 counterexample: NL-12, which had the best perplexity, lost to NL-32 XL on benchmarks); when fitting, you must keep **held-out runs** to validate the extrapolation. Marin fitted at 1e21, **pre-registered** its prediction, then actually trained at 1e23 with an error < 0.05, which is exactly this kind of auditable evidence. A by-product: the scaling curve can serve as a ground-truth line for debugging while a big run is in progress, and any deviation from it is an anomaly.

## Related entities and concepts

- Entities: [[Stanford University]] · [[OpenAI]] · [[Google DeepMind]] · [[LLaMA]] · [[NVIDIA]]
- Concepts: [[Scaling Laws]] · [[Chinchilla Scaling]] · [[FLOPs]] · [[Learning Rate Schedule]] · [[Hyperparameter Tuning]] · [[Large Language Model]] · [[Inference Efficiency]]
- [[Critical Batch Size]]
- [[IsoFLOP Profiling]]
- [[Maximal Update Parametrization (muP)]]

## Related sources

- Adjacent lectures in the same course: [[CS336 L08 - Multi-GPU Parallelism and 3D-4D Composition]] · [[CS336 L10 - Inference Optimization and KV Cache]] (the motivation for over-training comes precisely from the inference economics of L10)
- [[CS336 L01 - Course Overview and Tokenization]] (this lecture delivers on the "scaling recipe" and `C ≈ 6·N·D` set up in the first lecture)
- [[Lecture 08 - GPT Training Pipeline and RLHF]] (the same observation from Karpathy's side: "the number of tokens matters more than the number of parameters")

> For details, see the original: `source_path`.
