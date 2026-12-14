---
type: concept
aliases:
  - Robot Manipulation
domains: [Robotics, Projects]
tags: []
updated: 2026-08-03
sources: 21
---

**Robot Manipulation** is a subfield of robotics that studies how to make robotic arms (or multi-fingered hands) interact with objects in the physical world in a goal-directed way, covering grasp planning, contact force control, motion trajectory generation, and visual perception. It is the core technical leap for embodied intelligence from "moving" to "doing".

## Why It Matters

Manipulation capability is the key bottleneck for robots moving out of the lab into the real world: a robot that can navigate but cannot reliably manipulate objects has extremely limited practical value. In both research and engineering, Robot Manipulation is a hot topic:

- **Research level**: leading researchers such as [[Sergey Levine]], [[Danfei Xu]], and [[Tony Zhao]] take manipulation as their core setting, advancing methods such as [[Imitation Learning]], [[Diffusion Policy]], and [[ACT (Action Chunking with Transformers)]].
- **Engineering level**: the Boardgame Robot project uses the [[xArm 6]] as hardware and [[ROS2]] and [[MoveIt2]] as the motion planning framework to implement basic primitives such as [[Pick and Place]].
- **Spillover into surgery**: the [[Robot Manipulation]] technology stack (grasp estimation, force control) is reused directly on surgical platforms such as the [[dVRK (da Vinci Research Kit)]], and is the technical foundation for surgical robot autonomy.

Core challenges:
- **Generalization**: generalizing from demonstration data to new objects and new scenes ([[Cross-Embodiment Generalization]], [[Domain Randomization]]).
- **Contact-rich manipulation**: high-precision tasks such as peg insertion, folding, and screw tightening, which purely vision-based policies struggle to complete reliably.
- **Deformable objects**: cloth, rope, soft tissue, and the like require [[Deformable Object Dynamics]] modeling.


## Prerequisites

- [[Forward Kinematics]] → [[Inverse Kinematics]] → [[Contact Mechanics]] → (this concept)

The three prerequisites draw the line between this field and navigation: **the difficulty of manipulation comes entirely from contact**. Kinematics solves "where the hand can reach", while contact mechanics solves "what happens once it touches" -- and the latter is precisely why tasks such as peg insertion, folding, and screw tightening are still unreliable today, and is also the part that purely vision-based policies cannot solve.

## Variants/Lineage

- **Classical planning methods**: motion planning (RRT/OMPL) + grasp databases (GraspNet), effective in highly structured scenes.
- **Learned policies**: end-to-end methods such as [[Diffusion Policy]], [[ACT (Action Chunking with Transformers)]], and [[Genie]], which learn from demonstrations.
- **[[Vision-Language-Action Model (VLA)]]**: uses an LLM backbone to understand natural language instructions and outputs manipulation actions, e.g. [[RT-2]], [[OpenVLA]], [[π₀ (pi-0)]], [[GR00T N1]].
- **Dexterous Manipulation**: manipulation with multi-fingered dexterous hands (folding, unscrewing bottle caps), the next frontier of hardware-algorithm co-design.
- **Surgical manipulation**: systems such as [[STAR (Smart Tissue Autonomous Robot)]] extend manipulation capability to soft tissue suturing scenarios.

## vs.

- **vs. [[Pick and Place]]**: Pick and Place is a subset of basic primitives within the Robot Manipulation task space; Robot Manipulation also includes more complex operations such as pushing, insertion, folding, and assembly.
- **vs. [[Embodied Intelligence]]**: Embodied Intelligence is a broader framework, covering the overall paradigm of navigation, perception, and learning; Robot Manipulation focuses on the specific capability dimension of **physical contact-based manipulation**.
- **vs. [[Full-Stack Robotics]]**: Full-Stack Robotics is a **view of team capability** that includes hardware and infrastructure; Robot Manipulation is a **technical research direction** that requires full-stack support.
- **vs. [[Sim-to-Real Transfer]]**: Sim-to-Real is the methodology of transferring a manipulation policy trained in simulation ([[Isaac Sim]]) to a real robot; it is an important tool for manipulation research rather than an independent direction.

## Related

- [[Pick and Place]]
- [[Embodied Intelligence]]
- [[Full-Stack Robotics]]
- [[Imitation Learning]]
- [[Diffusion Policy]]
- [[ACT (Action Chunking with Transformers)]]
- [[Vision-Language-Action Model (VLA)]]
- [[RT-2]]
- [[OpenVLA]]
- [[π₀ (pi-0)]]
- [[GR00T N1]]
- [[MimicGen]]
- [[Open X-Embodiment]]
- [[Sim-to-Real Transfer]]
- [[Domain Randomization]]
- [[Cross-Embodiment Generalization]]
- [[Deformable Object Dynamics]]
- [[Affordance]]
- [[Action Chunking]]
- [[Covariate Shift]]
- [[Sergey Levine]]
- [[Danfei Xu]]
- [[Tony Zhao]]
- [[xArm 6]]
- [[ROS2]]
- [[MoveIt2]]
- [[Isaac Sim]]
- [[dVRK (da Vinci Research Kit)]]
- [[STAR (Smart Tissue Autonomous Robot)]]
- [[ManiGaussian]]
- [[ARIO Dataset]]
- [[CALVIN]]
- [[DROID]]
- [[Human-Robot Collaboration (HRC)]]
- [[SimplerEnv]]

## Appears in

- [[Boardgame Robot Arm Plan]]
- [[Comprehensive Survey on a Unified Understanding of Robot Manipulation]]
- [[Claude Plays Robotics]] (LLM direct manipulation 0–5.5%; large improvement after adding [[MolmoAct]] VLA supervision)

## Next

- [[Imitation Learning]] -- the entry point to today's mainstream route; learning from demonstrations rather than deriving from physical models.
- [[Compliance]] -- the hardware and control prerequisite for contact-rich tasks; a stiff servo will "push" into things on contact.
- [[Dexterous Manipulation]] -- from grippers to multi-fingered hands, the next-generation frontier of hardware-algorithm co-design.
