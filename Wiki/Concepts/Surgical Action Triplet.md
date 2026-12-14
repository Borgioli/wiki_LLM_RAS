---
type: concept
aliases:
  - Surgical Action Triplet
  - Action Triplet
  - instrument-verb-target
  - IVT
domains:
  - Surgery Robotics
tags:
  - concept
  - annotation
  - surgical-workflow
  - evaluation
updated: 2026-10-05
sources: 5
---

# Surgical Action Triplet

**Surgical action triplet**: a structured annotation format that encodes "what is happening" in surgical video as **⟨instrument, verb, target⟩** (the instrument, the action, and the object acted upon). Established by the line of work around [[CholecT50]], it is an intermediate granularity in surgical scene understanding that is **finer than phase and more semantic than pixels**.

## Why It Matters / Motivation

- **What problem it solves / where it came from**: early surgical video annotation had only the single level of **surgical phase** (see [[Cholec80]] / [[Surgical Phase Recognition]]), which is too coarse: all the specific operations within an entire stretch of "dissecting Calot's triangle" were compressed into one label. Purely pixel-level models, meanwhile, do not produce verifiable semantics. The triplet explicitly separates "who did what to whom", so that the same verb acting on different tissues, or the same instrument performing different actions, can be distinguished.
- **What would happen if it disappeared** (counterfactual): surgical workflow understanding would fall back to the level of "phase classification" and lose verifiable descriptions of **specific operative steps**; downstream automatic surgical report generation, skill and safety analysis, and action-conditioned world models would all lose their annotation anchor. Evaluation would also degrade: the compositionality of triplets allows "unseen combinations" to be measured separately, a test of generalization that pure phase labels cannot offer.

## Prerequisites

- [[Surgical Phase Recognition]] → [[Surgical Tool Detection]] → (this concept)

## Structure and Difficulties

- **Combinatorial explosion**: the values of the three slots multiply together, making long-tail combinations extremely sparse; this is the root of why evaluation is difficult in this area.
- **Evaluation needs dedicated metrics**: [[CholecT50 (Data Splits and Metrics)]] set out dedicated split and metric rules (ivtmetrics) precisely because directly applying multi-label classification metrics to combined labels is misleading.
- It and the **gesture vocabulary** of [[JIGSAWS]] (15 atomic activities) are two different approaches to "going fine-grained": JIGSAWS takes the route of a **closed vocabulary + temporal segmentation** (aimed at skill assessment), while triplets take the route of **compositional semantics** (aimed at scene understanding).

## vs.

| Concept | Difference |
|---|---|
| [[Surgical Phase Recognition]] | Phase is coarse-grained temporal segmentation; triplets are fine-grained semantic annotation. The former answers "which step have we reached", the latter "what is being done right now" |
| Gesture vocabulary of [[JIGSAWS]] | Closed vocabulary of atomic actions + temporal segmentation, serving skill assessment; triplets are compositional, serving scene understanding and report generation |
| [[Action Tokenization]] (VLA) | VLA action tokens are oriented toward **control output** (what the robot should execute); triplets are oriented toward **observation understanding** (what happened in the video). The directions are opposite |

## Related

- [[CholecT50]] · [[Cholec80]] · [[CholecT50 (Data Splits and Metrics)]] · [[EndoNet (Cholec80)]]
- [[Surgical Phase Recognition]] · [[Surgical Tool Detection]] · [[Surgical Anticipation]]
- [[Nicolas Padoy]] · [[IHU Strasbourg]]: the leading figure and institution in this area
- [[Surgical Data Science]]: the overarching research program
- [[JIGSAWS]]: another route to fine granularity
- [[Cholecystectomy]]

## Appears in

- [[CholecT50 (Data Splits and Metrics)]]: the split / metric rules that established this annotation format
- [[EndoNet (Cholec80)]]: its parent dataset and phase/tool annotation layer, the predecessor of triplets

## Next

- [[Surgical Data Science]]: triplets are a concrete product of the perception segment of that program; returning to the program shows clearly where they sit along the whole perception → modeling → decision chain.
- [[JIGSAWS]]: compare with another fine-grained annotation philosophy (closed vocabulary vs. compositional semantics); only by reading the two together can one understand the design space of "how surgical annotation should be designed".
