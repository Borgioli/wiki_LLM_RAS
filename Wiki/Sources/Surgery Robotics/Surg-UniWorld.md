---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Surg-UniWorld - A Unified Surgical World Model with Multimodal Control Experts]]"
url: https://arxiv.org/abs/2608.06770
authors: Rulin Zhou, Wanhao Liu, Guoheng Ma, Liangjin Shao, Qiujie Song, Yidu Wang, Guankun Wang, Tong Chen, Long Bai, Luping Zhou, Hongliang Ren
venue: arXiv preprint 2608.06770v1 (10 pages)
date: 2026-08-07
tags: [surgical-world-model, controllable-video-generation, wan, multimodal-control, cholec80, cuhk]
updated: 2026-11-08
aliases: [Surg-UniWorld, Cholec80-SurgWAM]
---
> In-depth note: [[Notes_Surg-UniWorld - A Unified Surgical World Model with Multimodal Control Experts]] · PDF: [[Surg-UniWorld - A Unified Surgical World Model with Multimodal Control Experts.pdf]]

## TL;DR

A controllable surgical video generation work from CUHK (Hongliang Ren's group) and the University of Sydney. The backbone is a frozen [[Wan]]2.2 (the paper only says pretrained Wan2.2; L=30 implies it is the 5B version, note author). A VACE-style side branch is attached to it, injecting control signals into 8 of the 30 DiT blocks. The components are as follows:
- **Hierarchical surgical anchor**: the first-frame appearance, plus three layers of semantic masks for instruments, foreground, and background.
- **Anchor-relative modality experts**: they separately interpret three controls, namely edge, depth, and optical flow, each understood relative to the anchor.
- **Multimodal control expert**: combines the three modalities in stages while preserving their respective contributions, and uses a second-order interaction penalty to push the output toward additivity.

The authors also release the [[Cholec80]]-SurgWAM benchmark, whose test set consists of 897 clips from video71–80. With all three modalities enabled: PSNR 21.25, FVD 93.0, FID 7.36, all better than the controllable video generation and surgical world model baselines.

## Key contributions / claims

- A unified multimodal control paradigm, claimed to mitigate the anatomical deformation, instrument appearance drift, and temporal inconsistency caused by directly fusing heterogeneous conditions.
- ⚠️ (note author) All control signals are taken from **the very real video** that is to be generated: masks, HED edges, DA3 depth, WAFT optical flow. The paper does not test edited or predicted control signals. It is therefore closer to "structure-guided re-rendering" than to an action-driven [[World Model|world model]].
- ⚠️ (note author) Only the Mask setting has the same amount of information as the baselines; moreover, the Mask setting bypasses the VACE encoder entirely and goes only through the anchor path. Among the three Mask baselines:
  - FVD is in the middle: it beats Cosmos-H-Transfer (344.8) and ControlNet-Wan2.2 (349.3), but loses to VACE (271.0 vs 104.5, about 2.6 times);
  - The control adherence metrics are on the weak side: Edge F1 and optical flow error are the worst among the four Mask rows, and depth is slightly better than Cosmos-H-Transfer; on all three it loses to ControlNet-Mask.

  In the other comparisons, this paper always receives more mask information than the baselines, so the across-the-board lead in Fig. 7 is not a like-for-like comparison either.
- ⚠️ (note author) Other issues:
  - Fig. 7 contains duplicated values, and the original figure itself is like this;
  - Only a single run, with no variance;
  - Several key quantities are undefined, including Marginal Contribution Drift, η, η_m, ε.

## Involved

- Entities: [[Wan]] · [[Cholec80]] · [[Depth Anything 3 (DA3)]] · [[Segment Anything (SAM)]]
- Concepts: [[World Model]] · [[Latent Video Diffusion]] · [[Diffusion Transformer (DiT)]] · [[World Action Model (WAM)]] · [[Cholecystectomy]]

## Related sources

- [[UniAction - Unified Action Conditioning for World Models|UniAction]]: also performs unified conditioning based on Wan2.2, but the condition is action rather than visual structure, so the two can be compared directly.
- [[SurgCast]] · [[Cosmos-H-Surgical]] · [[Surgical Vision World Model (SurgWM)]]: other conditioning approaches for surgical video world models.
- [[SurgVeo (How Far Are Surgeons from Surgical World Models)]] · [[Autonomous Robotic Surgery, Surgical Video and World Models (Review)]]: an evaluation and a review discussing that "realistic video does not equal causal correctness".
