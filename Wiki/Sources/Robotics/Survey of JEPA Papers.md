---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/JEPA/JEPA-Survey]]"
authors:
venue:
date:
tags: [JEPA, world-model, self-supervised-learning, survey, representation-learning]
updated: 2026-10-08
---

## TL;DR

A self-authored survey of the JEPA series built within the vault (frozen version), covering 72 verified papers (companion PDFs numbered 00–71 in the same directory). The main argument: JEPA's contribution is not a particular network architecture but a principle — **predict in an abstract representation space rather than reconstruct the input space** — thereby actively discarding unpredictable low-level detail, so that the latent satisfies both predictability and task relevance and can be used directly by a planner / actor. The text is organized around 8 research questions (RQ1 collapse prevention → RQ8 relationship to generative/language models), and provides a 5-axis taxonomy and a 2022–2026 evolution timeline.

## Key Contributions / Claims

- **Four components of the architecture definition**: context encoder, EMA target encoder, predictor (the conditioning variable $z$ can be a positional encoding / mask token / action / text), and latent loss + target-side stop-gradient; a four-quadrant scheme also distinguishes JEPA from generative (MAE, AR LLM, diffusion), contrastive (SimCLR / MoCo / [[CLIP]]) and non-contrastive self-distillation (BYOL / DINO / VICReg) methods — JEPA = predictive + asymmetric.
- **RQ1 collapse prevention is the main thread of the whole survey, with a clear evolution**: empirical tricks (EMA + stop-grad in I-JEPA / V-JEPA) → explicit variance-covariance regularization (C-JEPA, which also points out that EMA by itself is **not sufficient** to prevent collapse) → provable distribution matching (LeJEPA's SIGReg constrains embeddings to an isotropic Gaussian, with a single hyperparameter and linear complexity, and can remove EMA / stop-grad / scheduler entirely) → intrinsic regularization from the variational ELBO (Var-JEPA).
- **Explicitly names the more insidious soft collapse**: the embedding does not degenerate to a constant, yet encodes only a few slow variables and loses the fast variables the task needs; this agrees with the theoretical diagnosis of Slow-Features(01) — JEPA can ignore **random** noise (a strength) but will wrongly capture **fixed/slowly varying** distractors (a weakness).
- **Masking is inductive bias**: I-JEPA's multiple large target blocks, V-JEPA's spatiotemporal tubes, audio time-frequency curricula, graph subgraphs, point-cloud geometric neighborhoods, tabular feature-subsets. Targets that are too low-level → textures are learned; masks that are too easy → shortcuts are taken; too hard → degeneration to the average. To date there is **no universal target/mask design principle**.
- **Two hard numbers from the world-model line**: [[V-JEPA 2]] is first pretrained action-free on >1 million hours of video, then post-trained on a small amount of robot trajectories to produce the action-conditioned V-JEPA 2-AC, which performs zero-shot image-goal planning on a [[Franka Panda]] (MPC in latent space); V-JEPA 2.1 uses a dense predictive loss + deep self-supervision + a multimodal tokenizer, raising grasping success rate by about 20 points over V-JEPA 2.
- **Fragmented evaluation is a structural problem**: there is no pixel reconstruction to inspect by eye, so quality can only be measured indirectly via downstream probes; image linear probes, EHR AUROC and robot success rates cannot be compared with one another. The survey therefore recommends a set of general collapse diagnostics (embedding variance, rank, covariance spectrum, nearest-neighbor diversity, uniformity / alignment).
- **The cross-modal inventory** covers video, audio/waveforms, point clouds, graphs, time series/tabular data, skeletons, language (LLM-JEPA / VL-JEPA / Semantic Tube Prediction, which claims a 16× improvement in LLM data efficiency) and scientific domains (fMRI, DNA, ECG, gravitational lensing, colliders, ultrasound, crystals, PDEs, aerodynamic fields); it also stresses that in scientific domains conservation laws and symmetries must be written into the model, and vision JEPA cannot be transplanted directly.
- **Open problems**: the H-JEPA hierarchical prediction in LeCun's blueprint has so far largely remained at the conceptual stage; latent geometry (Euclidean / hyperbolic / Gaussian / sparse non-negative / manifold geodesics) lacks a unified theory; action-conditioned prediction requires causation rather than correlation.

## Involves

- Entities: [[V-JEPA 2]] · [[Meta AI]] · [[Franka Panda]] · [[CLIP]] · [[Vision Transformer (ViT)|ViT]]
- Concepts: [[JEPA (Joint Embedding Predictive Architecture)|JEPA]] · [[World Model]] · [[Representation Collapse]] · [[Representation Learning]] · [[Contrastive Learning]] · [[Latent Dynamics]] · [[Flow Matching]] · [[Model Predictive Control (MPC)|MPC]]
- [[LeJEPA]]
- [[Self-Supervised Learning]]
- [[Yann LeCun]]

## Related sources
- [[H-JEPA (Hierarchical JEPA)]] — ⚠️ **Beyond this survey's frozen corpus** (numbered 00–71, up to 2026-05, hence it has no corpus number). It is the follow-up to No. **42** [[LeWorldModel (LeWM)|LeWM]] in the **depth** direction, and its Appendix L substantively amends this survey's RQ1 section on "regularization-based collapse prevention": ==no regularizer that looks only at the marginal distribution of embeddings (including SIGReg) can rule out slow-feature collapse==
- [[HWM (Hierarchical Planning with Latent World Models)]] — ⚠️ **A substantive gap in this survey, not something out of scope**: the survey claims to cover work "up to 2026-05" and does include 2604 papers (No. **65**, PI-JEPA = 2604.01349), whereas HWM's **v1 is dated 2026-04-03**, which falls within the cutoff but was not included. It is precisely the paper most deserving of inclusion on the RQ5 "dynamics/action-conditioned prediction" line — ==the first work to use a latent world-model planner to solve **non-greedy** tasks on **real hardware** (Franka pick-&-place 70% vs 0% for single-level)==
- [[PLDM (Planning with a Latent Dynamics Model)]] — ⚠️ **The second, and more obvious, gap in this survey**: the survey covers work "up to 2026-05", while this paper's **v1 is dated 2025-02-20** (more than a year earlier), ==and the survey **already includes No. 01 by the same group of authors** (*JEPAs Focus on Slow Features*, Sobal et al.)==. It is the common comparison baseline for the three papers [[LeWorldModel (LeWM)|LeWM]] / [[HWM (Hierarchical Planning with Latent World Models)|HWM]] / [[H-JEPA (Hierarchical JEPA)|H-JEPA]]. ==Both omissions (this paper + HWM) fall on the "action-conditioned prediction / planning" branch, suggesting that the survey's coverage of this branch is thinner than it claims==
- [[RoboJEPA (Scaling Robotic Latent World Models)]] — ⚠️ **Beyond this survey's frozen corpus**. It is the follow-up to No. **05** [[V-JEPA 2]] in the **scaling** direction, and it supplies the answer to a piece missing from this survey: ==the quality of the JEPA predictor follows an extrapolatable second-order power law in training compute==, with 8B being the largest JEPA predictor to date

- [[LeWorldModel (LeWM)]] — a single-paper deep-reading card for No. **42** in the corpus; in the survey it occupies only two rows, "dynamics/action-conditioned prediction" and "regularization-based collapse prevention", while the card adds the SIGReg mechanism, the source of the 48× speedup, and a tension in attribution between the main text and the appendix
- [[CS25 L02 - JEPA and World Models]] (a lecture version of the same line of argument)
- [[Notes - Predictive Latent World Models]] · [[Comprehensive Survey of World Models for Embodied AI]] · [[World Action Models - A Survey]]
- [[World Models (Ha & Schmidhuber)]] (the contrasting side: generative world models)

> For details see the original: `source_path` (includes the list of 72 papers and the per-RQ tables of approaches).
