---
type: source
domains: [Robotics]
source_path: "[[Notes_UniAction - Unified Action Conditioning for World Models]]"
url: https://arxiv.org/abs/2610.32977
authors: Bowen Xue, Zizhang Li, Hong-Xing Yu, Jiajun Wu
venue: preprint; arXiv 2610.32977v1 (22 pages, including appendix)
date: 2026-10-23
tags: [world-model, action-conditioning, video-diffusion, rope, attention, wan, stanford]
updated: 2026-11-08
aliases: [UniAction]
---
> In-depth notes: [[Notes_UniAction - Unified Action Conditioning for World Models]] · PDF: [[UniAction - Unified Action Conditioning for World Models.pdf]]

## TL;DR

Work from Stanford (Jiajun Wu's group): a single unified action-conditioning scheme drives one video [[World Model|world model]], covering four classes of action: force, camera control, hand pose and robot pose.

- **Action representation**: every action is written as a sparse set of "action elements". Each element has a discrete semantic ID (looked up in a shared codebook to obtain a token) and a continuous (t, y, x) coordinate.
- **How the coordinates are used**: they are mapped directly into the native 3D [[RoPE (Rotary Position Embedding)|RoPE]] of the [[Wan]]2.2 backbone. Action tokens are concatenated after the video tokens and go through the backbone's own self-attention.
- **cardinality-calibrated attention**: $\log(N_\text{ref}/N)$ is added to the action logits to remove the bias whereby "the more action tokens there are, the more attention they receive".

Results:
- Training only the action-related [[LoRA]] (404 million trainable parameters) on Wan2.2-I2V-A14B, the action-following scores on all four action classes exceed those of both VACE-style and Cross-Attn-style conditioning;
- A single jointly trained model outperforms, on all four action classes, the single-action specialist models trained with the same data and compute.

## Key contributions / claims

- **Unified action interface**: semantics (what) and spatiotemporal coordinates (where and when) are represented separately. The coordinates borrow the backbone's positional space, so no additional action encoder is learned.
- Ablations:
  - Replacing the shared RoPE with sinusoidal or learnable absolute positional encodings, or with cross-attention, makes the scores for the hand and robot classes collapse to 0.05–0.08;
  - Removing the cardinality calibration causes a marked drop on the force and camera classes.
- **Joint training beats separate training**: force +40.4 %, camera +22.9 %, hand +11.3 %, robot +3.3 % (relative values).
- ⚠️ (Note author) The joint model's advantage is not fully controlled:
  - The specialist and joint models use the same amount of data and total compute, but the shared LoRA receives about 4 times as many optimization steps, so the specialist models may simply be undertrained;
  - The force metric evaluates direction only: a random direction scores about 0.32, and ignoring the action entirely while moving along the original direction scores about 0.49, so VACE's 0.60 is only slightly higher than "ignoring the action";
  - The evaluation has only 107 source samples and 410 counterfactual conditions, and no variance is reported.
  - The camera-class scores all fall within 0.497–0.637, close to chance level; there is no VACE specialist-model comparison, so the benefit of joint training is verified only on UniAction; and the paper does not explain how gripper opening and closing is represented as elements.

## Related entities and concepts

- Entities: [[Stanford University]] · [[Wan]] · [[DROID]]
- Concepts: [[World Model]] · [[RoPE (Rotary Position Embedding)]] · [[Diffusion Transformer (DiT)]] · [[Latent Video Diffusion]] · [[LoRA]] · [[Camera-Frame Action Representation]]

## Related sources

- [[CW-WAM]]: also based on Wan2.2. CW-WAM treats force as an output stream of the model, whereas this paper treats force as an input condition.
- [[SurgCast]]: the approach in the surgical domain is to first predict a skeleton, rasterize it and then inject it into the generator; this paper uses keypoints directly as tokens, with the coordinates entering RoPE.
- [[Cosmos-H-Surgical]]: an alternative approach that feeds action vectors directly to the video model.
- [[Rollback - Experience Backtracking in World Models|Rollback]]: concurrent work that studies the usage side of world models.
- [[Surg-UniWorld]] — unified conditioning that also uses Wan2.2, but the conditions are edges / depth / optical flow / masks extracted from GT video
