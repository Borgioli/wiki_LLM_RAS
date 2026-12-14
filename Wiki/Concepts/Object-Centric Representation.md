---
type: concept
aliases: [Object-Centric Representation, Object-Centric Learning, Slot Attention, Slot Representation]
domains: [LLM & Deep Learning, Robotics]
tags: [concept, representation-learning, world-model, jepa, causality]
updated: 2026-08-03
sources: 1
---
**Object-Centric Representation** means assigning the features of an image/video to K **object slots**, so that each slot specifically represents one object, replacing the semantically unaligned patch representation of ViT-style models. The representative mechanism is **Slot Attention** (Locatello et al., 2020): slots serve as the Query and patch features as the Key/Value; the slots "compete" for the features of different regions and are then updated iteratively through a GRU until each converges on its own object.

## Why it matters

In a world model, what you really want to learn is **"who affects whom"**. Patch representations cannot do this -- a patch does not correspond to any semantic entity, so the model has no way to express "the state of the banana depends on the monkey".

**Counterfactual (the experiments in CS25 L02 show this very cleanly)**: without object-level representations, you cannot do **object-level masking** (masking out an entire slot rather than random patches), so the model can take the shortcut of "interpolating between the representations of the preceding and following frames" -- what it learns is correlation rather than causation. The consequence is visible to the naked eye on PHYRE: OC-JEPA predicts **rods hanging in mid-air** (two rods come close to each other and just stop there), whereas Causal JEPA, with object masking added, is forced to learn physical dependencies; attention probes also show that the former often looks at the wrong object (the cup containing the blue ball instead of the relevant rod). On CLEVRER, the most significant improvement is precisely on **counterfactual questions** ("what would happen if a certain object did not exist").

But the speaker also firmly established a counterintuitive conclusion: **the improvement does not come from the object-centric representation itself, but from the masking mechanism**. Simply replacing DINO-WM's patches with slots (OC-DINO-WM) actually makes performance **drop substantially** -- first, the predictor was changed from a causal transformer to a bidirectional one; second, slots extracted from a single static image do not contain dynamic attributes such as velocity/acceleration, which cannot be defined from one image. The magnitudes in the ablation: adding action nodes + a bidirectional Transformer gives **+15%**, and adding object masking on top gives **a further +28%** relative to that baseline.

An incidental engineering benefit is token efficiency: DINO-WM has to ingest 196 patches (ViT-S, 384 dimensions each), whereas each slot only needs to carry a few attributes such as color / shape / position / rotation.

## Variants / lineage

Slot Attention (Locatello 2020, the underlying mechanism) → **OC-JEPA** (directly replaces DINO-WM's patches with slots) → **Causal JEPA** (+ object-level masking + bidirectional Transformer + identity token). The video-side baselines are VideoSAUR and SAVi.

Two structural nuisances and their solutions:
- **Permutation equivariance**: slot order has no intrinsic meaning, and "slot 1" of video A does not correspond to slot 1 of video B -- so positional encoding can be added along the temporal axis, but not along the slot axis. Causal JEPA's solution is **not to mask the slots of the first time step** and to use them as **identity tokens**: mask token = identity token + learnable mask token + positional encoding.
- **The encoder's ceiling**: Slot Attention performs poorly under occlusion, and objects appearing/disappearing midway are also hard to handle -- this is currently the biggest limitation of this line of work.

## vs.

- **vs. patch representations ([[Vision Transformer (ViT)]] / DINO-WM)**: patches are a **uniform partition**, slots are a **competitive assignment**; the former have a fixed token count and are not semantically aligned, while the latter are few in number and semantically aligned but need an extra mechanism to maintain identity across frames.
- **vs. pixel-space generative world models** (the Sora / Genie / Gaia line): that route models task-irrelevant things such as lighting and texture; object-centric representation compresses the prediction target to "which objects exist and what state each is in", at the cost of inheriting the upper limit of the encoder's segmentation ability.
- **vs. general latent-space prediction in [[JEPA (Joint Embedding Predictive Architecture)]]**: JEPA only requires "predicting in latent space" and does not prescribe the structure of that latent space; object-centric representation **imposes an entity decomposition** on this latent space, thereby gaining expressive power for causal/counterfactual questions. For the same reason, its means of countering [[Representation Collapse]] is also different -- it relies on masking to create prediction pressure rather than on EMA / stop-gradient.
- **vs. [[Latent Dynamics]]**: latent dynamics is concerned with "how the latent state evolves with actions", while object-centric representation is concerned with "**what the latent state is made of**"; the two are orthogonal, and Causal JEPA is a combination of both.

## Related

- [[JEPA (Joint Embedding Predictive Architecture)]] · [[World Model]] · [[Latent Dynamics]]
- [[Representation Learning]] · [[Representation Collapse]]
- [[Vision Transformer (ViT)]] · [[Transformer]]
- [[Model Predictive Control (MPC)]] -- the narrower the representation, the more likely online planning can run in real time
- [[Vision-Language-Action Model (VLA)]] · [[V-JEPA 2]]
- [[DINO-WM]]
- [[VIMA]]

## Appears in

- [[CS25 L02 - JEPA and World Models]]
