---
type: source
domains: [Robotics]
source_path: "[[Robotics/Papers/Piano/_SURVEY]]"
authors: 
venue: 
date: 
tags: [survey, dexterous-manipulation, sim-to-real, residual-rl, contact-rich]
updated: 2026-08-03
---

## TL;DR

A comparative survey of two works that use "playing a musical instrument" as a testbed for dexterous manipulation: DexDrummer (bimanual drumming) and HandelBot (two-handed piano). The central argument is that instrumental performance **couples all at once** the three major challenges of dexterous manipulation in a single task — in-hand manipulation (holding a stick / maintaining finger posture), external rigid contact (drumhead impacts, key presses), and long-horizon rhythmic coordination — and therefore makes a proving ground that pushes toward the limit. The survey's assessment is that the two papers independently converge on the same recipe (**simulation pretraining + structured priors + local residual RL correction**), marking a shift in the dexterity field from "pure end-to-end RL" to "structural priors + local learning".

## Key contributions / claims

- **DexDrummer (Stanford, 2026)**: an object-centric, bimanual hierarchical policy. The high level generates parameterized motion primitives from MIDI (sinusoidally interpolated drumstick trajectories in task space), and the low level uses **residual RL** to correct tracking errors during fast transitions between drums; the reward is split into three categories: in-hand contact (fingertip-drumstick contact, a thumb-index "fulcrum" grip, an arm energy penalty), external contact (trajectory guidance + reactive grasping + a **contact curriculum**: drumstick-drum collisions are disabled early on so that the trajectory is learned first, then introduced later), and sparse hits.
- **DexDrummer results**: 2× [[Franka Panda]] + 2× Tesollo DG-5F (20-DOF); reactive grasping improves F1 over a fixed grasp by 1.87× on the Easy song and 1.22× on the Hard song; real-world performances of *Seven Nation Army* (~120 BPM) and *Everlong* (~160 BPM), with F1 = 1.0 on the single-arm drum pad + cymbal task. Finger-driven motion (as opposed to arm-driven motion) reduces both trajectory error and energy consumption on 60–240 BPM exercises.
- **HandelBot (Stanford & Amazon FAR, 2026)**: three-stage sim-to-real adaptation. Stage 0 trains π_sim with [[Proximal Policy Optimization (PPO)]] in ManiSkill and extracts an open-loop trajectory; Stage 1 is **structured policy refinement** — using priors from keyboard geometry + hand kinematics, it iteratively fine-tunes each finger's **lateral joint** horizontally to align with the target keys (chunked updates of length K + annealed step size); Stage 2 is real-world residual RL (TD3), which **uses the piano's own MIDI output as the reward signal**, with a residual action space of only 9 dimensions across 3 fingers, and introduces "guided noise" (with probability 0.5, the lateral component of the exploration noise is aligned with the error direction).
- **HandelBot results**: on average **1.8×** the F1 of direct sim-to-real deployment (Twinkle 81 vs 32, Ode to Joy 85 vs 69, Prelude in C 85 vs 63), requiring only **30 minutes** of real-world interaction data. Hardware tolerance is extremely tight: the robot fingertip is 2.2 cm vs a key width of 2.16 cm.
- **Evidence of tech stack convergence**: both use Tesollo DG-5F + Franka (a de facto standard platform), both train the base policy in ManiSkill, both define timing with MIDI and use F1 as the primary metric, both rely on [[Domain Randomization]] for [[Sim-to-Real Transfer]], and both use a low-frequency policy (20 Hz / 10 Hz upsampled to 80 Hz) + high-frequency PID tracking to suppress jitter.
- **Shared ceiling**: piece length and tempo are an order of magnitude below human level (DexDrummer's real-world performances are ≤ ~20 seconds and must be slowed down 3×; HandelBot is tested only on 16–33 second pieces with **one policy per piece**); both are forced to give up the thumb/little finger; high-level trajectories in both depend on hand-crafted templates or score scripts; HandelBot's lateral joint refinement relies heavily on the domain prior that "a keyboard = a regular grid", making it hard to transfer to other contact tasks.
- **Gaps identified by the survey**: tactile/force feedback is not included in the policy input (HandelBot has only the external MIDI reward); there is no conditioned generalist policy across pieces/instruments; there is no community-shared rhythm/piano benchmark; of the three requirements for real-time human-robot ensemble playing (low latency + long-horizon stability + error recovery), each is still only partially solved.

## Related topics

- Entities: [[Stanford University]] · [[Franka Panda]]
- Concepts: [[Dexterous Manipulation]] · [[Contact Mechanics]] · [[Sim-to-Real Transfer]] · [[Domain Randomization]] · [[Reinforcement Learning]] · [[Proximal Policy Optimization (PPO)]] · [[Inverse Kinematics]] · [[Tactile Sensing]]
- [[Exploration vs Exploitation]]
- [[ManiSkill]]

## Related sources

- [[The State of Simulation for Physical AI]] (positioning of simulation platforms such as ManiSkill)
- [[RM L23 - Soft Robotics and Tactile Sensing]] (the role of touch in contact-rich tasks)
- [[RM L20 - Policy Gradients and PPO]] (the training algorithm shared by the base policies of both papers)
- [[RM L14 - Force Control]] (a control perspective on rigid contact)

> For details, see the original: `source_path`.
