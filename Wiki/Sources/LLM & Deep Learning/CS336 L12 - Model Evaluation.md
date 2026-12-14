---
type: source
domains: [LLM & Deep Learning]
source_path: "[[Course/Stanford-CS336-LLM from Scratch/lecture_12_evaluation_claude]]"
authors: Percy Liang
venue: Stanford CS336 (LLM from Scratch) Spring 2026
date: 2026
tags: [course, evaluation, benchmark, perplexity, contamination]
updated: 2026-08-03
---

## TL;DR

Percy elevates evaluation from the mechanical pipeline of "define a prompt → get a response → compute accuracy" to **an act that shapes the direction of the whole field**: all model developers watch benchmarks as their North Star, so *whatever you measure is what the field will optimize*. The technical difficulty is boiled down to one sentence, **translating an abstract construct into a concrete metric**, and the benchmark families covered in the lecture (perplexity → exams → chat → agentic → pure reasoning → safety) are all different instances of this translation, each missing something different. The conclusion is not "which benchmark is best", but that **difficulty / realism / validity are hard to satisfy all at once, and you must choose which dimension to compromise on according to your purpose**. This lecture is also the bridge from CS336 to the data unit: first make clear what behavior you want, and only then discuss what data to train on.

## Key Contributions / Claims

- **There are four non-equivalent perspectives on "what is good"**, each corresponding to a real service: benchmark scores (the intelligence index of Artificial Analysis), scores + cost, human preference (Arena), and **economic choice** (actual usage volume on OpenRouter: "I don't know what good is, but if people are willing to pay for it, that says it is somewhat good"). Percy explicitly does not consider any one of them necessarily correct.
- **The two sides of perplexity**: it is natural (training is already minimizing it) and varies smoothly with scale, which makes it suitable for fitting [[Scaling Laws]]; "perplexity is all you need" (pushing it down to $\exp(H(t))$ is equivalent to $p=t$, which is equivalent to AGI) is directly labeled by Percy as **more faith than science**, yet it was precisely this belief that sustained the pre-GPT-3 crowd in continuing to scale. The downside is that it is "more than you need": it penalizes every incidental token in a sentence equally. The remedy is conditional perplexity (measuring only the response part).
- **The paradigm shift caused by [[GPT-2]]**: from in-distribution evaluation (train-test split on Penn Treebank / WikiText-103) to **out-of-distribution zero-shot** evaluation. An interesting detail is that transfer only wins when the target dataset is small: in a setting with abundant in-distribution data such as One Billion Word, GPT-2 is actually worse than the dedicatedly trained SOTA.
- **The reason a perplexity leaderboard does not work is that the contract is unverifiable**: you must trust that the log-probs returned by the submitter really sum to 1 (otherwise, always returning probability 1 would top the leaderboard), and this cannot be checked in a black-box manner; a downstream task leaderboard, by contrast, can treat the model as a black box. This is the fundamental difference between distribution-level and task-level evaluation (see [[Logprob]] / [[Cross-Entropy Loss]]).
- **Exam benchmarks have a "shelf life"**: MMLU (57 subjects; what it actually measures is knowledge and reasoning rather than language understanding) → saturated at 90+ → MMLU-Pro (noise removed, 4 options expanded to 10, [[Chain-of-Thought]] allowed, a relative drop of 16–33%) → also back up to 88 → GPQA (questions written by 61 PhD contractors + expert validation + non-experts reaching only 34% with 30 minutes of Google; PhD experts themselves only 65%) → now 94 → HLE (2500 questions, a $500K prize pool + co-authorship as incentives, with a private set held back). Percy clears up a common misconception: **the limitation of multiple-choice questions is not difficulty, but that they restrict the kinds of questions that can be asked**; the real problem is that exams do not characterize real usage.
- **The three approaches to judging open-ended answers each have holes**: the beauty of Chatbot Arena's pairwise preferences + ELO is that it **does not require every model to run the same set of prompts** (a connected comparison graph is enough to produce a ranking) and can be updated dynamically, but the distribution of judges is unknown, binary preference conflates style with correctness, askers are often asking precisely because they do not know the answer, and there is also the weighting distortion of [[RLHF Sycophancy]]; the [[LLM-as-Judge]] win-rate of AlpacaEval was once gamed because the judge favored long answers (2.0 uses regression to debias), and its correlation with Arena is 0.98, but this "meta-evaluation" is itself circular; the contribution of WildBench is the **per-prompt checklist / rubric** ("CoT for judging"), which scopes down an ill-defined judgment.
- **agent = LM + scaffold, so evaluating an agent is a joint evaluation**: [[SWE-bench]] (2294 tasks / 12 repositories, scored by unit tests, from ~16% in 2024 to 93 now), TerminalBench, CyBench (CTF, ~10% when first released, now solved), MLEBench (75 Kaggle competitions); the same model gets different scores with a different scaffold. Percy lists several practices on which scaffolds have converged: explicit todo planning, hierarchical delegation to sub-agents with clean context, persistent memory through reading and writing files, and [[Context Engineering]] tuned to the specific model (see [[Agent Evaluation]]).
- **Four countermeasures against [[Benchmark Contamination]] and the cracks in each**: (1) infer from the model's preference over question order whether it has seen them (exploiting the exchangeability of data points); (2) reporting norms (if you claim a score, you should also give a justification that the test set was not trained on); (3) fresh evals (LiveCodeBench and others grab content from after the cutoff, but a timestamp does not mean truly new, since code may be derived from old repos); (4) private evals (companies use internal codebases, individuals can use their own unpublished writing; **private data + perplexity is a naturally contamination-resistant combination**). Percy's honest answer to a student's question is "we don't know, because I don't know what is in the training set", and contamination is often more insidious than "accidentally training on the test set".
- **Dataset quality is itself a validity problem**: the reason SWEBench has to be used in its Verified version is precisely that the unit tests in the original were not strict enough; on τ-bench, **an agent that only outputs empty answers can get about 38%**. The advice is therefore that whether you are building a benchmark or running one, you should use tools like Docent to actually audit the traces and confirm that you are measuring what you think you are measuring.

## Involves

- Entities: [[Stanford University]] · [[OpenAI]] · [[Anthropic]] · [[GPT-2]] · [[OpenAI o1]] · [[SWE-bench]]
- Concepts: [[Agent Evaluation]] · [[LLM-as-Judge]] · [[Benchmark Contamination]] · [[Logprob]] · [[Cross-Entropy Loss]] · [[Chain-of-Thought]] · [[Scaling Laws]] · [[Context Engineering]] · [[RLHF Sycophancy]] · [[AI Safety]] · [[Test-Time Compute]]
- [[ARC-AGI]]
- [[Chatbot Arena]]
- [[GPQA]]
- [[MMLU]]
- [[Perplexity]]
- [[Maximum Likelihood Estimation (MLE)]]

## Related sources

- Previous lecture: [[CS336 L11 - Scaling in Practice and Hyperparameter Laws]] (the §perplexity section of this lecture explains why it is suitable for fitting scaling laws); next lecture: [[CS336 L13 - Data Sources and Copyright]] ("first make clear what behavior you want, then discuss what data to train on")
- A practical checklist on the same topic: [[Awesome Agent Evals]] ("if you can eval it, you have built it"; the three-layer decomposition into model / harness / skill is precisely an elaboration of this lecture's "evaluating an agent = evaluating the scaffold + evaluating the LM")

> For details, see the original: `source_path`.
