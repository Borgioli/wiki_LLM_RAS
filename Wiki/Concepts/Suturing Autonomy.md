---
type: concept
aliases:
  - Autonomous Suturing
  - Suturing Automation
domains:
  - Surgery Robotics
tags: []
updated: 2026-09-01
sources: 6
---

**Suturing Autonomy** refers to a robot's ability to autonomously perform **suturing (needle insertion, needle exit, knot tying, thread tightening)** in laparoscopic/endoscopic or open surgery. It is one of the most closely watched and most difficult fine manipulation tasks in autonomous surgical robotics, because it simultaneously involves real-time perception of **deformable sutures ([[Deformable Linear Objects (DLO)]])**, force interaction with tissue, and closed-loop control of multi-step sequences.

## Why It Matters

Suturing is a basic step in almost all surgical procedures. The payoff from automating it is huge, but the barrier is extremely high: the thread is thin and soft, the topology (knot tying) is error-prone, and the needle exit angle requires sub-millimeter precision. Several research lines converge here: [[Towards Suturing World Models]] uses [[Latent Video Diffusion]] to generate sub-stitch action sequences and distinguish ideal from non-ideal quality; [[RopeDreamer]] provides a [[Latent Dynamics]] backbone for suture-like [[Deformable Linear Objects (DLO)]]; [[Cosmos-H-Surgical]] applies world models to real-robot policy learning for needle pickup/hand-over. Suture physics is almost identical to that of general DLOs, so DLO dynamics is a natural technical foundation for suturing autonomy.

## Variants / Taxonomy

- **Sub-stitch level**: four phases, Needle Positioning / Targeting / Driving / Withdrawal ([[Towards Suturing World Models]]).
- **Knot-tying / topology level**: using Gauss code to quantify topological correctness ([[RopeDreamer]]).
- **Real-robot policy level**: [[Vision-Language-Action (VLA)]] policies for needle pickup & hand-over ([[Cosmos-H-Surgical]]).

## vs.

- **vs. autonomous tissue manipulation ([[STAR (Smart Tissue Autonomous Robot)]])**: tissue manipulation deals with soft tissue surfaces/volumes; suturing autonomy must additionally handle a one-dimensional thread and multi-step knot topology.
- **vs. grasping/hand-over**: suturing is a long-horizon fine task with strong geometric constraints, far harder than single-step pick-place.

## Related

- [[Deformable Linear Objects (DLO)]]
- [[RopeDreamer]]
- [[Towards Suturing World Models]]
- [[Cosmos-H-Surgical]]
- [[Surgical Skill Assessment]]
- [[Imitation Learning]]
- [[World Model]]
- [[Cholecystectomy]]

## Appears in

- [[RopeDreamer]]
- [[Towards Suturing World Models]]
MiDAS - Multimodal Data Acquisition for RAMIS -- gesture-annotated data from 17 hernia repair suturing trials on da Vinci Xi (KindHeart porcine tissue model)
