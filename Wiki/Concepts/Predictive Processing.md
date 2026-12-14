---
type: concept
aliases:
  - Predictive Processing
domains: [Robotics, Podcasts]
tags:
  - concept
  - cognitive-science
  - neuroscience
  - philosophy-of-mind
updated: 2026-08-03
sources: 4
---

A theory of cognition proposed by Andy Clark (University of Edinburgh): the brain is not a machine that passively receives sensory signals, but actively maintains a generative model of the world, continually updating its internal representations by comparing the error between "predictions" and "actual sensory input."

## Why It Matters

- Explains cognitive phenomena such as perception, movement, attention, and emotion within a single framework
- Highly isomorphic to the [[World Model]] at the computational level: both are generative models that "minimize prediction error"
- In discussions of [[Embodied Intelligence]], predictive processing provides a cognitive-science basis for "why the body matters": prediction requires active action (active inference) to gather information
- Karl Friston's **Free Energy Principle** is its mathematical formalization, unifying perception and action as the minimization of variational free energy


## Prerequisites

- [[World Model]] → (this concept)

There is only one prerequisite, and its direction is **looking back at theory from engineering**: this vault entered this concept from the computational side. Starting with the concrete form of the [[World Model]] (encoder, latent state, rollout) and then seeing how cognitive science uses the same structure to explain perception and action takes far less effort than reading it the other way around.

⚠️ It is filed under the research track (`domains:` includes Robotics) rather than pure philosophy precisely because of this isomorphism; [[Body Schema]] is filed there for the same reason.

## Variants / Lineage

| Framework | Key Figures | Core Claim |
|---|---|---|
| Predictive Coding | Rao & Ballard (1999) | Prediction errors are passed between levels of the cortical hierarchy |
| Predictive Processing | Andy Clark | Extends to whole-body cognition and active inference |
| Active Inference | Karl Friston | Action is one means of reducing prediction error |
| Free Energy Principle | Karl Friston | A unified mathematical theory of organisms minimizing sensory surprise |

## vs. Neighboring Concepts

| | Predictive Processing | [[World Model]] | Behaviorism |
|---|---|---|---|
| Level | Cognitive/neuroscience theory | Computational/engineering implementation | Behavioral observation |
| Internal representation | Explicit generative model | Latent variable space | None |
| Role of action | Actively gathering information | Planning tool | Stimulus-response |

## Related

- [[World Model]]
- [[Embodied Intelligence]]
- [[Dreamer]]
- [[V-JEPA 2]]
- [[Affordance]]
- [[Full-Stack Robotics]]
- [[Precision Weighting]] — framework component (precision weighting of prediction errors)
- [[Prediction Error]] — the framework's core signal
- [[Neurodiversity]] — an explanation from the predictive-processing perspective
- [[Anil Seth]] — holds the "perception as controlled hallucination" position within the same framework, which constitutes the main point of disagreement with [[Andy Clark]]
- [[Brain in a Vat]] — likewise opposes the passive view of perception, but takes a necessary-condition route rather than a mechanistic one

## Appears in

- [[Overthink Ep109 - Predictive Brain with Andy Clark]]
- [[Overthink Ep089 - Psychedelics]]
- [[Overthink Ep065 - Hearing]]
- [[Overthink Ep135 - Travel]]

## Next

- [[JEPA (Joint Embedding Predictive Architecture)]] — the closest counterpart on the engineering side: both argue that prediction should happen at the level of abstract representations rather than at the sensory level.
- [[Embodiment]] — where the active inference thread lands: prediction requires active action to gather information, so the body is not a peripheral but part of the inference loop.
- [[Body Schema]] — made concrete in the surgical setting: whether instruments are incorporated into the body schema bears directly on the debate over "whether haptic feedback is the wrong direction."
