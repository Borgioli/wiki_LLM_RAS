---
type: concept
aliases: [Mid-training, Two-phase Training]
domains: [LLM & Deep Learning]
tags: [concept, training-pipeline, post-training, data-mixture, sft]
updated: 2026-08-03
sources: 1
---
**Mid-training (two-phase training)** means **mixing** instruction data and high-quality data **into the decay phase at the end of pre-training** (the stretch where the learning rate is decayed to its lowest), followed by a short round of proper [[Supervised Fine-Tuning]], rather than keeping pre-training and post-training completely separate. It is something almost every large model does today, yet very few publicly admit to.

## Why It Matters

- **It lets instruction tuning scale along with pre-training**. SFT data is several orders of magnitude smaller than pre-training data; once mixed into the pre-training data stream, the same batch of instruction data receives a far larger amount of effective training.
- **Counterfactual**: if SFT is done in one shot only after pre-training has completely finished, much of the pre-training capability gets "trampled" (catastrophic forgetting); the decay phase has the lowest learning rate and is closest to the deployment state, making it the most cost-effective place for high-quality data. Miss it, and the same data is either diluted by higher learning rates or can only be added at a smaller scale in the after-the-fact SFT stage.
- **It has diluted the term "base model"**. The traditional meaning is "only next-token prediction on internet data", but today's base models already have chat datasets such as UltraChat mixed in; the lecturer calls this a pet peeve. When reading any paper that says "we start from a base model", you must take this into account.
- **Public examples are rare**: miniCPM and jetMoE are among the few models that fully document the two-phase process (miniCPM's second phase mixes in Stack Exchange QA, UltraChat and various SFT datasets, with the share of ordinary web data greatly reduced). The scarcity of information has the same cause as the secrecy around post-training.
- **There is still no algorithm**: data mixture ratios rely on trial and error + intuition. In practice, many cheap ablations (small models or short runs) are run on the decay phase to estimate the contribution of each data domain, which is then fed back into the mixture decision.

## vs.

- **vs. [[Supervised Fine-Tuning]]**: SFT is a separate training stage after pre-training, whose goal is to **extract** behaviors the model has already internalized; mid-training happens **inside** pre-training (the decay phase). Today the two are usually used in sequence rather than as alternatives: mix first, then add a short round of SFT.
- **vs. [[Post-Training]]**: post-training covers the whole alignment pipeline of SFT + RLHF/RLVR and deals with "changing behavioral trade-offs"; mid-training still operates under the next-token prediction objective and only changes the data distribution and the position in the learning rate schedule.
- **vs. ordinary data mixing schedules**: what makes mid-training special is not "changing the mixture" but **the timing of the change**: the low learning rate of the decay phase gives this data a much greater influence weight than the same number of tokens would have early in training.

## Related

- [[Supervised Fine-Tuning]] · [[Post-Training]] · [[RLHF]]
- [[Learning Rate Schedule]] · [[WSD Learning Rate]] · [[Data Mixing]] · [[Synthetic Data]]
- [[Large Language Model]] · [[Tatsunori Hashimoto]]

## Appears in

- [[CS336 L15 - Mid-training and Post-training]]
