---
type: entity
category: system
aliases:
  - V-JEPA 2
  - V-JEPA2
domains:
  - Robotics
  - Projects
tags: []
updated: 2026-11-20
sources: 18
---

A JEPA-style video [[World Model]] released by Meta. It undergoes large-scale self-supervised pretraining on VideoMix22M (22 million video clips) and learns the dynamics of the physical world by predicting future video representations in latent space rather than generating pixels.

## Key facts

- **Full name**: Video Joint Embedding Predictive Architecture 2; released by Meta FAIR, 2024–2025.
- **Core idea (JEPA)**: predict the representations of target regions/future frames in **latent embedding space** instead of reconstructing raw pixels — this avoids wasting compute on texture details and focuses on semantic dynamics.
- **Training data**: VideoMix22M, about 22 million mixed video clips covering human activities, natural scenes and robot manipulation.
- **Model scale**: the encoder comes in three sizes, ViT-L (300M), ViT-H (600M) and ViT-g (about 1B), with **ViT-g/16** as the flagship; there is also a 384-resolution version, ViT-g384. The tubelet is 2×16×16. The largest V-JEPA 1 model was ViT-H (600M), so the scale was expanded from 300M to over 1B. The predictor of the action-conditioned version, V-JEPA 2-AC, is a block-causal transformer of about 300M.
  > ✅ Verified (2026-09-22, against §2 of the paper arXiv 2506.09985 and the model table in its appendix): the earlier statement "ViT-H/14, about 630M" was wrong; the patch size should be /16, and the largest model should be ViT-g (about 1B). The account in [[Deep Dive into Yann LeCun's JEPA (Source Card)]] is correct.
- **Downstream tasks**: the encoder is frozen and a 4-layer **attentive probe** (not a linear probe) is trained on top of it. Results: SSv2 top-1 77.3; Epic-Kitchens-100 action anticipation recall@5 39.7 (a 44% improvement over the previous best); after alignment with an 8B LLM, it reaches SOTA for its class on video question answering benchmarks such as MVP / PerceptionTest / TempCompass; V-JEPA 2-AC, post-trained on only 62 hours of unlabeled Droid data, can plan grasping and pick-and-place for a Franka arm toward given subgoals, zero-shot in new environments.
- **Compared with [[Dreamer]]**: Dreamer generates latent frames for RL rollouts; V-JEPA 2's pretrained features are mainly used for perception/planning and do not directly generate video frames.
- **Compared with [[Genie]]**: Genie has an [[Inverse Dynamics Model (IDM)]] that supports controllable generation; V-JEPA 2 is purely predictive representation learning and has no direct interactive control.
- The latest implementation of **Yann LeCun**'s JEPA vision, which holds that a world model should not generate pixels but should predict in feature space.

## Related

- [[World Model]] — V-JEPA 2 is an implementation of the JEPA route to video world models
- [[Representation Learning]] — V-JEPA 2 is essentially pure predictive representation learning (prediction in feature space, no pixel reconstruction)
- [[Dreamer]] — comparison: Dreamer generates latent frames, V-JEPA predicts embeddings
- [[Genie]] — comparison: Genie emphasizes controllable interactive generation, V-JEPA emphasizes perception pretraining
- [[Latent Video Diffusion]] — another direction in video latent-space modeling
- [[Transformer]] — ViT backbone
- [[Embodied Intelligence]] — an important application direction for V-JEPA 2
- [[Robot Manipulation]] — one of the downstream evaluation settings
- [[JEPA (Joint Embedding Predictive Architecture)]]
- [[Object-Centric Representation]]
- [[Representation Collapse]]
- [[DINO-WM]]
- [[LeJEPA]]
- [[Self-Supervised Learning]]
- [[Yann LeCun]]

## Appears in

- [[Comprehensive Survey of World Models for Embodied AI]]
- [[Deep Dive into Yann LeCun's JEPA (Source Card)]] — scale comparison with V-JEPA 1 (ViT-H 600M → ViT-g ~1B; VideoMix2M → 22M), and post-training that applies the LLM recipe (progressive-resolution, attentive probe, video question answering, action conditioning)
- [[RoboJEPA (Scaling Robotic Latent World Models)]] — ⭐ **the most important entry to record on this page**: what RoboJEPA freezes is **V-JEPA 2.1-G**, and Appendix K documents why it is not V-JEPA 2 — ==the project initially scaled up the predictor on V-JEPA 2, and "beyond a certain model size the predictor often collapsed, and increasing the dataset often made training unstable or even divergent"==; only after switching to 2.1 did it scale predictably. The authors' explanation is counterintuitive: the two are on par on **global** tasks such as classification/action recognition, and ==V-JEPA 2.1 even reports a **lower** score on the IntPhys2 **intuitive physics** benchmark==, but it is substantially better on **dense** tasks (semantic segmentation, depth estimation), so they hypothesize that **"for scaling robot world models, dense feature quality matters more than physical understanding scores"**. ⚠️ This is a hypothesis explicitly stated as such in the paper; no controlled experiment was done. In addition, RoboJEPA's predictor is an enlarged version of V-JEPA 2-AC, and Table 4 gives an item-by-item diff (RMSNorm / QK-norm / 4D RoPE / GQA / per-embodiment conditioning; action hours increased from about 26 to 6,692, ==**more than 250×**==).
- [[H-JEPA (Hierarchical JEPA)]] — uses V-JEPA 2-AC as the **reference baseline for the frozen-encoder route** (Fig 9c, alongside JEPA-WM): in offline planning on DROID, ==these frozen-encoder baselines require orders of magnitude more compute yet obtain lower Fréchet fidelity==. This delimits the selling point and the cost of the end-to-end small-model route.
- [[HWM (Hierarchical Planning with Latent World Models)]] — **VJEPA2-AC is both the low-level world model in this paper's real-robot experiments and the only single-level control**, and the paper ==**trains the low-level model with the same architecture and training data**, so the 0% → 70% comparison cleanly isolates "hierarchical planning" alone==. ⭐ More important is its characterization of the capability boundary of V-JEPA 2-AC: the model already has strong zero-shot generalization on **simple greedy** tasks (grasping, reaching), but **fails completely (0%)** on pick-&-place; yet once it is given a hand-supplied subgoal image of the grasp point, it immediately reaches **80%** ⟹ ==**the representation is sufficient; what is missing is hierarchical decomposition**==. This pinpoints V-JEPA 2-AC's weakness more precisely than any benchmark score.
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] — freezes V-JEPA 2.1 ViT-L (+ encoder LoRA) as the policy's visual feature space
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] — backbone and ablation starting point: **V-JEPA 2 retrained** on 348 h of public surgical video reaches Acc 85.98 on Cholec80, already surpassing all external baselines in Table II of the paper; adding OSDM + GVS gives a further +3.44. The matched V-JEPA 2 baseline collapses when classifying phase from predicted representations with completely non-overlapping context and target (PMLR50 16.45%)
