---
type: source
domains: [Robotics]
source_path: "[[Robotics/Notes/Graph_Unified_Manipulation_Survey]]"
authors:
venue:
date:
tags: [survey, manipulation, VLA, graph, lineage]
updated: 2026-08-03
---

## TL;DR

The companion **paper lineage graph** for [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]] (arXiv 2510.10903): it condenses the survey's ~1200 citations into ~75 of the most influential named method nodes, with directed edges encoding the lineage relations explicitly stated in the survey text (extends / builds on / distills-from), and node colors corresponding to the survey's taxonomy sections. The deliverables are four renderable files (Mermaid / Graphviz DOT / clickable SVG / PNG); clicking any node goes straight to Google Scholar, and papers that already have a PDF in the vault also get direct links through a lookup table. It answers "who came from whom, and who is a hub", not "what each paper says".

## Key contributions / claims

- **Five graphs for layered viewing**: master lineage (all 75 nodes, clustered by §5 planners / §6.1 RL / §6.4.2 ACT / §6.4.3 diffusion / §6.4.4 flow / §6.2.2 VLA / §6.3 representations / §7.1 data), a streamlined power-path backbone, the evolution of the Diffusion-Policy subfamily, and the generational division of VLAs.
- **Quantifying influence by fan-out**: [[Diffusion Policy]] has 19 direct child nodes and is the single most influential low-level method; [[ACT (Action Chunking with Transformers)|ACT]] has 9 (three branches: bimanual / tactile / RL action-chunking); [[MimicGen]] is the root of synthetic data augmentation (DexMimicGen, DemoGen, InterVenGen).
- **VLA main spine**: [[RT-1]] → [[RT-2]] → [[OpenVLA]] → [[π₀ (pi-0)|π0]] → π0.5; [[SayCan]] / Inner Monologue / VoxPoser form the high-level planner lineage.
- **Dashed edges specifically record "non-lineage but real" cross-category influences**: VC-1 → OpenVLA (visual encoder), Theia → OpenVLA (multi-foundation-model distillation), [[UMI]] → Diffusion Policy (real-robot teleoperation data), VoxPoser → DP3 (3D value map), MimicGen → ALOHA Unleashed (synthetic data), HIL-SERL → OpenVLA (online correction).
- **Five generations of VLAs**: Gen1 end-to-end Transformer (RT-1 / VIMA / HULC) → Gen2 VLM backbone (RT-2 / OpenVLA / RoboFlamingo) → Gen3 flow / diffusion action heads (π0 / DexVLA / Diffusion-VLA) → Gen4 latent · hierarchical · dual-system (UniVLA / QueST / RT-H / HiRT) → Gen5 3D-aware (SpatialVLA / GeoVLA / BridgeVLA / VoxAct-B); OpenVLA additionally has two side branches: RL post-training (SimpleVLA-RL, RIPT-VLA) and efficiency (TinyVLA, SmolVLA, BitVLA).
- **Local PDF lookup table** (17 entries) that connects the graph back to the vault: Octo, OpenVLA-OFT, π0 / π0.5, UniVLA, FLOWER, DexMimicGen, DreamGen, FLARE, Real-Time Chunking, DexUMI, VPP, [[Open X-Embodiment]], DROID, etc.

## Coverage

- Entities: [[RT-1]] · [[RT-2]] · [[OpenVLA]] · [[π₀ (pi-0)|π0]] · [[MimicGen]] · [[SayCan]] · [[UMI]] · [[Open X-Embodiment]]
- Concepts: [[Robot Manipulation]] · [[Vision-Language-Action Model (VLA)|VLA]] · [[Diffusion Policy]] · [[ACT (Action Chunking with Transformers)|ACT]] · [[Action Chunking]] · [[Flow Matching]] · [[Imitation Learning]] · [[Latent Action Model]]
- [[DROID]]
- [[DexMimicGen]]
- [[Dual-System Architecture (System 1 - System 2)]]
- [[RL Post-Training (for VLA)]]
- [[Real-Time Chunking (RTC)]]
- [[VIMA]]

## Related sources

- Parent source: [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]] (this graph is its companion map)
- [[VLA Model Survey - An Action Tokenization Perspective]] (another coordinate system for the same set of VLAs: sliced by action token type)
- [[Topic-by-Topic Survey Suite]] · [[World Action Models - A Survey]]

> For details, see the original: `source_path` (including the companion `.mmd` / `.dot` / `.svg` / `.png` files).
