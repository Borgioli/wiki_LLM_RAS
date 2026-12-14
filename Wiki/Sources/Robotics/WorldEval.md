---
type: source
domains: [Robotics, Surgery Robotics]
source_path: "[[Notes_WorldEval]]"
url: https://arxiv.org/abs/2505.19017
authors: Yaxuan Li, Yichen Zhu, Junjie Wen, Chaomin Shen, Yi Xu
venue: arXiv 2505.19017(Midea Group · East China Normal University)
date: 2025-05-25
tags: [world-model, policy-evaluation, video-generation, manipulation, Policy2Vec, safety]
updated: 2026-07-28
aliases: [WorldEval, Policy2Vec]
---

## TL;DR

Use a video-generation world model as a **proxy for real-robot policy evaluation**: input a policy + task description → generate a video of "what it would do" → automatically judge success or failure → rank the policies, all online. Pearson **r=0.79** with real-robot results (up to 0.958 / 0.980 on individual tasks), and **better than real-to-sim** in both correlation and MMRV. The core obstacle is "action conditioning": neither feeding in actions directly nor using high-dimensional encodings produces videos that follow the actions. The solution, **Policy2Vec**, extracts latent action embeddings directly from inside the policy network (before the action decoder). A by-product is a **safety detector**: when a policy collapses, visual artifacts appear in the generated video, so dangerous policies can be screened out before they reach the real robot.

## Key Contributions / Claims

- **Policy2Vec: the policy network itself is the action encoder**. It sidesteps the three conventional approaches of discretization / a separate encoder network / VAE. Rationale: the representation comes for free (the policy has already learned action intent from real-robot data) · no extra training needed · semantics are self-consistent with the policy. Implementation: extract latent embeddings → learnable projection layer → **add to the language embedding** before feeding into the DiT → [[LoRA]] fine-tuning of the projection layer and DiT blocks; the video backbone is **WAN 2.1**.
- **Fully automatic judging**: uses **Gemini-2.0** as the success classifier (text prompt + generated video), with zero training and no human review.
- **The policy pool covers multiple architectures** to verify generality: [[Diffusion Policy]] · [[OpenVLA]] · DexVLA · [[π₀ (pi-0)|π₀]]; data collected on the AgileX platform.
- **Safety detection**: identifies collapsed/meaningless actions (manifested as visual artifacts and unrealistic behavior) for pre-deployment screening. This is a dimension that [[Cosmos-Surg-dVRK]] does not emphasize.
- Two directly reusable conclusions: **Policy2Vec outperforms VQVAE and one-hot encoding**; **FID can serve as a lightweight metric** for quick ranking on simple tasks.

## ⭐ Architectural Divergence from [[Cosmos-Surg-dVRK]] (the most valuable part of this card)

The two are independent implementations of the same proposition; Cosmos-Surg-dVRK cites this very paper to calibrate its own positioning.

| | WorldEval | [[Cosmos-Surg-dVRK]] |
|---|---|---|
| Action conditioning | Policy2Vec (policy-internal latent embeddings) | Relative Cartesian actions, aligned with the real-robot controller API |
| **Degree of policy coupling** | **Requires access to policy internals → cannot evaluate black boxes** | **policy-agnostic** |
| Success judging | Gemini-2.0 prompting (zero training) | Frozen V-JEPA 2 + attentive probe (2,310 annotated segments) |
| Correlation with real robot | r=0.79 | r=0.756 |
| Distinctive feature | Safety/collapse detection | Quantifies that "failure data cannot be omitted" (MBE 0.140 vs 0.325) |

**This is a trade-off, not a matter of one being better**: if you can modify your own in-house policy code → Policy2Vec is less hassle and gives more accurate conditioning; if you need to evaluate third-party/frozen/multi-source policies (benchmarks, audits) → the only option is the policy-agnostic route at the action-interface level. The same applies on the judging side: **prompting a general-purpose VLM** (easy to transfer, criteria not controllable) vs. **training a lightweight probe** (requires annotation, can be calibrated and can report ICC).

## Limitations (as stated by the authors)

Action modality only (language/tactile not incorporated) · **generation artifacts are most severe when evaluating poor policies** (precisely the range where discrimination is most needed) · depends on pretrained generative models, with limited OOD adaptation · latent actions are not fully captured.

> ⚠️ This and the positive bias in [[Cosmos-Surg-dVRK]] (policies tending to perform better in simulation) point to **the same class of systematic risk**: learned evaluators are least reliable in the range where "policy performance is poor". When designing an evaluator, the low-score range must be specifically validated.

## Involves

- Entities: [[Midea Group]] · [[East China Normal University]] · [[Gemini]] · [[Diffusion Policy]] · [[OpenVLA]] · [[π₀ (pi-0)]]
- Concepts: [[World Model]] · [[Policy Evaluation]] · [[Action Tokenization]] · [[Latent Video Diffusion]] · [[LoRA]] · [[Sim-to-Real Transfer]] · [[Vision-Language-Action Model (VLA)]]
- [[SimplerEnv]]

## Related sources

- [[Cosmos-Surg-dVRK]] — direct comparison, see the table above
- [[Cosmos-H-Dreams]] — likewise pushes world models toward an interactive closed loop, but via distillation + streaming inference
- [[DreamGen - Video World Models for Robot Learning]] — another use of video world models (synthetic data engine)
- [[Notes - Predictive Latent World Models]] — the main PLWM thread

> For details, see the original: Robotics/Notes/Notes_WorldEval.md
- [[Rollback - Experience Backtracking in World Models|Rollback]] — going a step further, from "evaluating policies with a world model" to "backtracking search within a world model to revise policies"
