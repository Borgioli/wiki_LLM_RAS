---
type: concept
aliases: [Prediction Error]
domains: [Robotics, Podcasts]
tags: [concept, neuroscience, predictive-processing, cognition]
updated: 2026-08-03
sources: 2
---
**Prediction Error** is the core signal of [[Predictive Processing]]: the difference between the predictions of the brain's internal generative model and the actual sensory input; minimizing prediction error drives perception, learning and action.

## Why it matters
- It is the key link in the four steps of predictive processing (prediction → processing prediction error → [[Precision Weighting]]); the brain only passes the "unexpected" part upward.
- [[Andy Clark]] emphasizes that error signals keep the brain anchored to the real world, so perception is not purely "controlled hallucination" (where he differs from Anil Seth).
- It structurally echoes the loss/residual signals in machine learning and variational inference.

## vs.

- **vs. loss / residual in machine learning**: same structural origin but **opposite role**. The ML loss is an external scalar at training time that does not exist at inference time; prediction error is **a signal of the inference loop itself**, traveling up the hierarchy at every moment. This difference means that the brain's bandwidth strategy of "only passing the unexpected part upward" has no counterpart in standard feedforward networks.
- **vs. [[Precision Weighting]]**: error is the **content** (how large the difference is), precision is the **weight** (how much this difference should be trusted). An error of the same size drives belief updating under high precision and is ignored as noise under low precision; without the latter, the former cannot explain attention and hallucination.
- **vs. [[Uncertainty Quantification]]**: the closest counterpart on the engineering side, but pointing in a different direction: UQ estimates "how uncertain my prediction is", whereas prediction error is the already realized quantity of "how wrong I was".

## Related
- [[Predictive Processing]]
- [[Precision Weighting]]
- [[Andy Clark]]

## Appears in

- [[Overthink Ep089 - Psychedelics]]- [[Overthink Ep109 - Predictive Brain with Andy Clark]]
