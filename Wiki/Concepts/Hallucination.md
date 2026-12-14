---
type: concept
aliases: [Hallucination, Model Hallucination, LLM Hallucination]
domains: [LLM & Deep Learning]
tags: [concept, llm, evaluation, factuality, ai-safety]
updated: 2026-08-03
sources: 5
---
**Hallucination** refers to a claim in a model's output that is false under given constraints. The unified formalization given in CS25 L01 is the triple **(W, V, P)**: **W** = the reference world model (what counts as true: documents / database / objective world / current environment), **V** = the view the model can see (retrieved or observed information), **P** = the conflict policy (whose word prevails when information sources clash). Hallucination = there exists some claim that is false under (W, V, P).

## Why It Matters

The long-standing confusion in this field is that **the same output is a hallucination in one task and correct in another**: in summarization, hallucination = "the output does not match the source text" (W = document); in open-domain QA, = "does not match objective facts" (W = world); in agent tasks, = "a wrong understanding of the environment leading to wrong actions" (clicking a button that does not exist, W = current environment).

**Counterfactual**: without this unified definition of (W, V, P), three things cannot be done:
1. **It is unclear where a mitigation acts**: [[Retrieval-Augmented Generation (RAG)]] changes **V** (lets the model see more), while [[Calibration]] changes confidence and **not** W; lumping the two together as "reducing hallucination" cannot explain why RAG is ineffective in certain scenarios.
2. **Hallucination cannot be separated from other errors**: a planning error ≠ hallucination; a model saying something it knows is wrong ≠ hallucination (that is a different failure mode).
3. **Large-scale benchmarks cannot be built**: benchmarks such as HalluWorld need to fix each of the W / V / P components before they can score.

The unifying power of the framework lies in this: all known definitions of hallucination are just different values taken by the three components.


## Prerequisites

- [[Large Language Model]] → [[Calibration]] → (this concept)

[[Calibration]] is a prerequisite, not a synonym: only after first distinguishing "the content is false" from "the confidence is dishonest" as two independent quantities does the (W, V, P) framework on this page make sense. **A well-calibrated model may still say false things** (it will just say "I'm not sure" at the same time); conversely, forcing refusal can push down the hallucination rate but break calibration. This intersection is precisely the source of the field's long-standing confusion.

## Variants / Lineage

- By **W**: document faithfulness (summarization) → factuality (QA) → environment consistency (agent).
- By cause: **imprecise tail knowledge in the parameters** (in [[CS336 L15 - Mid-training and Post-training]], SFT teaches the model to "perform citations": format generalizes far better than knowledge precision); **word co-occurrence shortcuts** (the [[Reversal Curse]] lecture: relying on the repeated co-occurrence of eagles/wings in place of a syllogism, it errs systematically on "penguins fly", the same type of mistake young children make).

## vs.

- **vs. [[Calibration]]**: hallucination is **false content**, calibration is **whether confidence matches accuracy**. A well-calibrated model may still say false things (it will just say "I'm not sure" at the same time); conversely, means of pushing down the hallucination rate (such as forced refusal) can break calibration. Schulman's argument is that only policy-dependent RL feedback can teach "say you're not sure when you're not sure".
- **vs. [[Reward Hacking]]**: reward hacking is the model **optimizing the metric you wrote**, hallucination is the model **saying something false under (W,V,P)**; the two can compound (doing RLHF on length/fluency will package hallucinations to look more credible), but they are not the same thing.
- **vs. [[Benchmark Contamination]]**: contamination is a truthfulness problem on the **evaluation side** (the score is fake), hallucination is a truthfulness problem on the **output side** (the content is fake).
- **vs. creative generation**: the same act of "making things up" is a capability in fiction writing and a hallucination in QA. The only difference is what value W takes, and this is exactly where the framework is persuasive.

## Related

- [[Retrieval-Augmented Generation (RAG)]]: acts on the V component
- [[Calibration]] · [[Reward Hacking]] · [[RLHF Sycophancy]]
- [[Reversal Curse]]: word co-occurrence shortcuts both bypass latent generalization and are a source of hallucination
- [[World Model]]: the name W in the framework is taken from here
- [[Agent Evaluation]] · [[Benchmark Contamination]] · [[AI Safety]]
- [[DreamDojo]]
- [[Executability Gap]]
- [[RL Post-Training (for VLA)]]
- [[Uncertainty Quantification]]
- [[Vision-Language Model (VLM)]]

## Appears in

- [[CS25 L01 - Transformer Landscape Overview]]

## Next

- [[Retrieval-Augmented Generation (RAG)]]: the mitigation whose point of action is clearest: it changes **V** (lets the model see more), not W.
- [[Reward Hacking]]: compounds but has a different origin: doing RLHF on length/fluency packages hallucinations to look more credible.
- [[Uncertainty Quantification]]: the demand side: in embodied scenarios hallucination has physical consequences, yet no benchmark evaluates it on its own.
