---
type: concept
aliases:
  - Demonstration Data Curation
  - Demonstration Data Cleaning
  - Data Curation
  - Demo Curation
domains:
  - Robotics
  - Surgery Robotics
tags: [concept, data, imitation-learning, demonstration-data, data-quality]
updated: 2026-09-29
sources: 2
---

**Demonstration data curation** refers to the deletion, trimming and relabeling applied to demonstration data before it is fed into [[Imitation Learning]]: removing failed or anomalous episodes, cutting off the idle segments at the start and end, and correcting task description text. It does not deal with "how much to collect" (that is a question for [[Teleoperation]] and [[Human Data]]), but with **which frames, once collected, really belong in the training set**.

## Why it matters / Motivation

- **What problem it solves**: [[Behavior Cloning]] fits the *distribution* of the demonstrations, not the demonstrator's *intent*. Anything that appears frequently in the data gets learned, including these **near-zero-action frames**: the teleoperator adjusting posture, hesitating before a grasp, or waiting after the task is finished. If idle frames make up a non-trivial share, the policy learns "output ≈ no motion" as a high-probability behavior, which shows up at rollout as **getting stuck and not moving**. This is the entire content of the [[LeRobot Dataset Editor]] tweet: it bit repeatedly while fine-tuning [[π₀ (pi-0)|π0.5]].
- **Why it cannot be fixed on the training side**: this kind of failure is **invisible on the loss curve**: the policy's predictions on idle frames are *correct*, as it faithfully reproduces the data. Metrics all green while behavior degrades is the typical fingerprint of a data distribution problem. So the only points of entry are curation beforehand plus rollout observation afterwards, not hyperparameter tuning.
- **What happens if it disappears** (counterfactual): the number of demonstrations would keep rising, but nobody would be responsible for "the fraction of useful frames per demonstration". The data efficiency of BC (50 to 200 demonstrations are enough to learn the nominal behavior, see [[Behavior Cloning]]) would turn into fragility: few samples mean that **a single dirty demonstration carries a large weight**, and one episode containing 30 seconds of idling is enough to raise the stationary action to the mode in a dataset of a few dozen episodes.

## Prerequisites

- [[Imitation Learning]] → [[Behavior Cloning]] → (this concept)

The order cannot be reversed: only after accepting that "BC = supervised learning on demonstrations, with no reward function to tell the policy what it *should* do" does it become clear that curation is not an optional preprocessing polish, but **the only place in this paradigm where preferences can be expressed**. With a reward function, bad data can be discounted; in BC, the data is the objective itself.

## Variants / Taxonomy

| Operation | What it fixes | Cost |
|---|---|---|
| **Trimming the start and end** | Idle lead-in / tail: the most common and the easiest to accumulate | In [[LeRobot]] v3.0 it only moves timestamp pointers, with no re-encoding |
| **Deleting an episode** | Entire takes with failures, collisions or teleoperation errors | Requires renumbering and recomputing aggregate statistics |
| **Relabeling task text** | Wrong / vague instructions in language-conditioned VLAs | Requires remapping `task_index` |
| **Cutting out a middle segment / splitting** | Long pauses midway | Unsupported by most tools (breaks the assumption of "one episode, one contiguous interval") |
| **Reusing failed demonstrations** | Not deleted, but repurposed as teaching material for "recovery behavior" | TRI's approach, the opposite orientation to deletion; see the covariate shift section in [[Behavior Cloning]] |

> 📌 **Can curation be automated? This vault already has one piece of positive evidence.** [[Expanded CRCD]] shows that the dVRK clutch / camera foot pedals **can be predicted from the kinematics themselves (F1 0.95–0.99)**: when the clutch is pressed, the MTM and PSM are decoupled (the surgeon is moving, the instrument is not), which is precisely the surgical teleoperation version of an idle segment. Since it is predictable, **it may also be possible to infer and automatically remove this contamination in datasets without pedal recordings**, so curation need not remain at manual editing by eye forever. Compare [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]]: when the clutch channel is missing, taking the MTM as the action fits spurious causality, while taking the PSM as the action makes the whole "hand repositioning" segment vanish. For the same stretch of data, whether to delete or keep it depends on which side the action is defined on.

## vs.

- Difference from [[Data Filtering]]: the two are projections of the same thing onto two modalities. The LLM side filters 3T out of 240T tokens, the criterion is "does it look like good text", and the unit is the **document**; on the robotics side the units are **frames and episodes**, the criterion is "is anything being done in this stretch", and the data volume is so small that every item has to be reviewed by human eye. So it is more like editing than filtering, and the tool accordingly takes the form of a UI with a timeline rather than a fastText classifier.
- Difference from [[Teleoperation]]: Teleoperation is the means of collection (where the data comes from), while this concept is the selection after collection (which data goes into the training set). For the quality problems of a given demonstration, half is determined by the collection protocol and half by curation.
- Difference from [[Data Deduplication]]: deduplication targets **repeated occurrences of the same content**, while curation targets **content that is itself uninformative** (idle frames all differ from one another yet are equally useless).

## Related

- [[Behavior Cloning]] · [[Imitation Learning]] · [[Covariate Shift]]
- [[Teleoperation]] · [[Human Data]] · [[DROID]]
- [[Expanded CRCD]] · [[CRCD - Integrating Kinematics, Pedal Signals, and Endoscopic Videos]]: the same problem on the surgical side (clutch segment = idle segment), with evidence that it can be identified automatically
- [[dVRK (da Vinci Research Kit)]]
- [[LeRobot]]: the format determines how cheap curation operations are
- [[Action Chunking]]: action chunking reduces the impact of single-frame noise, but offers no immunity to **contiguous stretches** of idle: when an entire chunk is stationary, what gets learned is a stationary chunk
- [[Data Filtering]] · [[Data Deduplication]] · [[Synthetic Data]]: the corresponding processing steps on the LLM side
- [[Vision-Language-Action Model (VLA)]] · [[π₀ (pi-0)]]

## Appears in

- [[LeRobot Dataset Editor]]: contributes the most concrete piece of evidence for this concept (idle → the policy learns not to move) and a set of actionable editing primitives (trim / delete / relabel)
- [[Expanded CRCD]]: contributes the direction that "segments to be removed can be identified automatically" (pedal state can be predicted from kinematics, F1 0.95–0.99)

## Next

- [[Covariate Shift]]: clean curation only addresses "what is in the data", not "where the policy goes after drifting off, to places the data does not cover"; the two are the two halves of the data side of BC.
- [[Data Filtering]]: see how far the LLM side has already gone on the same problem (rule-based → classifier-based → synthetic rewriting); the robotics side is currently still at the stage of manual editing by eye.
