---
type: source
aliases:
  - Deep Dive into Yann LeCun's JEPA
  - JEPA Deep Dive
domains: [Blog, LLM & Deep Learning, Robotics]
source_path: "[[Deep Dive into Yann LeCun's JEPA]]"
authors: Rohit Bandaru
venue: rohitbandaru.github.io blog (2024-07-31; V-JEPA 2 section added 2025-07-04)
date: 2024-07-31
tags: [jepa, world-model, self-supervised, energy-based-model, v-jepa, blog]
updated: 2026-09-22
---
## TL;DR
A long blog post by [[Rohit Bandaru]] covering [[Yann LeCun]]'s entire research program: it starts with LeCun's critique of LLMs / generative AI, then presents his proposed modular framework for autonomous intelligence, then the energy-based model formulation of [[JEPA (Joint Embedding Predictive Architecture)|JEPA]] / H-JEPA, and finally arrives at three implemented JEPAs (I-JEPA, V-JEPA, MC-JEPA). A section on [[V-JEPA 2]] was added in 2025. Its coverage largely overlaps with [[Survey of JEPA Papers]]. What sets it apart is that it walks through every module of the position paper in a tutorial style, which makes it a good introductory read for the JEPA line of work.

## Key contributions / claims
- **Chain of motivation**: LLMs have three weaknesses (hallucination, reasoning that does not generalize, and no long-horizon planning because they predict token by token). The author argues that the root cause is a lack of common sense, and understands common sense as "a collection of [[World Model|world models]]". Autonomous driving serves as the point of comparison: a human needs only about 20 hours to learn to drive.
- **Modular framework**: configurator / perception / world model / cost / short-term memory / actor. The actor's Mode 1 (reactive policy) and Mode 2 (planning with the world model to optimize an action sequence) correspond to Kahneman's System 1 / 2 (see [[Dual-System Architecture (System 1 - System 2)|dual-system architecture]]).
- **EBM perspective**: an energy $E(x,y)$ measures whether $x$ and $y$ are compatible, with no requirement for probabilistic normalization. There are two ways to prevent collapse: contrastive (the number of negative samples explodes with dimensionality) and regularized. The latter uses four criteria: maximize the information content of $s_x$ and $s_y$, minimize the prediction error, and minimize the information content of the latent variable $z$. This is the original formulation of the [[Representation Collapse]] problem.
- **H-JEPA**: the more information a representation carries, the harder it is to predict. So the lower level handles short-term, fine-grained prediction, and the higher level handles long-term, abstract prediction. The author points out that "two levels" is an arbitrary choice, and nobody yet knows how many levels are really needed.
- **The implementations realized so far are all just self-supervised pretraining** and are not yet connected to planning. I-JEPA uses a ViT and predicts multiple target blocks from one context block, with the targets given by an EMA encoder. V-JEPA uses 16×16×2 spatiotemporal patches, repeats the mask along the temporal axis so that the task is not too easy, and uses two kinds of masks, short-range and long-range. MC-JEPA uses a shared encoder to do optical flow (motion) and SSL (content) at the same time. The common selling point of all three is that they reach very strong downstream performance with fewer epochs.
- **V-JEPA 2 (2025 addition)**: neither the architecture nor the pretraining method changed; only the scale was increased: the largest model grew from ViT-H (recorded as 600M in the paper, written as 630M in the blog post) to ViT-g (about 1B, verified against the paper), and the data expanded from VideoMix2M to VideoMix22M. Post-training follows the LLM playbook: progressive-resolution (a cooldown stage that increases from 16 frames to 64 frames, equivalent to long-context fine-tuning), attentive probe, connection to an LLM for video question answering, and action-conditioned post-training.

## Related entries
- Entities: [[Yann LeCun]] · [[V-JEPA 2]] · [[Meta AI]] · [[Rohit Bandaru]]
- Concepts: [[JEPA (Joint Embedding Predictive Architecture)]] · [[World Model]] · [[Self-Supervised Learning]] · [[Representation Collapse]] · [[Contrastive Learning]] · [[Dual-System Architecture (System 1 - System 2)]]

## Related sources
- [[Survey of JEPA Papers]]: a systematic survey of the same topic; everything in this card is developed in more detail there
- [[LeWorldModel (LeWM)]]: an end-to-end JEPA world model that appeared after this blog post was written, answering the post's question of "how to prevent collapse elegantly"
- [[CS25 L02 - JEPA and World Models]]: a lecture version of the same main thread

> For details, see the original at `source_path` (inside the vault it is a bookmark plus a self-written summary of key points; to read the full text, click its `source` link). This card only provides synthesis and cross-references.
