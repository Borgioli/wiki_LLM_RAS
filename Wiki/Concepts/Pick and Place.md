---
type: concept
aliases:
  - Pick and Place
  - Pick-and-Place
domains: [Robotics, Projects]
tags: []
updated: 2026-08-03
sources: 8
---

**Pick and Place** is a basic manipulation primitive for robot arms: identify the target object → plan the grasp pose → execute the grasp (pick) → move to the target location → set it down (place). As the most frequent task template in the field of [[Robot Manipulation]], it has both practical engineering value and significance as a research benchmark.

## Why It Matters

Pick and Place is the "minimal complete closed loop" of a robotic system's capabilities: to execute it successfully, the system must integrate visual perception, grasp planning, motion control and force feedback. It is therefore both:
- **A service module**: in the Boardgame Robot project, pick and place serves as a general-purpose component reused by the various board game tasks (such as making moves decided by [[Stockfish]], driven by [[Game AI]]), decoupling game decision-making from the physical execution layer.
- **A research benchmark**: datasets such as [[MimicGen]] and [[Open X-Embodiment]] all use pick and place variant tasks as core evaluation metrics.
- **A natural setting for [[Imitation Learning]]**: human-demonstrated grasping motions are crucial for training policies such as [[ACT (Action Chunking with Transformers)]] and [[Diffusion Policy]], because the multimodal distribution of grasp contact points is precisely a test of a policy's ability to model multimodal distributions.

Key technical challenges:
- **Grasp pose estimation**: inferring 6DoF grasp poses from RGB-D point clouds ([[Intel RealSense D435i]]).
- **Robustness in cluttered scenes**: detection stability under occlusion and lighting changes ([[YOLOv8]], etc.).
- **Fine manipulation**: force-controlled grasping of thin, small or fragile objects, which exceeds the capability limits of purely vision-based policies.


## Prerequisites

- [[Forward Kinematics]] → [[Inverse Kinematics]] → [[Robot Manipulation]] → (this concept)

It is the "minimal complete closed loop": making it run requires perception, grasp planning, motion control and force feedback all at once. It comes after kinematics because **this is the first task that truly closes the loop on those abstract quantities**; at the same time, remember that it is a subset rather than a synonym: pushing, insertion, folding and assembly are not included in it.

## Variants/Lineage

- **Open-loop Pick and Place**: trajectories are planned in advance, with no closed-loop visual feedback; effective in highly structured factory settings.
- **Closed-loop / Reactive**: continuous visual feedback corrects pose errors, suited to unstructured environments.
- **Deformable Object Pick**: the target object is deformable (cloth, rope, etc.), requiring [[Deformable Object Dynamics]] modeling, with significantly greater difficulty.
- **Bin Picking**: grasping at random from a pile of unordered parts, the most common industrial form, where generalization is the core challenge.
- **Imitation-based Policy**: using [[Imitation Learning]] to learn an end-to-end pick-and-place policy from demonstrations ([[ACT (Action Chunking with Transformers)]], [[Diffusion Policy]]).

## vs.

- **vs. [[Robot Manipulation]]**: Robot Manipulation is the research field covering all manipulation tasks, including grasping, pushing, insertion, assembly and disassembly; Pick and Place is the most basic and most widely used **single task primitive** within it.
- **vs. [[Affordance]]**: Affordance describes the properties of how an object "can be manipulated", and is the higher-level semantics behind grasp point selection in pick and place; the two have a theory-practice relationship.
- **vs. [[Action Chunking]]**: Action Chunking is a policy representation technique that bundles an entire manipulation sequence (including pick and place steps) into a single prediction, and is an optimization method for pick and place on the policy learning side.

## Related

- [[Robot Manipulation]]
- [[Game AI]]
- [[Imitation Learning]]
- [[Diffusion Policy]]
- [[ACT (Action Chunking with Transformers)]]
- [[Affordance]]
- [[Action Chunking]]
- [[MimicGen]]
- [[Open X-Embodiment]]
- [[YOLOv8]]
- [[Intel RealSense D435i]]
- [[xArm 6]]
- [[MoveIt2]]
- [[ROS2]]
- [[Deformable Object Dynamics]]
- [[Full-Stack Robotics]]

## Appears in

- [[Boardgame Robot Arm Plan]]

## Next

- [[Imitation Learning]] -- a natural setting: the multimodal distribution of grasp contact points is precisely a test of a policy's multimodal modeling ability.
- [[Dexterous Manipulation]] -- the other side of the step: tasks that require in-hand manipulation rather than just grip-and-place.
- [[Diffusion Policy]] -- the contemporary answer to the multimodality problem above.
