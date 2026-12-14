---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Shifted Window Temporal Transformer for YOLO-Guided Phase Recognition in Laparoscopic Cholecystectomy Surgery]]"
url: https://arxiv.org/abs/2610.35005
authors: Sheekar Banerjee, Md. Shahabuddin, Md. Mahbub Hasan Akash, Nabilah, Mohammad Arafat Hussain
venue: preprint; arXiv 2610.35005v1 (19 pages, no appendix)
date: 2026-10-26
tags: [surgical-phase-recognition, surgical-tool-detection, cholec80, swin-transformer, temporal-transformer, yolo, evaluation-protocol]
updated: 2026-11-08
aliases: [Swin-TTE, Shifted Window Temporal Transformer for YOLO-Guided Phase Recognition, Swin Temporal Transformer Phase Recognition]
---
> In-depth notes: [[Notes_Shifted Window Temporal Transformer for YOLO-Guided Phase Recognition in Laparoscopic Cholecystectomy Surgery]] · PDF: [[Shifted Window Temporal Transformer for YOLO-Guided Phase Recognition in Laparoscopic Cholecystectomy Surgery.pdf]]

## TL;DR

Work on [[Surgical Phase Recognition|surgical phase recognition]] in laparoscopic cholecystectomy, a collaboration between IUBAT (Bangladesh) and Boston Children's / Harvard Medical School. Pipeline:
- Video is downsampled to 1 fps; each frame passes through Swin-T (768 dimensions), then a Temporal Transformer Encoder over a 12-frame window, with two output heads for 7 phase classes and the presence of 7 tools;
- At inference, causal majority voting with $W=10$ suppresses "phase flickering";
- A **separate** YOLOv11s draws tool bounding boxes; it is only overlaid with the phase at the display layer and provides no features to phase recognition.

Results: on [[Cholec80]] videos 61–80 (47,625 samples, pooled frame-level protocol), accuracy 92 %, macro F1 0.86, Jaccard 0.762; YOLOv11s mAP@0.5 0.863.

## Key contributions / claims

- An online phase recognition combination of **Swin backbone + short-window temporal Transformer + causal smoothing**; the authors state that combining a hierarchical spatial Transformer with a temporal Transformer is "relatively underexplored". (Note author) LoViT and Trans-SVNet already follow the same idea; the novelty lies mainly in the choice of backbone.
- The abstract claims to surpass five baselines from EndoNet to LoViT, while the body text words it as "remaining competitive".
- ⚠️ (Note author) The comparison does not hold:
  - All baseline numbers are copied from the original papers, which test on 41–80, whereas this paper tests only on 61–80;
  - This paper pools at the frame level, whereas the baseline convention is video-level averaging;
  - A single run with no variance; the margin over LoViT is only 0.5 percentage points.
- ⚠️ (Note author) There is no ablation at all (smoothing, TTE, and the multi-task heads are never separated), no FPS figure despite repeated claims of real-time, and no results for the tool presence head.
- ⚠️ (Note author) Cholec80 has no bounding boxes, and the paper does not say where the YOLO box annotations came from, how many there are, or how they were split; p.4 says YOLO was evaluated on 61–80, but p.8 calls the same 0.863 the final validation performance. The two contradict each other, and overlap with the test videos cannot be ruled out. The macro F1 of 66.85 % given in the conclusion contradicts the 0.86 in the results section.
- (Derived by the note author) Majority smoothing with $W=10$ at 1 fps introduces a display lag of about 5 s at each phase transition (4 s if ties favor the newer phase), a real cost for uses that take the phase as a conditioning signal for world models / hierarchical policies.

## Related pages

- Entities: [[Cholec80]] · [[EndoNet (Cholec80)]]
- Concepts: [[Surgical Phase Recognition]] · [[Surgical Tool Detection]] · [[Cholecystectomy]] · [[Vision Transformer (ViT)]] · [[Transformer]] · [[Surgical Data Science]] · [[Surgical Anticipation]]

## Related sources

- [[Semantic-Coupled Perception for Autonomous Laparoscope Control]]: also YOLO detection + phase recognition, but there the phase enters the laparoscope-holding control loop; the present paper stops at recognition itself.
- [[EndoNet (Cholec80)]]: the origin of Cholec80, its 7-phase annotations, and the early evaluation split (the present paper mistakenly cites the dataset as [40]).
- [[Surg-UniWorld]]: also on Cholec80, but builds a generative world model; phase labels are a candidate for its conditioning signal.
