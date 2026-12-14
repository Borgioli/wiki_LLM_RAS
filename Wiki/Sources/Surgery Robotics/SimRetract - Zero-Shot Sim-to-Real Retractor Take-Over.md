---
type: source
aliases:
  - "SimRetract: Zero-Shot Sim-to-Real Robotic Assistance for Retractor Take-Over in Open Surgery"
  - SimRetract
  - Retractor Take-Over
  - Zero-Shot Sim-to-Real Retractor Take-Over
domains: [Surgery Robotics, Robotics]
source_path: "[[Notes_SimRetract - Zero-Shot Sim-to-Real Robotic Assistance for Retractor Take-Over in Open Surgery]]"
authors: Xucheng Wang, Zhizhou Yang, Sung Eun Kim, Romain Hardy, Michael P. Sampson, Aakash Reddy, Ankit Pal, Xiaoman Zhang, Luyang Luo, Pranav Rajpurkar
venue: arXiv preprint (arXiv:2610.38234v2, cs.RO; venue not stated)
date: 2026-10-28
tags: [open-surgery, surgeon-robot-collaboration, retraction, sim-to-real, zero-shot, pi0, perturbation-recovery, instrument-masking, isaac-sim]
updated: 2026-11-02
---
## TL;DR

A task in **human-robot collaboration for open surgery**, proposed by Harvard DBMI (Rajpurkar group) + MGH Surgery: after the lead surgeon has pulled the retractor to expose the surgical field, a robotic arm takes it over and maintains the traction (retractor take-over). Success is scored at two levels: "grasping" it, and "holding the surgical field" after the surgeon lets go. The policy fine-tunes [[π₀ (pi-0)|π₀]] **using only 1500 simulated demonstrations from [[Isaac Sim]]**, with zero human demonstrations and zero real-robot fine-tuning, and is deployed directly [[Sim-to-Real Transfer|sim-to-real]] on a WidowX AI. Over 50 phantom placements defined by two attending physicians, it achieves **90% grasp and 78% hold**. The approach is the opposite of [[Domain Randomization]]: instead of randomizing the whole scene, it uses [[Segment Anything (SAM)|SAM 3]] to **delete the environment from the input** (instrument-masked RGB-D + plane normal), and then adds noise targeting the failure modes of the perception pipeline.

## Key Contributions / Claims

- **Component-level breakdown of the sim-to-real gap**: the simulated grasp rates of 8 configurations are crowded into 80–96%, while on the real robot they spread over 22–90%. Removing the mask costs only 6 percentage points in simulation but 68 on the real robot (90→22%). Simulation scores cannot reliably rank the configurations: w/o dropout, first in simulation (96%), is not first on the real robot.
- **perturbation-recovery ≈ offline DAgger**: in simulation, the expert trajectory is interrupted, perturbed by 3–8 cm / 8–25°, and then replanned, as a way to counter [[Covariate Shift]]. It mainly raises the hold rate (34→78%) rather than the grasp rate (78→90%).
- **Execution margin**: Bézier approach curve + per-step joint increment ≤ 2.5° + a 3 cm aligned straight-line standoff before grasping. The policy executes a 2-second [[Action Chunking|chunk]] open-loop each time and is queried only about 4 times per grasp, so smoothing cannot be omitted (without smoothing, the real-robot grasp rate is 54%).
- **Coverage may matter more than count** (the authors use "suggests"): 500 demonstrations at 500 grasp positions outperform 750 demonstrations at 250 positions (78% vs 58%, uncorrected p = 0.041).
- **Cross-instrument transfer relies on local geometry**: on the Army–Navy, which also has a planar grip, the full model reaches 80% / 64%, and the hold rate drops to 18% once the plane normal is removed; on the Richardson, with its cylindrical handle, it reaches only 58% / 50%.
- ⚠️ Two ablations are not significant on the training instrument: w/o dropout (pHolm 0.383) and w/o plane (0.128). The model has no tissue mechanics; collision avoidance is implicit; the quality of the real-robot mask depends on SAM 3, and the paper does not report the segmentation failure rate.

## Related

- Entities: [[π₀ (pi-0)]] · [[Segment Anything (SAM)]] · [[Isaac Sim]] · [[ACT (Action Chunking with Transformers)]] · [[ORBIT-Surgical]] · [[SurRoL]]
- Concepts: [[Sim-to-Real Transfer]] · [[Domain Randomization]] · [[Covariate Shift]] · [[Imitation Learning]] · [[Behavior Cloning]] · [[Action Chunking]] · [[Flow Matching]] · [[Vision-Language-Action Model (VLA)]] · [[Human-Robot Collaboration (HRC)]] · [[Grasp Synthesis]] · [[Instance Segmentation]] · [[Inverse Kinematics]]

## Related sources

- [[Overcoming Imperfect Kinematics via Sim-to-Real Visuomotor Learning]] — surgical sim-to-real from the same period, likewise gaining transferability from **low-dimensional, cross-domain-invariant visual input** (5 2D keypoints vs instrument mask); but that paper is low-level trajectory tracking on the dVRK + online DAgger, whereas this one is a task-level VLA on a general-purpose arm in an open surgical field + offline recovery demonstrations
- [[DAgger - Imitation Learning via Dataset Aggregation]] — the theoretical motivation for recovery demonstrations; this paper replaces online expert queries with an offline simulation planner
- [[π0 - A Vision-Language-Action Flow Model for General Robot Control]] — the backbone being fine-tuned; under the same framework, the real-robot hold rate is 54% for SmolVLA and 16% for ACT
- [[ACT-ALOHA - Action Chunking with Transformers]] — the architecture comparison in the appendix
- [[Revisiting Distribution Matching for State-to-Vision Policy Distillation]] — a point of comparison for the simulation-only visual policy approach (no real robot)
- [[Surgical Robot Transformer (SRT)]] — cited as representative of the minimally invasive / dVRK line of work that relies on real demonstrations

> For details, see the original: `source_path`. Local PDF [[SimRetract - Zero-Shot Sim-to-Real Robotic Assistance for Retractor Take-Over in Open Surgery.pdf]]. This card only synthesizes and cross-references; it does not reproduce the full text.
