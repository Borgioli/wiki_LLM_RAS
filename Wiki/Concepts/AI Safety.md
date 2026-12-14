---
type: concept
aliases:
  - AI Safety
domains: [LLM & Deep Learning, Podcasts]
tags: []
updated: 2026-08-03
sources: 9
---

**AI Safety** is a broad field of discourse covering widely disparate concerns, from real-world algorithmic bias and discriminatory deployment to existential risk (x-risk) at the [[AGI]] level. Its core question is: how do we ensure that the behavior of AI systems is aligned with human values, and who gets to define "alignment" itself.

## Why It Matters

AI Safety is both a technical problem (how to train models that do not exhibit dangerous behavior) and a political one (whose safety and whose values take priority). As the capabilities of [[Large Language Model]]s expand rapidly, the Safety discussion has entered the mainstream: [[Anthropic]] takes "responsible scaling" as its core mission; [[OpenAI]] debates internally the tension between safety and commercialization; and on the [[Lex Fridman]] podcast, safety is a thread that runs throughout.

Main dimensions of concern:
- **Near-term harms**: bias/discrimination, disinformation, job displacement, erosion of privacy.
- **Medium-term systemic risks**: concentration of power, AI-assisted surveillance, loss of control over military applications.
- **Long-term existential risk (x-risk)**: goal misalignment of superhuman AGI, value lock-in.


## Prerequisites

- [[RLHF]] → [[AGI]] → (this concept)

[[RLHF]] is the entry point on the technical side (the first operational implementation of alignment), while [[AGI]] is the entry point on the discourse side (the premise of long-term risk arguments). **Both threads must be present at once**, otherwise this page collapses into one half of itself: with only the technology, you will not understand the concerns of governance and Critical AI Studies; with only the narrative, you will not know what alignment actually does.

## Variants/Genealogy

- **Alignment Research**: the technical route, including methods such as [[RLHF]], [[Constitutional AI]], and interpretability ([[Mechanistic Interpretability]]). The goal is to have models learn human intent rather than literal instructions.
- **Governance / Policy**: regulatory frameworks, audits, red teaming, international coordination (e.g. the AI Safety Summit).
- **[[Effective Altruism]] (EA)**: not a branch of AI Safety, but an **external allocation framework** that placed this issue high on the priority list and supplied it with funding and a talent pipeline (Open Philanthropy, 80,000 Hours). See its own page for details; for how it divides up with this page, see the vs. section below.
- **Critical AI Studies**: focuses on present-day power structures, labor conditions (annotation workers), and global digital colonialism; representative figures and material include some of the topics from Jiayi Weng's interviews, and Shazeda Ahmed.

## vs.

- **vs. [[AGI]]**: AGI is a description of a technical goal; AI Safety is a normative response to the potential harms of AGI (and its precursors). The two are deeply entangled in discourse, but Safety does not presuppose the arrival of AGI.
- **vs. [[Mechanistic Interpretability]]**: the latter is a research direction within the AI Safety technology stack, aiming to understand the internal mechanisms of models; AI Safety is the larger discourse and value framework that contains this kind of research.
- **vs. [[RLHF]]**: RLHF is the mainstream training technique for aligning models with human preferences; AI Safety is the normative concern that drives such techniques to be prioritized in research.
- **vs. [[Effective Altruism]]**: EA is a decision procedure for allocating resources, and AI Safety is one issue that it ranks first. The two were tightly coupled from 2015 to 2022, but today most AI safety researchers have no organizational ties to EA, so equating the two is a common misreading. (This wiki once listed EA as an alias of this page; on 2026-07-27 it was split into a separate page.)

## Related

- [[Rationalist Community]]
- [[Effective Altruism]]
- [[Long-Termism]]
- [[AGI]]
- [[Large Language Model]]
- [[RLHF]]
- [[Mechanistic Interpretability]]
- [[Anthropic]]
- [[OpenAI]]
- [[Lex Fridman]]
- [[Jiayi Weng]]
- [[Post-Training]]
- [[Human Data]]
- [[Scaling Laws]]
- [[Émile P. Torres]] — the foremost internal critic of x-risk / longtermist discourse
- [[AI Co-Scientist]]
- [[Hallucination]]
- [[Reward Hacking]]
- [[Vivek Natarajan]]
- [[Human-Robot Collaboration (HRC)]]
- [[Claude (Anthropic)|Claude]]

## Appears in

- [[Overthink Ep101 - AI Safety with Shazeda Ahmed]]
- [[Map of the Rationalist Community]] (a snapshot of the community genealogy of this agenda: the relative positions of the three layers [[LessWrong]] / [[MIRI]] / EA)
- [[Overthink Ep116 - Extinction]]

## Next

- [[Constitutional AI]] — the most concrete strand of the technical route: self-critique driven by an explicit constitution replaces human preference labeling.
- [[Reward Hacking]] — the most operational instance of alignment failure, and also the technical version of "a metric is not the same as a value".
- [[Effective Altruism]] — ⚠️ not a branch of it, but an **external allocation framework** that placed this issue high on the priority list and provided funding and a talent pipeline.
