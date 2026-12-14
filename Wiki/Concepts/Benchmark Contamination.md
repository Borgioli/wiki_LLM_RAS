---
type: concept
aliases: [Benchmark Contamination, data contamination, benchmark integrity, leaderboard gaming, benchmark saturation]
domains: [LLM & Deep Learning, Blog]
tags: [evals, benchmark, contamination]
updated: 2026-06-25
sources: 7
---
<!-- aliases: Chinese and English + common spellings -->

**Benchmark Contamination / Integrity**: a set of failure modes that explain why benchmarks are fragile as "de facto standards": test data leaking into the training set (contamination), scores being pushed to the ceiling (saturation), errors in the ground-truth labels themselves, and overfitting to or cheating on leaderboards (leaderboard gaming). The core claim: **benchmark ≠ eval**; a benchmark number does not necessarily measure the capability you actually care about.

## Why it matters / Motivation
- **What problem does it address**: the industry assumes by default that "higher score = stronger model". But if the test set has been seen in training, the problems are saturated, or the reference answers are wrong, the score becomes decoupled from real capability. This concept forces a distinction between "running benchmarks" and "trustworthy evaluation".
- **What would happen without it** (counterfactual): one would blindly trust frontier leaderboards for model selection and public marketing; the warning that "Big Tech's LLM evals are just marketing, not science" (Nathan Lambert) would have no way to take hold, and iteration would be built on "evaluation quicksand" (Evaluation Quicksand).

## Prerequisites
- [[Agent Evaluation]] / [[LLM-as-Judge]] (first understand "what makes a good evaluation") → (this concept: why evaluation **data** cannot be trusted)

## Variants / Taxonomy
- **Contamination**: test samples ended up in pretraining/fine-tuning data.
- **Saturation**: top models all approach full marks, and discriminative power disappears (empirical rule of thumb: saturation in ~1 year).
- **Label errors**: the reference answers themselves are wrong: "benchmark ground truth is frequently wrong".
- **Leaderboard gaming / Overfitting**: the lack of a holdout leads to tuning toward the leaderboard (AI Agents That Matter).
- **harness variance**: every layer (prompt / sampling temperature / grader / harness) can sway the score (Benches 2026).

## vs.
- Versus [[LLM-as-Judge]]: judge is a question of the trustworthiness of the evaluation **method** (judge bias); this concept is a question of the trustworthiness of the evaluation **data/leaderboard**. Only the two combined determine whether a conclusion can be trusted.

## Related
- [[Agent Evaluation]] · [[LLM-as-Judge]] · [[Reinforcement Learning from Verifiable Rewards]] · [[AI Safety]]
- [[ARC-AGI]]
- [[Chatbot Arena]]
- [[Common Crawl]]
- [[Data Deduplication]]
- [[GPQA]]
- [[Hallucination]]
- [[MMLU]]
- [[Percy Liang]]
- [[Perplexity]]

## Appears in
- [[Awesome Agent Evals]] (§6 benchmark vs eval and benchmark integrity: contamination, saturation, label errors, leaderboard gaming)
- [[InnerLogic-Surg]] — decontamination between internet surgical videos and public benchmarks gets only a one-sentence description; no method is given
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] — audit: the official LIBERO-Plus evaluator concatenated perturbation parameters into the instructions of 8,493/10,030 variants; after the correction, Fast-WAM gained 19.3 points
- [[Terminal-RSI]] — multi-version Terminal-Bench evaluation, small-scale suites (LHTB 46 / SWR 100)

## Next
- [[Reinforcement Learning from Verifiable Rewards]] — why it is worth continuing: verifiable rewards are one way to get around "contamination/subjectivity" (if it can be verified → it can be trained), and also one of the central arguments of awesome-evals.
