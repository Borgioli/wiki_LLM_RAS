---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS25-Transformer/cs25_v6_01_overview_claude]]"
authors: Steven Feng, Karan Singh
venue: Stanford CS25 (Transformers United) V6
date: 2026
tags: [course, transformer, pretraining, alignment, survey]
updated: 2026-08-03
---

## TL;DR

The opening lecture of CS25 V6, in which two instructors (rather than guests) build the knowledge scaffold for the whole quarter. The main thread is a causal chain driven by **data efficiency and labeling cost**: hand-crafted features → supervised deep learning → self-supervision (corrupt and reconstruct). The [[Transformer]] is simply the natural product of this chain once "labeling cost drops to zero". After explaining the mechanism, the two use four of their own research projects to argue a sharper thesis: the frontier question is not "how to implement attention" but **how to use data more intelligently**. The ending deliberately turns the camera toward the alternatives to the Transformer.

## Key Contributions / Claims

- **The library analogy for QKV**: query = the topic you are looking for, key = the summary of each book, value = the content of the book; attention performs "soft matching": instead of taking only the most relevant book, it scores all the books and aggregates them with those weights.
- **Self-attention without positional encoding is permutation-equivariant**: shuffle the input and the output is shuffled in the same way, so the model has no way to distinguish order. This is the reason positional encoding exists; it is not an engineering nicety.
- **BabyLM study (Feng/Tan/Frank)**: GPT-2/GPT-BERT were trained on transcripts of first-person BabyView recordings from 20 English-speaking families (1k–725k tokens per family). The strong predictor of performance is **not the token count** but the diversity of contexts/utterances/interactions: at extremely small scale, quality trumps quantity.
- **Bilingual BabyLM (Zeng/Feng/Frank)**: mixed training on 50M tokens each of English and Spanish showed **no observed L1 interference**; more counterintuitively, the "exposure structure" (separated by speaker vs. randomly mixed, sentence-level vs. word-level code-switching) had almost no effect on the results; data scale mattered more than model scale.
- **The tipping point of RAG scaling**: a model must first consume about **4 pre-training tokens per parameter** before it can make effective use of retrieval; before that, even a large amount of retrieval is close to useless. Small models benefit more from RAG, while large models still gain only on domain-specific documents.
- **CGLS (curriculum-guided layer scaling)**: start from a half-size model + simple data, then raise data difficulty while adding randomly initialized layers. On GPT-2-Small / Llama-3.2-1B, reasoning is consistently better than the baseline, and the gap widens with the token count (2B→20B); but at the 1B scale, perplexity is actually slightly worse than the random baseline: **perplexity is not a reliable proxy for capability**.
- **A unified definition of hallucination (W, V, P)**: a reference world model W, the view V visible to the model, and a conflict policy P; hallucination = a claim in the output that is false under the constraints of this triple. The framework subsumes the three mutually incompatible definitions of hallucination in summarization/QA/agents as different values of the components, and explains where mitigation methods act (RAG changes V, while calibration changes confidence rather than W).
- **Deliberate irony at the end**: the course is called Transformers United, yet the first two guests both speak on alternative architectures (JEPA's latent prediction, the linear complexity of SSM/Mamba). The instructors state outright that "there is no guarantee that Transformer + next-token prediction leads to AGI".

## Related Topics

- Entities: [[Stanford University]] · [[OpenAI]] · [[Anthropic]] · [[ChatGPT]] · [[GPT-2]] · [[LLaMA]] · [[AlphaFold]]
- Concepts: [[Transformer]] · [[Large Language Model]] · [[Word Embedding]] · [[Chain-of-Thought]] · [[RLHF]] · [[GRPO]] · [[Process Reward Model]] · [[Scaling Laws]] · [[Contrastive Learning]] · [[Convolutional Neural Network]] · [[Representation Learning]] · [[Mechanistic Interpretability]] · [[Constitutional AI]] · [[World Model]] · [[AI Safety]]
- [[Hallucination]]
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Retrieval-Augmented Generation (RAG)]]
- [[Self-Supervised Learning]]

## Related sources

- The two guests previewed personally at the end of this lecture: [[CS25 L02 - JEPA and World Models]] · [[CS25 L03 - SSM Trade-offs]]
- The closing lecture of the same quarter: [[CS25 L09 - Natively Multimodal Intelligence]]
- The catch-up pointer stated in the lecture notes themselves: [[CS336 L03 - Modern Transformer Architecture Consensus]] (this lecture intentionally omits details such as pre-norm / RMSNorm / RoPE / SwiGLU / GQA)
- The RLHF/DPO/GRPO in §8 of this lecture are fully derived in the sister course: [[CS336 L15 - Mid-training and Post-training]] · [[CS336 L16 - RLVR and GRPO]]

> For details, see the original text: `source_path`.
