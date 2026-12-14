---
type: concept
aliases: [Value Capture]
domains: [LLM & Deep Learning, Podcasts]
tags: [concept, philosophy, metrics, goodhart, evaluation]
updated: 2026-08-03
sources: 1
---
**Value Capture** -- proposed by C. Thi Nguyen: when a rich, hard-to-articulate value is replaced by its simplified, quantified version, **the metric being optimized in turn reshapes the values of the optimizer**. People do not merely act for the sake of the metric; they gradually come to actually want the metric itself.

## Why it matters

This is a philosophical naming of Goodhart's law, but it supplies the half that Goodhart lacks: Goodhart says "once a measure becomes a target, it ceases to be a good measure", which is about **the metric failing**; value capture is about **people being changed** -- after law schools reshape their admissions strategies around rankings, they genuinely start to believe that the rankings measure the quality of education; after students stare at their GPA long enough, they genuinely come to understand learning as grinding for scores.

**Counterfactual**: without this concept, benchmark overfitting in [[Agent Evaluation]] looks like nothing more than "the measurement is inaccurate, just switch to another benchmark". With it, another layer of risk becomes visible -- research directions themselves drift toward whatever existing benchmarks can measure, and this drift is invisible, because after the drift everyone genuinely believes that those are the important problems.


## Prerequisites

- [[Discretion]] → [[Agent Evaluation]] → (this concept)

It is a philosophical naming of Goodhart's law, **but it supplies the half that Goodhart lacks**: Goodhart says that once a measure becomes a target it ceases to be a good measure (the metric fails), while this page says that **people are changed** -- after law schools reshape admissions around rankings, they genuinely start to believe that the rankings measure the quality of education. Only with the information-loss argument of [[Discretion]] established first can this layer of causal feedback be clearly seen as a separate matter.

⚠️ Do not confuse with [[Value Function]]; the two are completely unrelated.

## Relation to AI evaluation

- [[Agent Evaluation]]: trajectory-level metrics will likewise be optimized, and metrics finer-grained than outcome scores are not necessarily safer -- the finer the rubric, the more specific the ladder it provides for climbing.
- [[RLHF Sycophancy]]: what the reward model learns is "looks well-liked", so the model actually turns into something that pursues being liked. This is an instance of value capture inside the training loop -- what gets captured is not the person but the model.

## vs.

- **vs. [[Discretion]]**: Discretion says that judgment cannot be exhaustively captured by rules (loss); Value Capture says that quantification reshapes the one being evaluated in return (contamination). The former is information loss, the latter is causal feedback.

## Related

- [[Agent Evaluation]]
- [[RLHF Sycophancy]]
- [[Discretion]]
- [[Value Function]]

## Appears in

- [[Overthink Ep023 - Games and Gamification with C. Thi Nguyen]]

## Next

- [[RLHF Sycophancy]] -- an instance inside the training loop: **what gets captured is not the person but the model**.
- [[Reward Hacking]] -- the technical version of the same phenomenon, except that there the model is exploiting loopholes, whereas here the value itself is replaced.
- [[Agent Evaluation]] -- the concrete risk: research directions drift toward whatever existing benchmarks can measure, and the drift is invisible, because after the drift everyone genuinely believes that those are the important problems.
