---
type: concept
aliases: [JEPA, Joint Embedding Predictive Architecture]
domains: [LLM & Deep Learning, Robotics]
tags: [concept, self-supervised, world-model, jepa, representation-learning]
updated: 2026-11-20
sources: 18
---

**JEPA (Joint Embedding Predictive Architecture)** is a self-supervised framework proposed by Yann LeCun in his 2022 paper *A Path Towards Autonomous Machine Intelligence*: $x$ and $y$ each pass through an encoder, a predictor predicts the representation of $y$ in **latent space**, and the loss is also computed in latent space — **there is no decoder and no return to pixels**.

## Why it matters

It is a clear-cut answer to the question "in which space should prediction be done". Generative architectures (VAE / MAE, and the video line of work such as Gaia / Genie / Sora / MARBLE) place the loss in pixel space and are therefore forced to predict **all** details — including those that simply cannot be predicted (leaves fluttering in the wind, subtle changes in light and shadow).

**Counterfactual**: without this switch, model capacity is spent on modeling task-irrelevant information. In autonomous driving you do **not** need to model the motion of roadside leaves, but a generative loss takes it all in, which both wastes capacity and blurs the information that really matters. When people think about "what will happen next", they do not imagine it pixel by pixel either — we can predict that "the block will probably move to the right", but we cannot predict the color value of every pixel.

The cost is just as clear: **once the anchor of pixel reconstruction is removed, [[Representation Collapse]] turns from a theoretical hazard into the primary threat** — encode all inputs into the same constant vector, and the latent-space prediction loss immediately becomes zero. Much of JEPA research is essentially exploring "how to elegantly avoid collapse while keeping the simplicity of end-to-end training". LeCun formalizes the whole framework as an **energy-based model (EBM)**: a low $E(x,y)$ means that $y$ is a plausible future of $x$ — more lenient than the likelihood view, since there is no need to normalize over all possible futures.


## Prerequisites

- [[Self-Supervised Learning]] → [[Contrastive Learning]] → [[Representation Collapse]] → (this concept)

[[Representation Collapse]] is **the one link you can least afford to skip**: all of JEPA's technical difficulty comes from it. Once the anchor of pixel reconstruction is removed, "encoding everything into the same constant vector" can drive the latent-space prediction loss to zero — V-JEPA's three-piece set of EMA + stop-gradient, DINO-WM's frozen encoder, and LeWorldModel's C-reg are all just answers to the same question. Without knowing about this threat first, all of these designs appear to have no motivation.

## Variants / Lineage

| Approach | How collapse is prevented | Cost |
|---|---|---|
| **V-JEPA** (Bardes+ 2024) | Spatiotemporal masking + EMA target encoder + stop-gradient | Three mechanisms stacked together, many hyperparameters |
| **[[V-JEPA 2]]** (Assran+ 2025) | Same as above + scaling up + action-conditioned post-training | Only after post-training does it truly satisfy the definition of a world model |
| **DINO-WM** (Zhou+ 2024) | Simply **freezes** the DINOv2 encoder | Degenerates into **supervised dynamics learning**; 196 patches make the predictor very heavy and planning very slow |
| **Causal JEPA** | Object-level masking (masks entire slots rather than random patches) | Permits confounders; the "causality" claim cannot recover the true causal graph |
| **LeWorldModel** | Throws everything away, keeping only a single C-reg regularization term | End-to-end, runs on a single GPU, **only one hyperparameter** |

LeWorldModel plans about **50×** faster, and this comes not from algorithmic tricks but from **representation width** — the predictor processes only 1 CLS vector, whereas DINO-WM has to ingest 196 patches (ViT-S, 384 dimensions each). This avoids the quadratic complexity of attention and makes online [[Model Predictive Control (MPC)]]-style planning feasible in real time.
- **Displacement-conditioned JEPA** ([[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]]): the condition adds no token and is expressed only in the positional encoding of the query tokens; the same-view branch is ordinary masked prediction, while the cross-view branch queries coordinates outside the grid.

## vs.

- **vs. generative world models**: the dividing line lies in **which space the loss is computed in**, not in the architecture. This also explains why Sora's scene fidelity, however high, does not automatically make it a good world model — fidelity buys pixels, not task-relevant state.
- **vs. [[Contrastive Learning]]**: both are routes to preventing collapse. Contrastive learning introduces negative samples and explicitly pushes up the energy of incompatible pairs (SimCLR / MoCo), at the cost of sensitivity to negative-sample design and batch size; mainstream JEPA takes the **regularization** route (BYOL / DINO / VICReg / C-reg), which needs no negative samples.
- **vs. [[World Model]]**: the definition of a world model requires **action-conditioned** $x_{t+1} = f(x_t, a_t)$; JEPA itself is only a framework for "predicting in latent space", and V-JEPA did not truly fall within the definition of a world model until its second generation added action-conditioned post-training.
- **vs. [[Transformer]] (a common misconception)**: **JEPA is a framework, not a new architecture** — both the encoder and the predictor in LeWorldModel are Transformers. So the question "is JEPA less prone to [[Hallucination]] than Transformers" is posed at the wrong level; the EBM view allows it to assess "whether a prediction is plausible", but if it learns poorly it will still make mistakes, just in a different way (a risk specific to latent-space planning is that the optimizer proposes invalid action values, e.g. suggesting $a=-2$ when actions are constrained to $[-1,1]$).
- **vs. [[Vision-Language-Action Model (VLA)]]**: a VLA learns the observation-language-action mapping but does not internalize the dynamics of "the consequences of actions"; a world model fills exactly this gap and can in turn serve as an evaluator for VLA policies.

