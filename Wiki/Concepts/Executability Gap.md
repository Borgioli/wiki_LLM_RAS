---
type: concept
aliases: [Executability Gap]
domains: [Robotics]
tags: [concept, world-model, video-generation, evaluation, robot-learning]
updated: 2026-08-03
sources: 1
---
The **Executability Gap** refers to video [[World Model|world model]] rollouts that are **visually coherent but physically non-executable**: the footage looks right, but once it is decoded frame by frame into actions with an [[Inverse Dynamics Model (IDM)|inverse dynamics model]], what comes out is out-of-bounds commands or unstable velocity/acceleration/jerk sequences. It is one of the core ailments of the approach that "uses a video generation backbone directly as a robot action model."

## Why It Matters

The training objective of a video world model is pixel-level (or latent-space) prediction error, and **not a single loss term knows about the robot's joint limits, velocity caps, or rigid-body constraints**. All the optimization pressure therefore flows toward "looking right," while what the robot actually consumes is the decoded actions. The EWMScore benchmark of [[WorldArena]] quantifies this in one sentence: **high visual quality ≠ strong downstream task performance**.

**What happens without this concept**: progress along this line would be reported only in terms of FVD / visual fidelity, and the community would keep competing on "sharper hallucinations"; meanwhile, downstream failures would be misdiagnosed as policy problems or [[Sim-to-Real Transfer|sim-to-real]] problems, leading people to tune the policy or the controller, while the real cause on the generation side is never measured. Only by naming it does "adding an executability reward to the video model" become an objective function that can be written down.

**The most direct current solution: EVA** (Wang et al., CUHK-SZ / DexForce, *Aligning Video World Models via Inverse Dynamics Rewards*): train an IDM on real-robot data, then **repurpose it as a reward model**: decode actions frame by frame from the generated video, penalize out-of-bounds commands and excessive velocity/acceleration/jerk, and then use RL to post-train and align the base video model. It significantly reduces kinematic artifacts in rollouts on [[RoboTwin]] and in real-world bimanual experiments. The survey positions it as a "general bridging paradigm between video world models and executable control," rather than a patch for one particular model.


## Prerequisites

- [[World Model]] → [[Inverse Dynamics Model (IDM)]] → (this concept)

[[Inverse Dynamics Model (IDM)]] is a prerequisite that cannot be skipped: the failure this page describes **can only be seen by decoding the generated video back into actions**. The content of the frames may be entirely correct, while the implied joint trajectories exceed the robot's capabilities. The IDM is both the diagnostic tool and the very substance of the reward model in the most direct current solution (EVA).

## Variants / Lineage

- **Post-processing**: use an IDM only at inference time to filter/project infeasible actions. Cheap, but it does not change the generative distribution.
- **Alignment-based (EVA)**: plug the IDM reward into RL post-training and rewrite the generative model itself.
- **Upfront (the next step proposed by the survey)**: write physical constraints (rigid bodies, contact, conservation laws) or IDM-style executability constraints directly into the **pretraining** diffusion/flow matching objective, instead of aligning after the fact.
- Adjacent techniques: WoVR's PACE policy-model co-evolution and Keyframe-Initialized Rollouts indirectly mitigate the same problem by compressing the effective prediction depth. The survey also points out that these mechanisms remain largely empirical/heuristic and lack falsifiable **physical consistency metrics**.

## vs.

- **vs. [[Hallucination]]**: hallucination is an error at the **content** level (objects appearing out of nowhere, events that violate common sense); the executability gap is at the **kinematic** level: the content of the footage may be entirely correct, but the joint trajectories it implies exceed the robot's capabilities. One is caught with visual/semantic criteria; the other must be decoded with an IDM and then caught with criteria based on the robot's limits.
- **vs. [[Embodiment Gap]]**: the embodiment gap stems from **differences between the source and target embodiments** (human hand vs. dexterous hand) and is bridged by retargeting/visual replacement; the executability gap persists even when the source and target embodiments are exactly the same, because the generative model was never told about any embodiment constraints at all.
- **vs. the [[Sim-to-Real Transfer]] gap**: the sim2real gap lies in "the simulator's physical parameters being inaccurate"; the gap here lies in "the generator having no physics engine at all." The former can be narrowed with system identification/domain randomization; the latter can only rely on additional executability supervision.
- **vs. evaluation mismatch**: the "visual quality ≠ downstream performance" finding revealed by WorldArena is a **measurement of the symptom**; the executability gap is the **mechanism** behind the symptom.

## Related

- [[World Model]] · [[World Action Model (WAM)]] · [[Autoregressive Video Generation]] · [[Latent Video Diffusion]]
- [[Inverse Dynamics Model (IDM)]] · [[Latent Action Model]] · [[RL Post-Training (for VLA)]]
- [[WorldArena]] · [[RoboTwin]] · [[Hallucination]] · [[Embodiment Gap]]
- [[Vision-Language-Action Model (VLA)]] · [[Cosmos-Policy]] · [[DreamDojo]]

## Appears in

- [[Survey of World Model Papers]]

## Next

- [[Uncertainty Quantification]]: the other side of the same family of problems: the model can say it but cannot do it, and it does not know this itself.
- [[Embodiment Gap]]: a contrast that must be kept clear: the embodiment gap stems from differences between the source and target embodiments, whereas **the executability gap exists even when the embodiments are exactly the same**, because the generative model was never told about any embodiment constraints at all.
- [[Hallucination]]: the division of labor between the content level and the kinematic level: one is caught with semantic criteria; the other must be decoded with an IDM and then caught with limit-based criteria.
