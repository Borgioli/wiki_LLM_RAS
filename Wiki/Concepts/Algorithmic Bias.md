---
type: concept
aliases: [Algorithmic Bias, Algorithmic Discrimination]
domains: [LLM & Deep Learning, Podcasts]
tags: [concept, ai-ethics, fairness, ai-safety]
updated: 2026-08-03
sources: 8
---
**Algorithmic Bias** refers to systematic unfairness produced by AI systems because of their training data or design, leading to discriminatory outcomes for particular groups (e.g., wrongful arrests from facial recognition, credit/hiring discrimination).

## Why It Matters
- [[Shazeda Ahmed]] points out that AGI doomsday narratives obscure **real harms happening now**, such as algorithmic bias, which is the often-marginalized of the two discourses within [[AI Safety]].
- It exemplifies the blind spot of an AI safety community that is "dominated by CS/engineering backgrounds and lacking social science perspectives."
- It is a core lever for [[AI Ethics]] and AI governance.


## Prerequisites

- [[AI Ethics]] → (this concept)

There is a single prerequisite, but its difference from "the model is not accurate enough" must be spelled out: bias is **not an accuracy problem**. A model that is more accurate overall can be systematically worse on a particular subgroup, and aggregate metrics cannot see this. That is why it needs to be a standalone concept rather than being filed under evaluation error.

## vs.

- **vs. insufficient model accuracy**: **The most important line to draw.** Bias is not an accuracy problem: a model with higher overall accuracy can be systematically worse on a particular subgroup, and aggregate metrics cannot see this. Diagnosis must be done **group by group**, which is also why "switching to a stronger model" is not a solution.
- **vs. Dataset Bias**: Dataset bias is **one of the causes**, not a synonym. Even if the training distribution is perfectly balanced, bias still arises when the target variable itself encodes historical discrimination (using "past arrest records" to predict crime). Such problems have no solution at the data level; one can only go back to the problem definition.
- **vs. [[Calibration]]**: Calibration is one of the measurable technical levers (between-group calibration differences), but **good calibration does not equal fairness**: a model that is well calibrated for every group may still give one group systematically lower scores. Fairness has multiple mutually incompatible formal definitions, and it has been proven that they cannot all be satisfied simultaneously.
- **vs. [[Existential Risk]]**: The debate recorded in this vault runs exactly along this line. [[Shazeda Ahmed]]'s criticism is that the volume of the x-risk narrative drowns out present harms like the one on this page, and that the two are competing for the same pool of funding and policy attention.

## Related
- [[AI Safety]]
- [[AI Ethics]]
- [[Existential Risk]]
- [[Shazeda Ahmed]]

## Appears in
- [[Overthink Ep101 - AI Safety with Shazeda Ahmed]]
- [[Overthink Ep009 - Parrhesia]]
- [[Overthink Ep031 - Genomics with Joel Michael Reynolds]]
- [[Overthink Ep062 - Curiosity]]
- [[Overthink Ep096 - Fatphobia with Kate Manne]]
- [[Overthink Ep124 - Intuition]]
- [[Overthink Ep163 - Personality]]

## Next

- [[Calibration]]: one of the technical levers. Between-group calibration differences are a measurable form of bias.
- [[Data Deduplication]]: a source on the data side, namely the parts that are over- or under-represented in the training distribution.
- [[AI Safety]]: a contrast in division of labor, between near-term measurable harms and long-term risk arguments.