## Related

- [[Representation Collapse]] — the price JEPA pays for latent-space prediction
- [[Contrastive Learning]] — the other route to preventing collapse
- [[Object-Centric Representation]] — the premise of Causal JEPA's object-level masking
- [[World Model]] · [[Latent Dynamics]] · [[V-JEPA 2]] · [[Representation Learning]]
- [[Model Predictive Control (MPC)]] · [[Transformer]] · [[Meta AI]]
- [[DINO-WM]]
- [[LeJEPA]]
- [[Self-Supervised Learning]]
- [[Uncertainty Quantification]]
- [[Yann LeCun]]
- [[Embedding]]
- [[Variational Autoencoder (VAE)]]

## Appears in

- [[LeWorldModel (LeWM)]] — the first end-to-end JEPA world model to replace EMA/stop-grad/frozen encoder/multi-term VICReg with a **single distributional assertion** (SIGReg); tunable loss hyperparameters go from 6 to 1, and the paper's experiments show that **adding a reconstruction loss does not improve downstream control**, which directly supports "JEPA need not reconstruct pixels"
- [[CS25 L02 - JEPA and World Models]]
- [[CS25 L01 - Transformer Landscape Overview]]
- [[Deep Dive into Yann LeCun's JEPA (Source Card)]] — in a tutorial voice, it walks through LeCun's position paper from the motivation (three shortcomings of LLMs, common sense = world model) all the way to I-/V-/MC-JEPA and V-JEPA 2; an introductory read for this line of work
- [[H-JEPA (Hierarchical JEPA)]] — pushes JEPA from "one latent space" to **a stack of them**: each level predicts in its own latent, with strides growing multiplicatively, so the principle of "discarding unpredictable low-level details" is applied once more **along the hierarchy** (higher levels discard the fast features they cannot predict over their own horizon). ⭐ Its Appendix L places a hard limit on this route: ==**no regularizer that looks only at the marginal distribution of embeddings can rule out slow-feature collapse**==, see [[Representation Collapse]].
- [[RoboJEPA (Scaling Robotic Latent World Models)]] — the first time the principle on this page gets an **extrapolable scaling law**: with the [[V-JEPA 2|V-JEPA 2.1]] representation frozen and only the predictor scaled up (22M→8B, currently the largest JEPA predictor), latent rollout error follows a second-order power law $L(C)=E+A\,C^{\alpha-\gamma\ln C}$. ⚠️ Its scope is "a dynamics model on top of a fixed representation", not joint scaling of encoder and predictor.
- [[HWM (Hierarchical Planning with Latent World Models)]] — ⭐ **the first paper along this line** in which a latent world model planner **solves non-greedy tasks on real robots**: two timescales **sharing the same latent space**, with the high level's predictions used directly as subgoals for the lower level. ==Franka pick-&-place from a single goal image goes from 0% → 70%==. It also gives a clean test for "representation vs. planning": with hand-provided intermediate subgoals, the single-level planner immediately reaches 80% ⟹ **the failure is hierarchical, not representational**.
- [[PLDM (Planning with a Latent Dynamics Model)]] — ⭐ rare **controlled-variable** evidence on this page for the claim of "not reconstructing pixels": keeping the **encoder and predictor architecture of a JEPA-style latent dynamics model completely unchanged and only replacing the VICReg objective with a reconstruction term** drops the success rate from 97.4% to **26.2%** (DreamerV3 24.0%; TD-MPC2 with rewards removed **collapses to 0.0%**, and only recovers to 35.0% after adding IDM). ⚠️ The authors themselves admit that the comparison with DreamerV3 is **flawed**, and TD-MPC2+IDM was run with only one seed. Another point: ==this paper applies the variance term of VICReg along the **time** dimension instead, to encourage the features to capture "information that changes" rather than "information that stays the same"==.
- [[Proving and Improving the PRH with JEPAs]] — gives JEPA a theoretical role from the **alignment** side: a whitened JEPA learns a spectral embedding of the positive-pair graph, so when positive pairs connect the same set of world states, separately trained JEPAs for each modality differ only by a rotation ([[Platonic Representation Hypothesis|Platonic Representation Theorem]]). It distinguishes good views (two observations of the same scene) from bad views (two corruptions of the same observation), and argues that next-token prediction has the form of a bad-view JEPA. ⚠️ The theory only covers JEPAs whose predictor is the identity map, not action-conditioned world models.
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] — using JEPA features as the policy's latent space works better than video VAE latents (the gap is largest OOD)
- [[SurgWorld - Surgical Representations Beyond Observation via Latent Prediction|SurgWorld (BUPT)]] — a V-JEPA variant for surgical video (2026-11): **OSDM** writes the normalized spatiotemporal displacement between two cropped clips into the 3D RoPE coordinates of the mask tokens, letting the predictor query positions outside the context grid; **GVS** performs relational distillation of DINOv3's patch similarity matrix. ⚠️ Called "world", but is actually representation pretraining; "future prediction" is validated only via phase classification
- [[QE Neural Networks - Week 5]] — ECE/CS 559 Fall 2026 Week 5: predictive self-supervision (SimSiam / DINO / MAE / I-JEPA)

## Next

- [[World Model]] — where the boundary lies: JEPA is only a framework for "predicting in latent space", and it does not truly fall within the definition of a world model until after action-conditioned post-training ([[V-JEPA 2]]).
- [[Embodiment Gap]] — downstream of the question "in which space should prediction be done": what the task-relevant state is, is essentially determined by the embodiment.
- [[Predictive Processing]] — the cognitive science version of the same claim, and twenty years earlier; reading them side by side shows how much of LeCun's position is new.
