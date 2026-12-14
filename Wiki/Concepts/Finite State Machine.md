---
type: concept
aliases: [FSM, State Machine, Finite State Machine]
domains: [Robotics, Surgery Robotics]
tags: [concept, planning, task-programming]
updated: 2026-09-20
sources: 3
---
**A Finite State Machine (FSM)** orchestrates task logic with a set of discrete states (modes) plus transitions between states: at any moment the system is in exactly one well-defined state, and each iteration of the control loop queries the current state and returns the immediate action.

## Why it matters
- It is the most classic and direct way to implement manipulation tasks such as clutter clearing (pick-and-place loops).
- It is essentially a description of global behavior, so a local modification can easily ripple through the whole system and reuse is difficult — this is exactly what [[Behavior Tree]] tries to improve.

## vs.

- **vs. [[Behavior Tree]]**: **The trade-off within this pair is the central divide in task-level programming.** An FSM is a **global** description of behavior — every transition points to another specific state, so adding one new state may require changing a large number of existing transitions (a single change ripples everywhere). Subtrees of a behavior tree can be designed, tested, and plugged in for reuse independently. The price is that the execution semantics of a behavior tree (re-traversing from the root on every tick) are less intuitive than those of an FSM, and implicit state is hard to debug.
- **vs. [[Agent Loop]]**: Same structure, different level of abstraction. An agent loop is also a cycle of "check the current state → decide on an action → update the state", except that the state is natural-language context and the transitions are decided by the model rather than hard-coded. **The predictability of an FSM is exactly the piece the agent loop is missing**, which is also why production systems often wrap agents in an FSM skeleton.
- **vs. [[Hybrid Dynamical Systems]]**: ⚠️ Similar names but completely different levels — the discrete modes of a hybrid system come from **physics** (the making and breaking of contact), whereas the states of an FSM come from the **task designer**. The former are discovered; the latter are prescribed.

## Related
- [[Behavior Tree]]
- [[Robot Manipulation]]

## Appears in
- [[RM L10 - Clutter Clearing and Task Planning]]
- [[Occupancy Network-Guided Autonomous Robotic Partial Nephrectomy|AROPN]] —— A 15-state FSM is the skeleton of the entire autonomous tumor resection: learned perception (the occupancy network) appears only in state 4, while the rest is model-based planning / execution / human approval; the authors deliberately use an FSM instead of an end-to-end policy, on the grounds that resection margin errors are irreversible and require intervention **before execution**
