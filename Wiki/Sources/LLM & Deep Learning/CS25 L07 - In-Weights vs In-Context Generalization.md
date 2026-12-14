---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS25-Transformer/cs25_v6_07_generalization_claude]]"
authors: Andrew Lampinen
venue: Stanford CS25 (Transformers United) V6
date: 2026
tags: [course, generalization, in-context-learning, memory, cognitive-science]
updated: 2026-08-03
---

## TL;DR

A cognitive scientist uses controlled experiments to turn "intuition" into quantitative claims: **generalizing from parameters and generalizing from context are two qualitatively different processes that cannot substitute for each other**. The same batch of new information, placed in context, reaches 99% reversal accuracy, but fine-tuned into the parameters it is *below* chance -- and pretraining from scratch does not rescue it either, which shows that this is not a defect of fine-tuning but a structural property of parametric learning. The second half of the talk proposes three paths to bridge the gap and maps them onto the complementary memory systems of hippocampus / neocortex.

## Key Contributions / Claims

- **A quantitative version of the reversal curse**: on the same dataset of several thousand documents and hundreds of thousands of tokens, reversal performance after fine-tuning is **below chance** (parametric learning actively encodes the directionality of relations), while putting everything into context gives **99%**. ICL likewise wins on syllogistic generalization.
- **Pretraining from scratch cannot fix it either**: a small 20M-parameter model, 20,000 relations, 1% of the reversals reserved as a holdout -- memory of trained relations is excellent, in-context reversal is perfect, and **generalization from parameters to the holdout reversals is 0%**. The codebook experiment reproduces the same pattern. Conclusion: fine-tuning is not to blame.
- **The latent information framework**: beyond its explicit content, training text latently implies information such as reversals / multi-hop / cross-lingual / target substitution. Parametric learning **integrates more documents but binds more tightly to the explicit format** (less flexible); ICL handles fewer documents but with richer detail (more flexible). Lampinen stresses that this does not belittle parametric learning -- it is precisely what taught the model *how to do* ICL.
- **Word co-occurrence is a shortcut around latent generalization, and also a source of hallucination**: "All birds have wings" + "Eagles are birds" need not go through a syllogism; it is enough for eagles/pigeons/hawks to co-occur repeatedly with wings in the corpus. This is an effective strategy in expectation, but it fails systematically on counterexamples such as "penguins fly" -- the same type of error that young children make.
- **Path 1: train-time augmentation**. Give the model the whole dataset as context and have it generate inference trajectories, then make them explicit, add them back to the training set, and fine-tune again. It matches ICL on reversal and **exceeds ICL on syllogisms** (augmentation can sample inference paths across multiple documents and many times, whereas ICL gets only one chance at inference time). Against the data-processing-inequality style criticism that "synthetic data cannot create new information", Lampinen's rebuttal is: **the point is not to create information, but to turn latent, hard-to-access information into explicit, easy-to-access information**.
- **Path 2: test-time episodic retrieval**. An **oracle** memory (perfect recall, imperfect precision) demonstrates feasibility in principle -- even when the documents have already been fine-tuned into the parameters, retrieving them back into context still rescues reversal and the codebook latent test. This gives a mechanistic explanation for RAG: **it is not that the model has "forgotten", but that information in context can be accessed and composed more flexibly**.
- **Path 3: RL-driven implicit retrieval**. Using RL on dataset A to teach the model to recall the needed knowledge within its [[Chain-of-Thought]] transfers to the holdout of an untrained dataset B (which pure augmentation cannot do). But **it still fails on reversal**: to reverse a relation, you must first recall the forward version, and the retrieval direction is exactly the one that is blocked; the model can only exhaustively enumerate all memorized relations and hope to hit it -- this occasionally works at experimental scale but is impractical at large scale.
- **Tradeoffs across the three paths**: train-time augmentation (expensive training, cheap testing, **the question distribution must be known in advance**) / test-time retrieval (free training, expensive testing, no general retrieval scheme) / RL implicit retrieval (hardest for the model, but generalizes beyond the preset distribution). The Q&A further points out that this should be incorporated into a more comprehensive [[Scaling Laws]] framework that includes train-time vs test-time compute -- he is not sure he has seen a paper that explicitly weighs these factors.
- **Mapping to natural intelligence**: neocortex ≈ parameters (slow learning, statistical integration across experiences), hippocampus ≈ context / episodic memory (fast one-shot encoding, retaining raw detail); offline replay ≈ train-time augmentation (the hippocampus **prospectively** replays scenarios that may be useful in the future), online replay ≈ test-time retrieval. Where the analogy breaks is also clear: the hippocampus does not perform transformer attention, and human memory is **generatively reconstructive** -- a non-trivial fraction of "episodic memories" never actually happened.
- **Two points of methodological honesty worth noting**: the episodic retrieval experiment is an oracle ("totally cheating"); a nonsense-word ablation shows that the model handles context about real entities far better than context about nonsense words (tokenization length explains only part of this) -- indicating that ICL ability itself is also accumulated through pretraining.

## Involved

- Entities: [[Anthropic]] · [[Google DeepMind]] · [[Stanford University]] · [[Stefano Ermon]]
- Concepts: [[Chain-of-Thought]] · [[Supervised Fine-Tuning]] · [[Reinforcement Learning]] · [[Large Language Model]] · [[Transformer]] · [[Test-Time Compute]] · [[Scaling Laws]]
- [[In-Context Learning]]
- [[Retrieval-Augmented Generation (RAG)]]
- [[Reversal Curse]]

## Related sources

- [[CS25 L01 - Transformer Landscape Overview]] (the opening lecture of the same term; this talk is the cognitive-science version of its "model internal mechanisms" thread)
- [[CS336 L16 - RLVR and GRPO]] (the RL training mechanism that Path 3 relies on is developed here)
- [[CS336 L09 - Scaling Laws Basics]] (the source for the Chinchilla-optimal and train/test compute tradeoff mentioned in the Q&A)

> For experimental details, slide page numbers, and highlights from 7 Q&A exchanges, see the original: `source_path`.
