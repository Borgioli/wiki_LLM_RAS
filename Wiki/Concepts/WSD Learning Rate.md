---
type: concept
aliases: [WSD Learning Rate, warmup-stable-decay, Trapezoidal Learning Rate]
domains: [LLM & Deep Learning]
tags: [concept, learning-rate, scaling-laws, training-recipe, optimizer]
updated: 2026-08-03
sources: 1
---
**WSD (warmup-stable-decay) learning rate** is a trapezoidal learning rate schedule: warmup (a fixed number of steps, independent of the training horizon) → stable (a long period of constant LR, taking up the vast majority) → decay (the final 10–20%, rapidly decaying to about 10% of the peak). It comes from MiniCPM (Hu et al. 2024).

## Why It Matters

What it solves is the **curse of the cosine schedule**: cosine requires the total budget to be known *before* training starts, otherwise the shape of the curve cannot be determined. So after training a model on 4M sequences, if you want the 8M result, you **cannot continue training from the 4M endpoint — you must retrain from scratch**.

**Counterfactual**: without WSD, the cost of fitting a [[Chinchilla Scaling]] curve is **O(n²)** — every additional data point requires rerunning an entire run from zero. With WSD, because the LR is constant during the stable phase, you can **roll back from any checkpoint in the stable phase**: train one long run that stays in stable the whole way, save checkpoints periodically, and when you want the result for a certain data amount $D$, roll back to the corresponding checkpoint, append a short stretch of stable, and then do a separate decay. All values of $D$ share the same stable trunk, each decaying into its own branch. Each point still needs its own decay, but decay accounts for only about 10% of the total cost — bringing the cost back to close to **O(n)**. This is what makes [[IsoFLOP Profiling]] and sweeps along the data dimension affordable.

## Performance

In comparison plots, the WSD curve "always looks a bit funky": before decay it appears to lag noticeably behind, then as soon as it enters decay it suddenly makes up the whole gap, ultimately drawing level with or even occasionally overtaking cosine. Tatsu's informal verdict is that **cosine is often slightly better, but WSD is essentially just as good**, and it does not require rerunning in order to continue training — a very versatile default.

A by-product insight worth noting on its own: **the contribution of end-of-training annealing to final performance is surprisingly large**. People who have not played with LR decay will underestimate how decisive the step of "annealing the LR to zero" is.

## Variants / Lineage

- **Original MiniCPM version**: a single decay segment, about 10% of the total, with a final LR ≈ 10% of peak (some implementations anneal to near 0).
- **The piecewise-linear schedule of the DeepSeek line**: also belongs to the WSD family, used to make Chinchilla scaling cheaper.
- **Two-stage decay variant** (10% each): CS336 L11 mentions a case that adopted it; Tatsu said he was unsure of the motivation, and the practice later "didn't really catch on".

## vs.

- **vs. cosine schedule**: the difference lies not in the final loss (basically comparable) but in **whether it can be reused**. Cosine bakes the total budget into the shape of the curve, while WSD defers that decision until the decay branch — this is a design about *composability* rather than *convergence quality*.
- **vs. [[Maximal Update Parametrization (muP)]]**: these are two different things that MiniCPM is remembered for. μP deals with **hyperparameters drifting with scale** (making the optimal LR scale-invariant), while WSD deals with **hyperparameters being coupled to training length** (decoupling the schedule from the horizon). They are orthogonal and often used together.
- **vs. directly fitting scaling laws for hyperparameters (the DeepSeek line)**: that route accepts that the optimal LR will change and only requires it to be predictable; WSD does not address "what the optimal LR is", only "whether the schedule shape has to be bound to a budget in advance".

## Related

- [[Learning Rate Schedule]] · [[Hyperparameter Tuning]]
- [[Chinchilla Scaling]] · [[Scaling Laws]] · [[IsoFLOP Profiling]]
- [[Maximal Update Parametrization (muP)]] · [[Muon]]
- [[Mid-Training]] —— likewise focuses attention on the final stage of training
- [[Tatsunori Hashimoto]]

## Appears in

- [[CS336 L11 - Scaling in Practice and Hyperparameter Laws]]
