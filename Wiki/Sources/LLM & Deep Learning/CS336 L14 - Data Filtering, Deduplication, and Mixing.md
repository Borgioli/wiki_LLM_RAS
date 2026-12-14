---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_14_data_2_claude]]"
authors: Percy Liang
venue: Stanford CS336 (LLM from Scratch), Spring 2026
date: 2026
tags: [course, data-pipeline, filtering, deduplication, data-mixing]
updated: 2026-08-03
---

## TL;DR

The previous lecture answered "where does the data come from (and can you legally take it)". This lecture directly answers "once you have the raw material, how do you turn it step by step into trainable tokens": transformation → filtering → deduplication → mixing, plus a section on synthetic data for post-training. The whole lecture converges on one recurring abstraction: **filtering is "given a target T and raw R, find the subset T' of R that looks like T"**. Percy's closing recipe is "first define what good looks like, train a lightweight classifier, and sweep it over a web crawl". Two scale-dependent traps run throughout: **filter strength must be tuned jointly with the training budget**, and **the mixture must account for both quality and source size**. His overall characterization of the work is also worth noting: much of data work is grunt work, is domain-specific, and requires looking at concrete examples.

## Key contributions / claims

- **Transformation is inherently lossy**: HTML is a hierarchical/visual structure and PDF exists purely for rendering, so linearizing them into a linear token sequence necessarily loses things (nested tables are the typical case: "at some point you either give up or approximate"). The mainstream is still rule-based (Trafilatura / Resiliparse / jusText): because the entire crawl has to be processed, speed is a hard engineering constraint. But **the choice of parser propagates directly to downstream accuracy**: in DCLM's ablation, Resiliparse slightly beats Trafilatura, and both are clearly better than Common Crawl's own WET.
- **PDF is a high-density, high-cost niche vein of ore**: it has higher value per unit than HTML ("if someone bothered to make it into a PDF, they probably have something to say"), but it is often truncated in Common Crawl and needs a recrawl. Moreover, PDF only records "this character is at pixel 173, in 12-point Times", not whether it is a heading or a paragraph, so semantic structure has to be inferred back from the visual layout, and scanned documents additionally require OCR / VLM (much more expensive than rule-based methods).
- **Two classes of scoring functions**: generative $p_T(x)$ (KenLM 5-gram, CCNet's "how much does this look like Wikipedia") vs. discriminative $p(T\mid x)$ (fastText linear bag-of-words, the current community default). Both routes must be cheap & fast: you have to run them once over an R on the order of 100T tokens, and what is ultimately kept is usually only a single-digit percentage. Retention is also often done **stochastically** rather than by a hard threshold cutoff.
- **Changing T changes the filter**, while the algorithm can stay the same: GPT-3 used Wikipedia+WebText2+Books as positives; LLaMA replaced the positives with "**pages cited by Wikipedia**" rather than Wikipedia itself (the original text is too formulaic, which would make the filter too narrow); OpenMathText used LaTeX rules + KenLM (ProofPile, ppl<15000) + fastText with dual thresholds (0.17 with LaTeX / 0.8 without), and a 1.4B model trained on 14.7B tokens beat training on 20 times as much unfiltered data; phi-1 used GPT-4 as an oracle to label 100K examples and then distilled that into a random forest, reaching 17.68% on HumanEval at 36K steps, higher than the 12.19% from the full data at 96K steps.
- **The optimal filtering strength depends on the training budget**: with long training, the high-quality data gets epoched through, returns diminish, and overfitting begins, so it is better to switch to fresh low-quality tokens. In Michael Ryan's 157M experiment, DCLM starts low and drops quickly but flattens at epoch boundaries, while the loss of the almost unfiltered Resiliparse overtakes it after a certain number of tokens. **So you cannot fix the threshold first and then the token count; it has to be the other way around.**
- **Three reasons for dedup and a three-dimensional design space**: training efficiency + resistance to memorization (copyright/privacy, Lee+ 2021) + **decontamination (which Percy considers possibly the most important)**; item granularity (sentence/paragraph/document) × match criterion (exact / shared subitems / shared fraction) × action (remove all / keep one). The degree of duplication on the web far exceeds intuition: one product description appears **61,036 times** in C4. Cross-dataset dedup is also often overlooked (Common Crawl already contains Wikipedia, so explicitly concatenating it causes a silent leak).
- **MinHash is a "contrarian" hash**: ordinary hashes try hard to avoid collisions, whereas MinHash precisely controls them: $\Pr[h(A)=h(B)] = \mathrm{Jaccard}(A,B)$. This turns set similarity into collision rate and brings near-duplicate removal down from $O(n^2)$ to $O(n)$. LSH then uses $b$ bands × $r$ hashes per band (AND within a band, OR across bands) to sharpen this diagonal line into an S-shaped phase transition, with the transition point at $\approx (1/b)^{1/r}$.
- **The biggest trap in mixing is "silent epoching"**: with 10T low-quality + 10B high-quality data, training 1T tokens with a naive 50/50 mix → only 5% of the low-quality data is seen, while the high-quality data is epoched **50 times**. What makes it bad is that this 50 is not something you chose but something you did not notice ("some large model training runs have indeed fallen into this"). UniMax addresses it with a per-source token hard cap; RegMix / Omix use small-scale proxy regression → large-scale optimization, but bet on two "prayers" (that the regression is still accurate at the minimum, and that the optimal mixture transfers across scales), and using a single downstream eval as the target yields a mixture where "code goes up and poetry collapses"; simulated epoching relies on proportional downsampling to make the epoching signal visible already at small scale.
- **Post-training data ≈ evaluation × teacher × multiple sampling**: OpenThoughts' 1.2M examples (27 sources, 16 responses sampled per prompt, ≈75K unique questions) give four counterintuitive findings: **a stronger teacher is not necessarily better (QwQ-32B beats DeepSeek-R1)**, multiple sampling helps, basic answer filtering does not necessarily help, and small, high-quality sources beat large, diffuse ones. The SWE line shows an escalating path for task synthesis: SWE-smith uses an LM to inject bugs into repos to create tasks; SWE-Zero simply abandons execution (one Docker image per repo is an infrastructure nightmare), on the grounds that "a strong model already contains a world model of code semantics": disabling execution only drops performance from ~80% to ~70%.

## Involved

- Entities: [[Stanford University]] · [[LLaMA]] · [[OpenAI]] · [[DeepSeek-R1]] · [[Qwen Team]] · [[NVIDIA]]
- Concepts: [[Benchmark Contamination]] · [[Post-Training]] · [[Teacher-Student Distillation]] · [[Model Distillation]] · [[Overfitting]] · [[Large Language Model]]
- [[Common Crawl]]
- [[Data Deduplication]]
- [[Data Mixing]]

## Related sources

- Previous lecture (data sources, copyright, and pre-training datasets through the generations; this lecture follows on from it): [[CS336 L13 - Data Sources and Copyright]]
- Next lecture (where the post-training half is developed): [[CS336 L15 - Mid-training and Post-training]] · [[CS336 L16 - RLVR and GRPO]]
- The same conclusion that "filter strength is a function of compute", arrived at from the scaling law side: [[CS336 L09 - Scaling Laws Basics]]

> For the full derivation of MinHash / LSH, the feature matrix example, and the parameter comparison across datasets, see the original at `source_path`.
