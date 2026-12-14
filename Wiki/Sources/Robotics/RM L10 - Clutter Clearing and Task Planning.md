---
type: source
domains: [Robotics]
source_path: "[[Course/MIT-6.4210-Robotic Manipulation/lecture_10_clutter_program_claude]]"
authors: Russ Tedrake
venue: MIT 6.4210 Robotic Manipulation (Fall 2023)
date: 2023
tags: [course, robotics, manipulation]
updated: 2026-06-08
---
## TL;DR
Using a full-stack "clutter clearing" system as the vehicle, this lecture covers **task-level programming**: how to coordinate perception/grasping/motion planning/control and resolve the tension between "high-level sequential logic" and "low-level fixed-rate control loops". At its core are three robot programming paradigms, plus the engineering practice of determinism + Monte Carlo testing.

## Key Contributions / Claims
- **Core tension**: high-level logic wants to say "do this first, then that", but the low-level controller must give an immediate answer at every time step (100Hz–1kHz), analogous to the render loop in computer graphics.
- **Paradigm 1, procedural + multiprocessing**: high-level logic runs in a separate process and communicates by message passing (ROS style); flexible, but breaks the signals-and-systems abstraction and has non-deterministic timing.
- **Paradigm 2, finite state machines / behavior trees**: the task state is explicitly encoded into the control loop, planning happens only once at a state transition, and execution only evaluates the trajectory; an FSM makes states clear at a glance but is prone to state explosion, while BT subtrees are reusable and respond to failure naturally (a condition node returning FAILURE automatically triggers a re-grasp).
- **Paradigm 3, task-level planning + online replanning**: STRIPS/PDDL describe the preconditions/postconditions of actions, heuristic search (Fast Downward, etc.) generates plans automatically, and continuous replanning at ~1Hz copes with changes in the world.
- **LLM planning**: GPT-4 uses common sense to fill in incomplete specifications and recovers from failures automatically; the challenges are symbol grounding, speed, and long horizons; Code as Policies has the LLM output policy code.
- **Engineering principles**: plan at transitions, evaluate at every step during execution; a pull-based architecture avoids redundant computation; determinism (a single random seed) allows Monte Carlo + adversarial-noise stress tests to be reproduced exactly.

## Related Items
- Entities: [[Russ Tedrake]] · [[Drake]] · [[Toyota Research Institute]] · [[SayCan]]
- Concepts: [[Pick and Place]] · [[Large Language Model]] · [[Robot Manipulation]] · [[Behavior Tree]] · [[Finite State Machine]]

## Related sources
- Previous lecture [[RM L09 - Contact Simulation and Spatial Forces]] · Next lecture [[RM L11 - Motion Planning (Optimization-Based)]]
- Cross-course link on LLM task planning: [[RM L22 - Foundation Models and LLM Planning]]

> For details, see the original text: `source_path`.
