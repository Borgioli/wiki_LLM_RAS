---
type: entity
category: person
aliases: [Percy Liang, Liang, Percy]
domains: [LLM & Deep Learning]
tags: [person, professor, stanford, cs336, evaluation]
updated: 2026-08-03
sources: 3
---

Professor in the Computer Science Department at [[Stanford University]], one of the two lead instructors of CS336 "Language Modeling from Scratch" (the division of labor with [[Tatsunori Hashimoto]]: Percy covers the overview/tokenization, resource accounting, evaluation, and the two data lectures). His consistent stance in research and teaching is to **treat the LLM as a stack that can be taken apart, not as an API**.

## Key Facts

- **"The LLM is a leaky abstraction"** is the argument that sets the tone of his course: if you only know how to prompt, you are locked into a design space defined by others, whereas fundamental research requires being able to tear up the whole stack, from GPU kernels all the way to RL training frameworks.
- **A three-way split of knowledge** (the organizing principle of CS336): mechanics and mindset **transfer fully** across scales, while intuitions (which data mix / arch tweak improves the score) **do not necessarily transfer** and can only be bought with millions of dollars' worth of experiments. The course therefore teaches only the first two and presents the third as a cautionary display.
- **A correction to [[The Bitter Lesson]]**: it is not "scale is all that matters" but "**algorithms that scale are what matter**". The accompanying master formula: `accuracy ≈ efficiency × resources`.
- **Marin**: a fully open model project he participates in. It not only releases the weights but also pre-registers the development process and the [[Scaling Laws]] predictions. CS336 L02 opened with good news: for Marin's 1e23 FLOPs model, the error between the measured loss and the prediction extrapolated from small scales was **within 0.05**.
- **Attitude toward [[Tokenization]]**: every year he hopes that "this year we won't have to teach tokenizers anymore", but frontier models still use them; his verdict is that all tokenizer-free schemes are essentially still "tokenizing in disguise" (chunks must exist and must be of variable length).
- **View on evaluation**: leads the HELM / MedHELM series. The conclusion is that "**there is no single correct evaluation**; choose according to what you want to measure"; he explicitly labels "perplexity is all you need" as **more faith than science**, while acknowledging that this very belief is what kept the pre-GPT-3 crowd scaling (see [[Perplexity]]). His honest answer on [[Benchmark Contamination]] is "we don't know, because I don't know what is in the training set".
- **View on copyright**: "copyright is about semantics and economics. **It's definitely not about n-gram overlap.**" This is used to argue against reducing copyright risk to a problem of verbatim memorization (see [[Fair Use]]).
- **View on data**: "Data does not fall from the sky. You have to work to get it."; he also unifies [[Data Filtering]] under the abstraction "given a target T and raw R, find the subset of R that looks like T", and ranks decontamination as **possibly the most important** of the three reasons for [[Data Deduplication]].

## Related

- [[Stanford University]]
- [[Tatsunori Hashimoto]] —— co-lead instructor of CS336, responsible for the architecture / scaling / post-training half
- [[Tokenization]] · [[Byte Pair Encoding]] —— the first technical unit he teaches himself
- [[Perplexity]] · [[Benchmark Contamination]] —— the two main threads of the evaluation lecture
- [[Data Filtering]] · [[Data Deduplication]] · [[Fair Use]] —— the two data lectures
- [[Scaling Laws]] · [[The Bitter Lesson]] · [[Large Language Model]]

## Appears in

- [[CS336 L01 - Course Overview and Tokenization]]
- [[CS336 L02 - PyTorch and Resource Accounting]]
- [[CS336 L13 - Data Sources and Copyright]]
