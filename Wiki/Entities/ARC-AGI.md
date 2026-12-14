---
type: entity
category: benchmark
aliases: [ARC-AGI, ARC, Abstraction and Reasoning Corpus]
domains: [LLM & Deep Learning]
tags: [benchmark, evaluation, reasoning, agi]
updated: 2026-08-03
sources: 1
---
**ARC-AGI** is a benchmark that **strips reasoning away from knowledge**: you are given a few grid images and guess what comes next. The task relies purely on finding patterns and involves no language. The project was launched in 2019, in the pre-LLM era of GPT-2, and Percy Liang describes it as "quite prescient".

## Key Facts

- **The design intent is two hard constraints**: (1) 100% solvable by humans in a reasonable amount of time; (2) challenging for AI. Moreover, **every task is a unique snowflake**: memorizing a pile of facts, or having solved earlier problems, does not help.
- **Three generations**: ARC-AGI-1 (2019); ARC-AGI-2 (2025-03, more multi-step reasoning, more complex); ARC-AGI-3 (2026-03, an **interactive environment** that you can go online and play directly, likewise without language).
- **A highly dramatic score trajectory**: when ARC-AGI-1 first came out, model scores were almost 0, and pre-trained models (GPT-3) did not move the needle at all. This was exactly the creator's intent, since neither internet facts nor language patterns are directly useful for it. After [[OpenAI]] released [[OpenAI o1]] and o3 in 2024, things **took off quite suddenly**; by now ARC-AGI-1 is essentially solved, ARC-AGI-2 is not fully solved but looks to be on the way, and scores on the newly released ARC-AGI-3 are extremely low.
- **Percy's interpretation**: what really unlocked ARC-AGI was **reasoning ability** rather than pre-trained knowledge; but without pre-training there would have been no explosion of reasoning models, so pre-training still matters, only its role was **not directly visible** for most of ARC-AGI's history.
- **Two self-acknowledged limitations**: (1) completely decoupling reasoning from knowledge is impossible: the problems ultimately come from some prior, and **there is no truly "pure" reasoning**. Percy says ARC-AGI is probably "the best attempt at this", but it is unclear whether it can be done completely; (2) it is explicitly constrained to **human-solvable** reasoning and therefore does not extend to superhuman reasoning (it does not cover abilities that still matter, such as winning an IMO gold medal or solving open mathematical problems).
- **Input format**: a task is basically an image (Percy guesses a resolution of about 64×64), which can be given directly as an image, or as ASCII art or some text representation. Either way there is a **spatial component**, and space is not English, nor natural language.
- **Position in the benchmark family**: CS336 L12 places it in the *pure reasoning* category, alongside exam-style ([[MMLU]] / [[GPQA]]), chat-style ([[Chatbot Arena]]) and agentic ([[SWE-bench]]) benchmarks, each making different compromises along the three dimensions of difficulty / realism / validity.

## Related

- [[OpenAI o1]]: the generation of reasoning models that made scores take off
- [[Test-Time Compute]] · [[Chain-of-Thought]]: the source of the capability that unlocked it
- [[MMLU]] · [[GPQA]]: exam-style benchmarks that measure a mix of knowledge and reasoning
- [[Chatbot Arena]] · [[SWE-bench]] · [[Agent Evaluation]]: other quadrants of the same benchmark map
- [[Benchmark Contamination]]: the "unique snowflake" design is precisely a structural defense against it

## Appears in

- [[CS336 L12 - Model Evaluation]]
