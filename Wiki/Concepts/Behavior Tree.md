---
type: concept
aliases: [Behavior Tree, BT]
domains: [Robotics]
tags: [concept, planning, task-programming]
updated: 2026-08-03
sources: 1
---
A **Behavior Tree (BT)** is a method for describing task logic as a tree structure. It originated in video game AI (especially Unreal Engine). The control loop periodically "ticks" the root node, and composite nodes (sequence / fallback, etc.) decide which leaf action to execute, thereby expressing modular, composable behaviors.

## Why it matters
- Subtrees can be designed and tested independently, then plugged into larger trees; their reusability far surpasses the global state description of a [[Finite State Machine]].
- It is the modern mainstream representation for task-level programming of long-horizon manipulation tasks such as clutter clearing.

## vs.

- **vs. [[Finite State Machine]]**: see the detailed comparison on that page. In one sentence: BTs trade intuitive execution semantics for **composability**: subtrees are pluggable and reusable, at the cost of re-traversing from the root on every tick and of implicit state that is hard to debug. The way complexity grows in long-horizon manipulation tasks means this trade is usually worthwhile.
- **vs. Task and Motion Planning (TAMP)**: a BT is **human-written** task logic, whereas TAMP is **found by search**. A BT assumes you already know what to do and only need to organize it well; TAMP handles the case where "what to do" is itself unknown. The two are often stacked: a leaf node of a BT calls a planner internally.
- **vs. [[Vision-Language-Action Model (VLA)]]**: the two ends of the spectrum. A BT hard-codes the task logic explicitly (auditable, predictable, does not generalize), while a VLA learns it implicitly into its weights (generalizes, but cannot be audited). High-stakes settings such as surgery currently still lean toward the BT side, and this is the practical reason why every step up in [[Levels of Autonomy (LASR)]] requires a new safety case.

## Related
- [[Finite State Machine]]
- [[Robot Manipulation]]

## Appears in
- [[RM L10 - Clutter Clearing and Task Planning]]
