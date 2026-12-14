---
type: entity
category: benchmark
aliases: [MMLU, Massive Multitask Language Understanding, MMLU-Pro]
domains: [LLM & Deep Learning]
tags: [entity, benchmark, evaluation, multiple-choice, saturation]
updated: 2026-08-03
sources: 1
---
**MMLU (Massive Multitask Language Understanding, Hendrycks+ 2020)** is an exam-style multiple-choice benchmark covering **57 subjects** (mathematics, US history, law, morality, etc.), with questions collected by a team of students from freely available online sources. It is the most influential example of the whole culture of "measuring language models with exams".

## Key facts

- **The bet at the time of proposal**: GPT-3 had just come out in 2020, and it was still unclear whether language models were truly **general-purpose task solvers** - many people still saw LMs as "linguistic knowledge that can generate fluent English". The MMLU authors wanted to get ahead of the curve, so they deliberately made it extremely comprehensive.
- **The evaluation method was quite radical at the time**: GPT-3 + **few-shot prompting** - construct "The following are questions about high school mathematics.", give a few in-context examples, then ask the final question. It looks ordinary today, but in 2020 it was bold.
- **A misnomer (the counterintuitive point Percy stresses)**: although it is called "language understanding", what MMLU actually measures is **knowledge and reasoning**, not language understanding.
- **Saturation history**: at first, small models were barely above random and GPT-3 was clearly above random (very encouraging at the time) → scores climbed steadily from GPT-3.5-turbo through GPT-4 → **it is now saturated in the 90s**. This is the first case study for the theme that "benchmarks have a shelf life".
- **The three ways MMLU-Pro (Wang+ 2024) raises the difficulty**: removing noisy / trivial questions; expanding the options **from 4 to 10**; allowing evaluation with [[Chain-of-Thought]] (CoT did not yet exist in the GPT-3 era). The effect is that **scores drop by about 16%–33%** relative to MMLU (a relative decrease, not absolute points). But as of the lecture recording it had also climbed back to **88, close to 90**, and was again about to be maxed out.
- **The chain of successors**: MMLU → MMLU-Pro → [[GPQA]] (Google-proof graduate-level questions) → HLE. Percy clears up a common misconception: **the limitation of multiple-choice questions is not difficulty, but that they restrict the kinds of questions you can ask**; the real problem is that exams **do not characterize real-world use**.
- **It has also been audited**: many benchmarks, including GSM8K and MMLU, have been audited more carefully and found to contain bad questions (the "the text never provides the curve, so this question cannot be answered" kind), which gave rise to the practice of "Platinum versions" - the same class of quality problem as SWE-bench having to be used in its Verified version.

## Related

- [[GPQA]] - direct successor, the Google-proof route
- [[Chain-of-Thought]] - the change in evaluation method in MMLU-Pro
- [[Benchmark Contamination]] - the inherent risk of public question banks
- [[Chatbot Arena]] · [[LLM-as-Judge]] · [[Perplexity]] - the other three evaluation routes from the same lecture
- [[SWE-bench]] · [[Agent Evaluation]]
- [[GPT-2]] - the turning point for the zero-shot evaluation paradigm
- [[Percy Liang]] - lecturer for the CS336 evaluation lecture

## Appears in

- [[CS336 L12 - Model Evaluation]]
