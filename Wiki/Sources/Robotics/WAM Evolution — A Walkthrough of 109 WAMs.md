---
type: source
aliases:
  - WAM Evolution Threads
  - WAM Complete Guide
  - A Walkthrough of 109 World Action Models
  - WAM Census
  - WAM Census — 109 World Action Models
domains:
  - Robotics
source_path: "[[Notes_WAM Evolution Threads]]"
authors: Compiled from Qiuhong Shen et al. (survey §3 / §5 / §7)
venue: Derived artifact (based on the main-text narrative of arXiv 2606.20781)
date: 2026-06-27
tags:
  - evolution
  - narrative
  - reading-list
  - world-action-model
  - taxonomy
updated: 2026-10-16
census_count: 109
---

## TL;DR

This upgrades the **109 [[World Action Model (WAM)]]s** surveyed in [[World Action Models - A Survey]] from a taxonomy lookup table into **narrative technical evolution threads**: what each paper did → what progress it made and why → what problem it solved → who carried it forward. It covers all 109 papers (21 milestones 🏛 are written up in depth with five elements; the rest serve as nodes along the chains). It offers **five ways to string them together**: **Thread A**, a longitudinal view of the three design philosophies (main thread, in depth: A1 Render-and-Decode, rendering to pixels, 58 papers → A2 Latent-Only, stopping at the latent, 38 papers → A3 Video-Generation-Free, no video backbone, 13 papers, i.e. the "Dream Less, Act More" main axis) / **Thread B**, a four-axis dissection `(Φ, F, B, D)` (Predictive Substrate / Action Coupling / Backbone / Deployment Regime, looking up members by component) / **Thread C**, a cross-cutting view of technical pain points (interactivity / latency / future leakage / long-horizon drift / physical infeasibility / generalization + the seven challenges of §7) / **Thread D**, the chronological main timeline / **Thread E**, lineage families; **the appendix at the end = a quick-reference table of the four axes `(Φ,F,B,D)` for all 109 papers** (the original census has been merged into this document, so the census and the evolution threads are the same file). The content is drawn from survey §3 (paper-by-paper commentary under the three philosophies) + §4 (four-axis classification) + §5 (mechanisms of the five properties) + §7 (open challenges) + Tables 1–2 (census).

## Key Contributions / Claims

- **The same set of papers, five perspectives**: philosophy (how far generation goes) / four-axis dissection `(Φ,F,B,D)` (lookup by component) / pain-point (what problem is solved) / chronology (paradigm shifts) / lineage (backbone ancestry) complement one another, reflecting the survey's judgment that "WAM is a coupled design space".
- **Milestone chain**: UniPi→VLP/AVDC→GR-1→PAD→WorldVLA (causal mask)→UWM→VPP/Genie Envisioner→CosmosPolicy→DreamZero (14B brought into a 7Hz closed loop)→FLARE/DUST/PointWorld (Video-Gen-Free), which thoroughly explains the Dream-Less-Act-More main axis of "pixels → latent → no video backbone".
- **Pain point × mechanism comparison**: causality to prevent leakage (the causal mask of WorldVLA/PhysGen), persistence to prevent drift (DreamZero observation replacement / DexWM bounded memory), the abstraction ladder of physical plausibility (RGB→flow→mask→feature).

## Related

- Concepts: [[World Action Model (WAM)]] (this table is a narrative treatment of its 109 instances) · [[World Model]] · [[Vision-Language-Action Model (VLA)]] · [[Inference Efficiency]] · [[Latent Video Diffusion]] · [[Latent Action Model]] · [[Inverse Dynamics Model (IDM)]] · [[Action Chunking]]
- Entities/Methods: [[Cosmos-Policy]] · [[Geometric Action Model (GAM)]] · [[V-JEPA 2]]

## Related sources

- [[World Action Models - A Survey]] (parent survey: framework/definition/five properties/seven challenges)
- [[Geometric Action Model (GAM)]] (the instance to which the CosmosPolicy baseline mentioned in Thread A2 belongs)
- [[VPP2]] — the new landing point of the Latent-Only branch in 2026-10 (a sequel to VPP v1, but by a different author group); four axes approximately `(Φ=pixel-grounded latent, F=post-prediction via MoT, B=iterative-denoising→single-step, D=chunked ~4.5 Hz)`

> For the full text (four-thread narrative + 109-paper quick-reference appendix), see `source_path`. This card only provides synthesis and pointers.
> **Note**: The formerly standalone note `Notes_WAM Census — 109 World Action Models` has been merged into the appendix at the end of this document and deleted; its old links still resolve here through this card's `aliases`.
