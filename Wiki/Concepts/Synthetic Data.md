---
type: concept
aliases: [Synthetic Data, Generated Data, Data Rewriting]
domains: [LLM & Deep Learning]
tags: [concept, data, pretraining-data, data-quality, copyright]
updated: 2026-11-13
sources: 4
---
**Synthetic Data** refers to training corpora that language models themselves generate or rewrite. In the pre-training context, the representative approach is Nemotron-CC ([[NVIDIA]] 2024): **low-quality documents are rephrased by an LM to read more like Wikipedia**, and **high-quality documents are used by an LM to generate tasks** (question-answer pairs, "summarize this document", "extract the key information"). [[Percy Liang]] has described it as probably one of the first datasets to **really bet heavily on synthetic data for pre-training**.

## Why It Matters

- **It is the way out of the dilemma between "more tokens" and "higher quality"**. The motivation for Nemotron-CC is a rebuttal of DCLM: DCLM's classifier filtering is so aggressive that it cuts about 90% of the data, leaving only 3.8T tokens. Nemotron-CC switches to jusText (which returns more tokens than trafilatura) + a classifier ensemble + synthetic rewriting, and obtains **6.3T (1.1T in the high-quality subset)**.
- **Counterfactual**: without any synthetic data, the only trade-off available is along a single knob, filtering strength - and the optimal strength of [[Data Filtering]] is itself a function of compute, so frontier labs must relax filtering, otherwise there is not enough high-quality data for even one pass. The empirical evidence from the other side is Common Pile: it **deliberately gives up all synthetic data** (because the generating models were most likely themselves trained on unlicensed data), obtains 8 TB, and concludes that it is "not bad, but cannot beat Qwen".
- **It is also the main fuel for mid-training in the three-stage pipeline**: pre-training consumes massive amounts of low-quality web documents, **[[Mid-Training]] consumes more high-quality data, instruction data and large amounts of synthetic data**, and post-training consumes chat transcripts and RL environments. The direction of the whole pipeline is "from large amounts of low quality → small amounts of high quality".

## Controversies and Pitfalls

- **data laundering**: generating data with an open-source model that was itself trained on unlicensed data is technically license-compliant (the model is MIT), but Common Pile argues that, to be truly honest, this is close to "data laundering". Where its boundary with [[Fair Use]] lies has still not been clarified by case law.
- **The token count pitfall**: the token counts reported in papers may include repetition over multiple epochs, and unique tokens are often far fewer than the reported value (Llama 3 reports 15T, Qwen 3 reports 36T). Synthetic data amplifies this ambiguity - a rewritten document and its original are not independent samples. This directly distorts data budget judgments made according to [[Chinchilla Scaling]].
- **model collapse risk**: the lecture notes list "repeatedly feeding a model its own output" as an open problem, alongside legal risk, as two dimensions that need to be assessed independently.

## vs.

- **vs. [[Data Filtering]]**: filtering **selects** from an existing corpus, while synthesis **creates**. Their failure modes are opposite - filtering too aggressively runs into the token ceiling, while too much synthesis runs into distribution degradation and laundering. Nemotron-CC's approach is to relax the former and enable the latter at the same time.
- **vs. [[Model Distillation]]**: distillation compresses the teacher's **distribution/weight knowledge** into the student, and the upper bound of the target model's capability is determined by the teacher; synthetic data only borrows the teacher to produce a **corpus**, which can be fed to a completely different architecture and scale, and for that reason is also more prone to licensing problems.
- **vs. AI labeling in post-training**: similar in form (both use LLMs to create data), but [[LLM-as-Judge]] creates **preference signals** and takes place in the alignment stage, whereas pre-training synthetic data creates the **documents themselves**, with the goal of covering knowledge and language ability.

## Related

- [[Data Filtering]] · [[Data Mixing]] · [[Data Deduplication]] · [[Common Crawl]] · [[FineWeb-EDU]]
- [[Mid-Training]] · [[Fair Use]] · [[Chinchilla Scaling]] · [[Model Distillation]] · [[NVIDIA]]
- [[DexMimicGen]]
- [[DreamDojo]]

## Appears in

- [[CS336 L13 - Data Sources and Copyright]]
- [[Efficient Surgical Instrument Pose Reconstruction via Unified Feature Detection]] - Surgical instrument perception: 20,000 frames synthesized in Isaac Sim, with ground truth for shaft edges / keypoints available in closed form; paired with a DINOv2 backbone, it transfers directly to a real dVRK (edge EA 0.93–0.95)
