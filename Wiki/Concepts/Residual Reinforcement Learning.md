---
type: concept
aliases: [Residual RL, Residual Reinforcement Learning]
domains: [Robotics]
tags: [concept, reinforcement-learning, manipulation, sim-to-real, control]
updated: 2026-08-03
sources: 4
---
**Residual reinforcement learning (Residual RL)** has RL learn only a **correction** superimposed on an existing controller: $u = \pi_0(s) + \pi_r(s)$, where $\pi_0$ is a prior controller (inverse dynamics, trajectory optimization, an IK solution, or a pretrained policy) and $\pi_r$ is the trained residual policy. It is equivalent to fine-tuning on top of the prior controller, rather than learning the entire behavior from scratch.

## Why It Matters

The four reasons given in RM L20 all point to the same thing: shrinking the search space to a neighborhood of $\pi_0$:

- **Exploration efficiency / sample efficiency**: starting from $\pi_0$, the reward signal is already dense from the outset, so the policy does not have to master basic motor skills before learning the task;
- **Safety / robustness**: the residual magnitude can be upper-bounded, so RL will not produce overly aggressive interventions; even if $\pi_r$ is insufficiently trained, $\pi_0$ still ensures that basic functionality does not collapse. This is the prerequisite for online learning on real hardware.

**What happens without it**: contact-rich tasks are left with only two extremes. Pure classical control fails in the edge cases of contact, uncertainty and unmodeled dynamics; pure end-to-end RL has to explore from scratch under sparse rewards, and the real-robot sampling cost is almost prohibitive. [[Survey of Real-World DRL Robotics Successes]] explicitly calls Johannink'18's Residual RL the **dominant pattern** for assembly-type tasks, and assembly/insertion is precisely one of the places where "the recipe breaks down".


## Prerequisites

- [[Reinforcement Learning]] → [[Sim-to-Real Transfer]] → (this concept)

Its whole idea is to **shrink the search space to a neighborhood of $\pi_0$**: start from an existing controller and learn only the residual. The prerequisites must therefore include RL (which provides the learning mechanism) and sim-to-real (which provides the reason why $\pi_0$ is not good enough). The fact that **the residual magnitude can be upper-bounded** is especially crucial: it makes online learning on real hardware safe, and it is what substantively distinguishes this approach from pure end-to-end RL.

## Variants / Lineage

- **Prototype (assembly)**: Johannink'18 learns a residual on top of a reference trajectory; IndustReal extends it into a complete sim-to-real pipeline of detection + grasping + insertion.
- **Residuals on the perception/dynamics side**: Kaufmann'23 (*Nature*) champion-level drone racing = data-driven **residual perception + dynamics** + DRL end-to-end planning and control.
- **Residuals for sim-to-real**: ASAP's **delta-action** model: a residual action model is trained on real-robot rollouts to compensate for the sim-real dynamics gap, then frozen and embedded back into the simulator to fine-tune the policy, producing highly agile whole-body motions on the [[Unitree G1]].
- **Residuals in VLA post-training**: PLD freezes the [[Vision-Language-Action Model (VLA)]] backbone and trains only a lightweight residual actor (off-policy RL) on failure states to form a specialist, then distills data aligned with the deployment distribution back into the base model (see [[RL Post-Training (for VLA)]]). A manipulation survey groups Residual RL together with RLDG / iRe-VLA / ConRFT as one class of model-free RL.
- **Shared autonomy**: Schaff'20 uses residual RL to satisfy constraints under human-robot shared control (see [[Human-Robot Collaboration (HRC)]]); §9.4 of the unified manipulation survey lists "classical [[Model Predictive Control (MPC)]] + learned residual policy" as a representative future direction for hybrid paradigms.

## vs.

- **vs. [[Policy Gradient]] / [[Proximal Policy Optimization (PPO)]] trained from scratch**: the difference is not in the algorithm but in the **action space**. Residual RL changes where $\pi_r$ acts, and PPO/SAC and the like can still be used to train $\pi_r$ as usual; the price is that the performance ceiling is limited by the structure of $\pi_0$.
- **vs. [[Behavior Cloning]] / fine-tuning a pretrained policy**: fine-tuning changes the **policy parameters**, whereas residual RL leaves $\pi_0$ completely untouched and only adds on at the **output**. So $\pi_0$ can be a non-differentiable, non-trainable classical controller (trajectory optimization, an IK solver).
- **vs. [[Privileged Learning]] / [[Teacher-Student Distillation]]**: the latter fills the information gap by relying on "a teacher that sees more", while residual RL fills the exploration gap by relying on "a prior that does things right"; the two are often used together in the same recipe.
- **vs. residual connections in neural networks**: same name, different thing. Those are identity bypasses between layers, whereas here the residual is added to the **control command**.

## Related

- [[Reinforcement Learning]] · [[Policy Gradient]] · [[Proximal Policy Optimization (PPO)]] · [[Model Predictive Control (MPC)]]
- [[Sim-to-Real Transfer]] · [[Domain Randomization]] · [[Privileged Learning]] · [[Dexterous Manipulation]]
- [[RL Post-Training (for VLA)]] · [[Vision-Language-Action Model (VLA)]] · [[Human-Robot Collaboration (HRC)]]

## Appears in

- [[RM L20 - Policy Gradients and PPO]]: §9, a complete analysis of the motivation and advantages of residual RL
- [[Survey of Real-World DRL Robotics Successes]]: real-world evidence from Johannink'18 / Kaufmann'23 / Schaff'20
- [[Survey of NVIDIA Papers]]: ASAP's delta-action, PLD's residual actor
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]: the model-free RL column of Table 8 and the hybrid paradigms in §9.4

## Next

- [[Force Control]]: contact-rich tasks such as assembly/insertion are where it is the dominant pattern, and exactly where classical control fails.
- [[RL Post-Training (for VLA)]]: the form the same idea takes on large models: freeze the backbone and train only a lightweight residual actor.
- [[Privileged Learning]]: another approach to "guiding learning with something strong you already have", worth reading side by side.
