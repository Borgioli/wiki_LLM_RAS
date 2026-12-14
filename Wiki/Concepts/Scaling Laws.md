---
type: concept
aliases:
  - Scaling Laws
  - AI Scaling Laws
  - Chinchilla Scaling
  - Chinchilla
domains: [LLM & Deep Learning, Podcasts, Blog]
tags: []
updated: 2026-11-02
sources: 26
---

**Scaling Laws** are empirical power-law relationships between model performance (usually measured by pretraining loss) and the number of model parameters P, the amount of training data D, and the total compute C. Kaplan et al. (2020, [[OpenAI]]) were the first to study them systematically, and the Chinchilla paper by Hoffmann et al. (2022, [[Google DeepMind]]) gave the compute-optimal ratio: for a fixed total compute budget C, D ≈ 20P is optimal, meaning that the amount of data should grow in proportion to the number of parameters (rather than following the then-mainstream approach of "fixed data, ever more parameters").

## Why It Matters

Scaling Laws established empirically the predictability of "more compute = better models", shifting AI R&D from trial and error toward engineering planning. In several talks and in the [[Lex Fridman]] interview, [[Jensen Huang]] summarized scaling as four tracks: pretraining (parameters × data), [[Post-Training]] (SFT/RLHF), [[Test-Time Compute]] (inference compute), and Agent (compute for action sequences). Each track converges on continued growth in compute demand, which provides theoretical support for the demand for [[NVIDIA]] GPUs.


## Prerequisites

- [[FLOPs]] → (this concept)

A single prerequisite, but an indispensable one: the independent variable of a scaling law is compute, and $C \approx 6PD$ is precisely the conversion that unifies "parameter count" and "data volume" into a single currency. **Without this yardstick, "bigger models are better" is merely an observation, not a law that can be extrapolated** - the disagreement between Kaplan and Chinchilla ($D \approx 20P$) is essentially about how to allocate one and the same compute budget.

## Variants / Lineage

- **Kaplan Scaling Laws** (2020): Loss ∝ P^{-α}; for compute-optimal training at a fixed budget, model parameters should be scaled first; data was relatively undervalued.
- **Chinchilla Scaling** (Hoffmann 2022): corrects Kaplan, showing that D ≈ 20P is compute-optimal; the GPT-4/LLaMA series were designed accordingly.
- **Over-provisioning training tokens (Overtrained Models)**: in inference deployment scenarios, training a smaller model on more data is actually more economical (the LLaMA-1 strategy); this is a practical variant of Chinchilla.
- **Post-Training Scaling**: the data and compute laws of post-training stages such as [[Supervised Fine-Tuning]], [[RLHF]], and [[GRPO]]; an emerging research direction.
- **Test-Time Scaling**: see [[Test-Time Compute]], the scaling relationship between inference compute and performance.
- **Data Scaling ([[FineWeb-EDU]], etc.)**: high-quality data amplifies scaling efficiency, which has led organizations such as [[EleutherAI]] to focus on data quality engineering.

## vs.

- **vs. [[Test-Time Compute]]**: traditional scaling laws describe the regularities of the training stage; test-time compute scaling is a newer finding about the inference stage, suggesting that performance gains do not rely solely on larger training budgets.
- **vs. [[FLOPs]]**: FLOPs are the unit of measurement for scaling, and C ≈ 6PD is the approximate formula for total training compute; scaling laws are the macroscopic regularities that describe the relationship between FLOPs and performance.
- **vs. Emergence**: scaling laws predict smooth power laws; emergence refers to certain capabilities appearing abruptly at specific parameter-count thresholds, which sometimes contradicts the smooth curves and remains debated.

## Related

- [[FLOPs]]
- [[Test-Time Compute]]
- [[Large Language Model]]
- [[Post-Training]]
- [[Supervised Fine-Tuning]]
- [[RLHF]]
- [[FineWeb-EDU]]
- [[OpenAI]]
- [[Google DeepMind]]
- [[NVIDIA]]
- [[Jensen Huang]]
- [[Lex Fridman]]
- [[EleutherAI]]
- [[ZeRO Optimization]]
- [[Mixed Precision Training]]
- [[Critical Batch Size]]
- [[Dan Fu]]
- [[Data Mixing]]
- [[In-Context Learning]]
- [[IsoFLOP Profiling]]
- [[Maximal Update Parametrization (muP)]]
- [[Mixture of Experts (MoE)]]
- [[Mixture-of-Transformers (MoT)]]
- [[Muon]]
- [[Percy Liang]]
- [[Perplexity]]
- [[Retrieval-Augmented Generation (RAG)]]
- [[Reversal Curse]]
- [[Tatsunori Hashimoto]]
- [[The Bitter Lesson]]
- [[WSD Learning Rate]]
- [[Behavior Foundation Model (BFM)]]
- [[DROID]]
- [[EgoVerse]]
- [[Egocentric Video]]
- [[Embodiment Gap]]
- [[Richard S. Sutton]]
- [[Self-Supervised Learning]]

## Appears in

- [[DiT - Scalable Diffusion Models with Transformers]]
- [[Lex Fridman 494 - Jensen Huang NVIDIA]]
- [[Transformer Math 101 (Source Card)]]
- [[RoboJEPA (Scaling Robotic Latent World Models)]] - ⭐ **The first instance on this page of scaling laws for robot world models, and the authors deliberately distinguish "trend" from "law"**: an empirical trend only says that "adding compute makes things better", without saying **how much** better, whether saturation is setting in, or whether the next unit of budget should go to the model or to data; a law can be extrapolated. The methodology can be copied directly: four candidate forms (standard power law / **second-order power law** $E+A\,C^{\alpha-\gamma\ln C}$ / BNSL / UNSL), ==**fit on 22M-2B and select the form by extrapolation error on the held-out 4B/8B**== (second-order, 0.6/1.4 ×10⁻³, beats the standard power law, 2.0/3.7). ⚠️ The two best forms independently estimate almost the same irreducible error (≈0.2 / 0.17), from which the authors conclude that **data saturation is already close**.
- [[Proving and Improving the PRH with JEPAs]] - An empirical scaling law for **cross-modal alignment**: R@1 as a function of the good-view fraction $q$ and the number of samples $M$; the RMSE of predictions made before training for 85 new runs (.0093) is comparable to that of rerunning with a different seed (.0096). ⚠️ It is only an empirical summary for a single recipe, and it overestimates the good view when there is heavy data repetition (320M samples, 31 passes).
- [[QE Neural Networks - Week 7]] - ECE/CS 559 Fall 2026 Week 7: Transformers and foundation models

## Next

- [[Chinchilla Scaling]] - The correction to Kaplan, and also the design basis for the GPT-4 / LLaMA generation.
- [[Test-Time Compute]] - A second, orthogonal scaling axis: leave the weights untouched and add compute on the inference side.
- [[Foundation Model]] - This page covers one of the two conditions that make that paradigm work (the other is [[Self-Supervised Learning]], which solves the problem of where the data comes from).
