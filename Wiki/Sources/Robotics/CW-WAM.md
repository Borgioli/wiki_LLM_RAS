---
type: source
domains: [Robotics]
source_path: "[[Notes_CW-WAM]]"
authors: Houzhu Ding, Xinda Qi, Luqi Wang, Ming Yang (Ant Group)
venue: preprint 2610.30117v1 (cs.RO, IEEE two-column, 7 pages of main text + references, 30 refs; no code, only the project page cw-wam-project.github.io)
date: 2026-10-21
tags: [world-action-model, force-torque-sensing, contact-rich-manipulation, admittance-control, hybrid-motion-force-control, slow-fast-control, flow-matching, dreamzero, franka]
updated: 2026-10-25
aliases: [CW-WAM, Contact-Wrench World Action Model]
---

## TL;DR

A [[World Action Model (WAM)|WAM]] that makes the **wrist six-axis force/torque (wrench)** a third output stream alongside video and action. The backbone is DreamZero-style joint video–action diffusion ([[Wan|Wan2.2-TI2V-5B]], [[Flow Matching]]); what is new is an **interaction module** inspired by hybrid motion–force control: on the input side, past motion commands are encoded **in pairs** with the high-frequency wrench from the same interval, plus a 10 s long-horizon wrench memory (LTM); on the output side, action / wrench are **split into separate streams** with **pair-causal attention** ($W_i$ sees $A_i$, but not the reverse). Inference takes 4 Euler steps to produce 24 motion–wrench pairs covering 1.6 s, **without decoding video**; the predicted wrench serves as the force reference for a **20 Hz admittance outer loop**, which fills the gap between slow queries issued once every 0.5–0.6 s, with 1 kHz joint impedance underneath. ==The thing most worth remembering is the counterexample: naively concatenating wrench into the action vector (WAM + Wrench) makes square-peg position tracking **degrade from 6.53 mm to 12.49 mm** — the gain comes from connecting it in a structured way, not from "adding force"==.

## Key Contributions / Claims

- ⭐ **Real robot ([[Franka Panda|Franka]], 450 demonstrations, within the demonstration distribution)**: square-peg insertion 5/20 → 14/20, adapter 8/20 → 19/20; the main gain from the interaction module is at **release** (still in place after letting go) — the pure WAM scores 0/20 on release in both insertion tasks, i.e. the vision-only policy lets go where it "looks like it has arrived".
- ⭐ **Force history first of all improves motion prediction**: under the same loss normalization, open-loop position error goes 25.50 → 19.92 mm (≈−22%), while force error drops only ≈6%; the note author's reading: wrench history is a better **contact-state estimation signal**.
- **Pair-causal** ablated on its own is worth ≈3 mm of open-loop contact position error (95% CI [2.05, 3.89]), with force almost unchanged — the directional prior is protecting the action stream.
- **Learn the reference, not the feedback law**: predicted wrench + hand-tuned admittance brings the square-peg force-reference RMSE from 4.84 → 2.75 N and board wiping from 1.99 → 1.34 N, with success rates unchanged and no need for a FAWAM-style residual corrector. The wrench reference is **indexed by spatial progress rather than time** (when the peg jams, it does not press harder and harder).
- Spring scale task (30 g vs 830 g with identical appearance): WAM does not distinguish the loads at all, while CW-WAM differs from the demonstrations by 2.7 / 10.9 mm.
- ⚠️ **Scope of the numbers and counter-evidence**: the selection matrix $S$ and all admittance gains are **hand-tuned** (admitted by the authors) ⟹ the model learns the magnitude and time profile of force, while "in which direction to listen to force" remains a human-written prior; LTM is **mixed** in open loop (position slightly worse), and the square-peg force-reference RMSE actually rises 4.09 → 4.84 N (not mentioned in the paper); the contributions of "paired history" and the "split head" are not disentangled; on the spring scale, w/o LTM is also "similar", so LTM is not shown to be necessary; single seed, real robot with 20 trials per cell and no CI; all baselines are the authors' own ablations, with no head-to-head comparison against FAWAM / Facet-0; the force fluctuation numbers in Fig. 7 and Fig. 4 are measured on different bases, so cite the source when quoting them.

## Related

- Entities: [[Wan]] · [[Franka Panda]] · [[Cosmos-Policy]] (comparison in the same directory)
- Concepts: [[World Action Model (WAM)]] · [[Force Control]] (admittance / impedance / hybrid motion–force) · [[Tactile Sensing]] (side branch: this paper uses wrist F/T rather than tactile skin) · [[Flow Matching]] · [[Diffusion Transformer (DiT)]] · [[Action Chunking]] · [[Inference Efficiency]] · [[Teleoperation]] (demonstrations collected with bilateral teleoperation) · [[Actuator Saturation]] (integration pause and clamping in the admittance outer loop)

## Related sources

- [[VPP2]] — another contemporaneous claim that "the leverage in WAMs is not in the action architecture"; two answers to slow inference: VPP2 compresses sampling into a single step, whereas this paper **does not chase latency, but has the slow model only provide the reference and the fast loop do the feedback**
- [[World Action Models - A Survey]] — this paper is a direct extension of its DreamZero branch of joint generation; OmniVTA / AdaWorldPolicy, named in the survey's section on "richer physical modalities", are close relatives
- [[WAM Evolution — A Walkthrough of 109 WAMs]] — lineage (this paper not yet included)
- [[SurgCast]] · [[Cosmos-H-Surgical]] — surgical-side WAMs currently predict only vision / kinematics, with no force output stream; this paper offers a template for "what the interface would look like if one were added" (note author's judgment)

> For details see the original: `Robotics/Notes/Notes_CW-WAM.md` (PDF `CW-WAM.pdf` in the same directory). This card only synthesizes and cross-references; it does not reproduce the full text.
- [[UniAction - Unified Action Conditioning for World Models|UniAction]] — same Wan2.2 backbone; force as an input condition rather than an output stream
