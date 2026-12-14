---
type: concept
aliases: [Discretion]
domains: [LLM & Deep Learning, Podcasts]
tags: [concept, philosophy, judgment, evaluation, rubric]
updated: 2026-08-03
sources: 1
---
**Discretion** refers to the room that those who apply rules have to exercise judgment where the rules do not fully determine the outcome. Barry Lam's central argument is that this room **cannot possibly be eliminated**: trying to fill it with finer-grained rules only shifts the judgment to "how to interpret the rules".

## Why it matters

It is the philosophical opposite of the [[LLM-as-Judge]] methodology. LLM-as-Judge describes itself as "using a model to approximate human judgment as a scorer that can run in batches", and its feasibility rests on the premise that judgment can be adequately expressed by a rubric. Lam argues that this premise is false:

- **Arbitrary precision**: a rule has to draw a line somewhere (18 years old rather than 17 years and 11 months), and the line itself cannot be justified by the rule. Refining the rule merely pushes the arbitrariness down one level.
- **The case of GRE machine scoring**: automated essay scoring replaces "insight" with computable proxies such as "number of polysyllabic words", which can then be deliberately optimized against. The failure is not that the model is not powerful enough, but that **the thing being replaced is not itself computable**.

**Counterfactual**: without this argument, the criteria drift and rubric alignment problems of [[LLM-as-Judge]] look like mere engineering defects (fixable by switching to a stronger judge or writing a more detailed rubric). With it, part of them is recognized as **structural**, and does not disappear as model capability improves.


## Prerequisites

- [[LLM-as-Judge]] → (this concept)

This concept is the **philosophical opposite** of that methodology, so you must first have seen the object being refuted. The feasibility premise of LLM-as-Judge is that "judgment can be adequately expressed by a rubric", and this page argues that the premise is false: **arbitrary precision** (a rule must draw a line somewhere, the line itself cannot be justified by the rule, and refinement only pushes the arbitrariness down one level).

## vs.

- **vs. [[Agent Evaluation]]**: Agent Evaluation is concerned with "whether the object of evaluation should be the trajectory or the output"; Discretion is concerned with a question further upstream: whatever is being evaluated, how much is inevitably lost in the very step of handing judgment over to rules.

## Related

- [[LLM-as-Judge]] -- the direct interlocutor of this concept
- [[Agent Evaluation]]
- [[Value Capture]] -- an adjacent failure: the former says that judgment cannot be exhausted by rules, the latter says that quantitative metrics in turn reshape those being evaluated

## Appears in

- [[Overthink Ep129 - Discretion with Barry Lam]]

## Next

- [[Value Capture]] -- a companion argument: this page says that judgment cannot be exhausted by rules (**information loss**), while that one says that quantification in turn reshapes those being evaluated (**causal contamination**).
- [[Agent Evaluation]] -- the engineering practice most directly affected: some of its problems are recognized by this page as **structural**, and do not disappear as model capability improves.
- [[Uncertainty Quantification]] -- a partial response from the technical side: at least let the system know when it should not pass judgment.
