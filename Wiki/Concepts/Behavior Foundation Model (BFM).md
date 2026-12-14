---
type: concept
aliases: [Behavior Foundation Model, BFM]
domains: [Robotics]
tags: [concept, humanoid, whole-body-control, foundation-model, robot-learning]
updated: 2026-10-26
sources: 4
---
A **Behavior Foundation Model (BFM)** is a pretrained, general-purpose motion policy backbone for **whole-body control** of humanoid robots: a single pretraining run covers the entire behavior space, and downstream tasks draw on it through goal conditioning / light fine-tuning / hierarchical invocation, instead of training a separate controller for each skill. The TPAMI survey from PolyU + CUHK (included in [[Survey 04 - Manipulation]]) is the first survey dedicated to mapping out this line of work.

## Why it matters

- It is an attempt to push the "foundation model paradigm" down into **low-level motion control**: if the upper-level [[Vision-Language-Action Model (VLA)]] wants to treat walking, grasping and whole-body posture as callable APIs, there has to be a low-level policy that is not trained for a single skill. The stack in [[Survey of NVIDIA Papers]] is organized exactly this way: Cosmos world models supply data → [[GR00T N1]]-class VLAs supply semantics and actions → HOVER / SONIC-class whole-body controllers supply the low-level API.
- **What happens without it**: each skill needs its own set of reward functions, its own round of sim-to-real tuning and its own dedicated controller; the number of skills in [[Humanoid Robotics]] is tied linearly to the amount of engineering work, and motion priors cannot be reused across skills at all. The learning-based approaches that preceded BFM (DeepMimic / AMP) can only "track a given reference motion" and cannot cover unspecified behaviors zero-shot.
- **But it does not yet live up to the word foundation**: the survey measured an 83% success rate for whole-body control on real robots, while the largest humanoid dataset, Humanoid-X, has only **240K clips**, several orders of magnitude short of language/vision corpora, and **scaling laws for BFM are still a blank**. The sim-to-real gap has not disappeared either. Empirical results like SONIC's, with 128 GPUs / 9k GPU·hr covering 100 million MoCap frames, are backed only by [[NVIDIA]]'s in-house compute (see [[Scaling Laws]]).

## Variants / lineage

**model-based** (MPC, WBOSC) → **learning-based** (DeepMimic, AMP) → **BFM** (Motivo, BFM-Zero, SONIC).

The survey's two-level taxonomy:
- **Pretraining**: goal-conditioned / intrinsic reward-driven / forward-backward representation learning
- **Adaptation**: fine-tuning / hierarchical control / behavioral control

## vs.

- **vs. [[Whole-Body Control (WBC)]]**: WBC is the problem (the term also refers to optimization-based solutions, which after 30 years remain the first-choice low-level controllers but are computationally strained under complex contact); BFM is the current "pretrained policy" solution to this problem.
- **vs. [[Vision-Language-Action Model (VLA)]]**: what makes a VLA foundational is the **semantics → action** mapping (input: images + language); what makes a BFM foundational is **motion itself** (input: goal / style / motion latent; output: high-frequency whole-body joint commands). The two are two layers of the stack, and SONIC specifically designs a universal token space to interface with VLAs.
- **vs. [[Imitation Learning]] / motion tracking**: the DeepMimic / AMP tier is about "learning to track a given reference", whereas BFM is required to cover the behavior space that no reference specifies; this is also the source of the data bottleneck: reference motions can be obtained from MoCap via [[Motion Retargeting]], but a behavior space cannot.
- **vs. [[Foundation Model]] (in the general sense)**: a foundation model in the general sense takes scaling laws as the premise of its argument; this is precisely what BFM currently lacks, so "foundation" is for now more of an architectural promise.

## Related

- [[Whole-Body Control (WBC)]] · [[Humanoid Robotics]] · [[Locomotion]] · [[Unitree G1]]
- [[Vision-Language-Action Model (VLA)]] · [[GR00T N1]] · [[NVIDIA GEAR]]
- [[Motion Retargeting]] · [[Sim-to-Real Transfer]] · [[Scaling Laws]] · [[Foundation Model]]

## Appears in

- [[Survey 04 - Manipulation]] - original source of the BFM survey (TPAMI, PolyU / CUHK)
- [[Topic-by-Topic Survey Suite]]
- [[Survey 05 - Locomotion]] - a 30-year retrospective on optimization-based WBC, the prehistory of BFM
- [[Survey of NVIDIA Papers]] - SONIC is one of the BFMs named in the survey
- [[SuperMimic]] - a low-compute route to a general-purpose tracker: about 7200× fewer GPU-h than SONIC (not a like-for-like comparison)
