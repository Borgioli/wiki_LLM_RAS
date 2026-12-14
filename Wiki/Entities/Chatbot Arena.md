---
type: entity
category: benchmark
aliases: [LLM Arena, Chatbot Arena, Arena AI]
domains: [LLM & Deep Learning]
tags: [entity, benchmark, evaluation, human-preference, elo]
updated: 2026-08-03
sources: 1
---
A public platform that evaluates chat models using **anonymous pairwise human preference + ELO ranking** (Chiang+ 2024, now called Arena AI). In the evaluation lecture of CS336, Percy lists it as one of four mutually non-equivalent perspectives on "what makes a good model" -- it represents the **human preference** branch.

## Key facts

- **Data collection**: a random person on the internet visits the website and enters a prompt → gets two responses from **random anonymous models** → judges whether A is better / B is better / both are good / both are bad. Percy calls it "a rather clever idea".
- **ELO fitting**: $p(A\ \text{wins}) = 1/(1+10^{(\mathrm{ELO}_B-\mathrm{ELO}_A)/400)}$, with each model's rating as a parameter, maximizing the probability of all pairwise comparisons.
- **Three real benefits**: (1) prompts come from real users with genuine usage intent; (2) **there is no need to feed the same set of prompts to all models** -- as in chess, as long as the comparison graph is connected, a ranking can be derived from sparse sampling (this is crucial, because the judges are humans, and you cannot expect one person to rate all models); (3) it is dynamic: new models/new prompts can be incorporated at any time.
- **Five known cracks**: the distribution of judges is unclear ("a bit like the wild west", with bias, spammers, and even people submitting their own models to game the scores); binary preference **conflates style with correctness**; askers often ask precisely because they do not know the answer, so they can hardly judge correctness; [[RLHF Sycophancy]] causes pleasing answers to be over-weighted; style tuning (longer responses, added bullets) can significantly raise preference scores while standard benchmarks barely move.
- **It has become the de facto baseline for meta-evaluation**: AlpacaEval has a correlation of **0.98** with it (so [[LLM-as-Judge]] can be used to replace humans), and WildBench also uses "correlates well with Arena" as a sanity check -- Percy candidly admits that **this is somewhat circular**, and the 0.98 only holds for the set of models "no stronger than the GPT-4 preview of that time".

## Related

- [[LLM-as-Judge]] -- used by AlpacaEval / WildBench to replace human judges, and its length bias
- [[RLHF Sycophancy]] -- one of the mechanisms behind distortion in Arena rankings
- [[MMLU]] · [[GPQA]] -- exam-style benchmarks, which make the opposite trade-off to it in the difficulty / realism / validity triangle
- [[Perplexity]] -- distribution-level evaluation, in contrast to task/preference-level evaluation
- [[Agent Evaluation]] · [[SWE-bench]] · [[Benchmark Contamination]]
- [[Percy Liang]] -- the lecturer of this session, who positions evaluation as "an act that shapes the direction of the field"
- [[Maximum Likelihood Estimation (MLE)]]

## Appears in

- [[CS336 L12 - Model Evaluation]]
