---
type: concept
aliases: [Retrieval-Augmented Generation, RAG]
domains: [LLM & Deep Learning]
tags: [concept, retrieval, in-context-learning, memory, scaling]
updated: 2026-08-03
sources: 4
---
**Retrieval-Augmented Generation (RAG)** means retrieving relevant documents from an external corpus before generation, putting them into the context, and then having the model answer. The two CS25 V6 lectures elevated it from an "engineering trick" to an object with both a mechanistic explanation and a scaling prerequisite.

## Why It Matters

Lampinen (CS25 L07) gave RAG a **counterintuitive mechanistic explanation**: they ran experiments with oracle memory -- even when the documents **had already been fine-tuned into the parameters**, retrieving them back into the context still rescued latent generalization on reversal and codebook tasks. So RAG works **not because the model "forgot"**, but because information in context can be accessed and combined more flexibly; parametric learning integrates more documents, yet binds the knowledge more tightly to its explicit format.

**Counterfactual**: without RAG (or equivalent test-time retrieval), new information can only go through the parameter route. And the parametric route performs **below chance** on the [[Reversal Curse]] (versus 99% when the same data is all stuffed into context), and pretraining from scratch does not fix it either (0% reversal generalization on the holdout). In other words, without the context channel, an entire class of "latent but not readily accessible" information is effectively nonexistent in the parameters. The cost is more expensive compute at test time, and there is still no good solution for retrieval in the general sense -- Lampinen stated plainly that their use of an oracle was "totally cheating".

## Variants / Lineage

CS25 L07 lays out side by side three paths for "making latent information accessible", of which RAG is only one:

| Path | Training cost | Test cost | Generalization to unseen questions |
|---|---|---|---|
| Training-time augmentation (generate inference traces and add them back to the training set) | Expensive | Cheap | No -- **the question distribution must be known in advance** |
| **Test-time retrieval (RAG / episodic retrieval)** | Free | Expensive | Yes, but lacks a general retrieval scheme |
| RL-driven implicit retrieval (recalling within [[Chain-of-Thought]]) | Hardest | Medium | Yes, transfers to datasets not trained on; but reversal still fails |

## vs.

- **vs. [[Supervised Fine-Tuning]]**: given the same batch of new information, the two differ in nature rather than in strength. Fine-tuning compresses information into the parameters (broad integration, tightly bound to format), while RAG puts information into the context (fewer documents, full detail, flexibly recombinable). The syllogism and reversal experiments in L07 are the quantitative version of this distinction.
- **vs. pure [[In-Context Learning]]**: ICL assumes the information is already in context, whereas RAG is responsible for the step of "how to get it in there" -- and it is precisely this step that currently has no general solution.
- **vs. long context**: stuffing the entire corpus into the window was indeed the strongest (99%) in L07's controlled experiments, but that is an experimental condition rather than a deployable solution; RAG is an approximation of it.
- **In the (W, V, P) framework of [[Hallucination]]**: RAG changes **V (the view visible to the model)**, and changes neither the reference world model W nor the conflict policy P -- so it cannot cure "the model's misjudgment of its own confidence", which is a job for calibration.

## Scaling Prerequisite

The RAG-considerate scaling law from CS25 L01: a model must first consume about **4 pre-training tokens per parameter** before it can make effective use of retrieval, and **below this critical point even large amounts of retrieval are nearly useless**. The gains are also uneven -- small models benefit more from RAG; large models gain almost nothing on general web data and only still benefit on domain documents. This turns "whether to adopt RAG" into a [[Scaling Laws]] question rather than a purely architectural choice.

## Related

- [[In-Context Learning]] · [[Reversal Curse]] · [[Hallucination]] · [[Supervised Fine-Tuning]] · [[Chain-of-Thought]] · [[Large Language Model]]
- [[Test-Time Compute]] -- RAG moves the budget from the training side to the test side
- [[Embedding]]

## Appears in

- [[CS25 L01 - Transformer Landscape Overview]]
- [[CS25 L07 - In-Weights vs In-Context Generalization]]
- [[QE Neural Networks - Week 8]] -- ECE/CS 559 Fall 2026 Week 8: training and adapting foundation models (SFT / LoRA / DPO / RAG)
