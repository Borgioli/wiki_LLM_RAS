---
type: entity
category: system
aliases: [Franka, Franka Emika Panda, Panda robot arm]
domains: [Robotics]
tags: [robot-arm, manipulation, hardware]
updated: 2026-11-02
sources: 11
---

Franka Panda (Franka Emika Panda) is a 7-DoF collaborative robot arm with joint torque sensing that supports force control and compliant interaction. It is one of the de facto standard simulated/real arms for robot [[Robot Manipulation]] research and many manipulation benchmarks (including [[LIBERO]]).

## Key facts
- A **7 degree-of-freedom** redundant arm with integrated joint torque sensors, suited to [[Force Control]] / impedance control and contact-rich manipulation tasks; it belongs to the same tier of research-grade collaborative arms as MIT 6.4210's [[iiwa]].
- In [[Claude Plays Robotics]] it serves as the arm embodiment for manipulation evaluation, paired with [[LIBERO]] kitchen pick-up tasks: the success rate with direct LLM control is extremely low (0–5.5%), but it rises substantially once the LLM supervises a [[Vision-Language-Action Model (VLA)]] ([[MolmoAct]]).

## Related
- [[Robot Manipulation]]
- [[LIBERO]]
- [[Vision-Language-Action Model (VLA)]]
- [[iiwa]]
- [[Force Control]]
- [[DROID]]
- [[Embodiment Gap]]
- [[Human-Robot Collaboration (HRC)]]
- [[ManiSkill]]
- [[Self-Supervised Learning]]

## Appears in
- [[Claude Plays Robotics]]
- [[RoboJEPA (Scaling Robotic Latent World Models)]] -- real-robot deployment platform (via the [[DROID]] setup: single-arm Franka + external left camera + standard DROID wrist mount). Performs receding-horizon CEM planning toward a **single image goal** with no task-specific fine-tuning; the 8B model achieves Grasp **67%** / Object Lift **50%** / Pick&Place 27%, ==success rate rises with world model scale==; there is also another instance of scale emergence: **only models of 2B and above keep the gripper closed after grasping**.
- [[HWM (Hierarchical Planning with Latent World Models)]] -- ⭐ real-robot platform (7-DoF Panda + two-finger gripper, following the DROID deployment setup of VJEPA2-AC): ==**pick-&-place from a single goal image 0% → 70%**, non-greedy drawer 30% → 70%==. The statistical property in Appendix G is rare and worth noting: **the single-level planner is fully deterministic on all 27 configurations (135/135), and HWM is fully deterministic on 21/27** ⟹ ==the aggregate success rate reflects **per-configuration task difficulty** rather than execution randomness, so "70%" ≈ "7 out of 10 configurations are solvable, and solvable ones succeed almost every time", and failures are **enumerable**==.
- [[CW-WAM]] -- two 7-DoF Franka arms in bilateral teleoperation were used to collect 450 demonstrations (wrist LinkTouch six-axis F/T at 150 Hz); at deployment, 1 kHz joint impedance handles low-level tracking
- [[Instant-Fold - In-Context Imitation Learning for Deformable Object Manipulation]] -- the dual Franka in Isaac Lab serves only as a sim-to-sim evaluation platform; the real robot used is a dual-arm Dobot
- [[La-JEPA - Compact Robot Policies with Latent World Modeling|La-JEPA]] -- four real-robot tasks, averaging 17.50/20
