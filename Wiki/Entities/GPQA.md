---
type: entity
category: benchmark
aliases: [GPQA, GPQA Diamond, Graduate-Level Google-Proof Q&A, Graduate-level search-resistant Q&A]
domains: [LLM & Deep Learning]
tags: [entity, benchmark, evaluation, reasoning, contamination]
updated: 2026-08-03
sources: 1
---
**GPQA** (Graduate-Level Google-Proof Q&A, Rein+ 2023) is a benchmark of graduate-level four-option multiple-choice questions. Its design premise is strict: **if a question can be solved with Google, it is too easy** - because Google holds nearly the entire internet, and language models are trained on the internet.

## Key Facts

- **The question-writing process is deliberately expensive**: 61 PhD contractors from Upwork write questions → an expert validates them and gives feedback → the writer revises based on the feedback → a second expert reviews again → several **non-experts who are allowed to use Google** attempt to solve them.
- **The criterion for the diamond set**: the two experts agree, and **at most one non-expert answers correctly**. The "GPQA diamond" seen on most leaderboards is this subset.
- **Baseline numbers at release**: PhD experts themselves reached only **65%**; non-experts reached only **34%** (slightly above random) even with 30 minutes + Google; GPT-4 at the time reached **39%**. [[Percy Liang]]'s comment was that 65% is not a good score at all on an exam - which shows the questions are genuinely hard.
- **Its shelf life has expired**: at the time the lecture was recorded, GPQA had already been pushed to **94**. In the generational chain of exam benchmarks it sits between [[MMLU]] (saturated at 90+) → MMLU-Pro (denoised, 4 options expanded to 10, [[Chain-of-Thought]] allowed, a relative drop of 16–33%, also back up to 88) → **GPQA** → HLE (2500 questions, a $500K prize pool + co-authorship incentives, with a private set held back).
- **The real limitation of the multiple-choice format is often misunderstood**: it is not that the difficulty is insufficient, but that it **restricts the kinds of questions that can be asked**; the more fundamental problem is that the exam format is far removed from real usage.
- **It is a common anchor in [[Benchmark Contamination]] discussions**: a position paper (Zhang+ 2024) argues that any provider claiming a certain GPQA score should attach a justification that it "did not train on the test set" - just as in statistics, where a reported estimate must come with a confidence interval. Percy's honest answer to "how do you know the model didn't cheat" is "we don't, because I don't know what is in the training set".

## Related

- [[MMLU]] · [[Benchmark Contamination]] · [[Chain-of-Thought]] · [[Chatbot Arena]]
- [[SWE-bench]] · [[Agent Evaluation]] · [[LLM-as-Judge]] · [[Percy Liang]]

## Appears in

- [[CS336 L12 - Model Evaluation]]
