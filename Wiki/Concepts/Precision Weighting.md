---
type: concept
aliases: [Precision Weighting, Precision-Weighting]
domains: [Robotics, Podcasts]
tags: [concept, neuroscience, predictive-processing, cognition]
updated: 2026-08-03
sources: 2
---
**Precision Weighting** is a mechanism within the [[Predictive Processing]] framework: based on its estimate of how reliable (precise) sensory signals are, the brain dynamically weighs top-down predictions against bottom-up sensory evidence and decides which one dominates perception.

## Why It Matters
- It is the last of the four steps of predictive processing (generative model → prediction → [[Prediction Error]] → precision estimation), acting as the brain's "attentional gating".
- [[Andy Clark]] uses dysregulated precision weights to explain phenomena such as anxiety, depression and [[Neurodiversity]] (autism/schizophrenia).
- It bears a structural similarity to attention / variational inference in deep learning.

## vs.

- **vs. [[Prediction Error]]**: weight vs. content. The two must appear as a pair to constitute a complete inference -- with error but no precision, a system cannot distinguish "the world has changed" from "the sensor has malfunctioned".
- **vs. attention mechanisms ([[Transformer]] attention)**: **structurally similar, but do not treat them as the same thing.** Attention weights are computed from content similarity and are used to select information sources; precision weighting is computed from **reliability estimates** and is used to decide whether top-down or bottom-up dominates. The former is routing, the latter is arbitration. Andy Clark uses precision dysregulation to explain anxiety, depression and [[Neurodiversity]], and this kind of explanation has no counterpart in attention.
- **vs. the variance parameter in variational inference**: the closest mathematical analogy -- precision is the inverse of variance, and weighting means forming an inverse-variance weighted sum (which is exactly the optimal fusion in the Gaussian case). This is also the technical basis for predictive processing's claim to be the "Bayesian brain".

## Related
- [[Predictive Processing]]
- [[Prediction Error]]
- [[Neurodiversity]]
- [[Andy Clark]]

## Appears in

- [[Overthink Ep089 - Psychedelics]]- [[Overthink Ep109 - Predictive Brain with Andy Clark]]
