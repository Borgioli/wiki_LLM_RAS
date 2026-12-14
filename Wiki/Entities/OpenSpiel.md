---
type: entity
category: system
aliases:
  - OpenSpiel
domains:
  - Projects
tags: []
updated: 2026-06-04
sources: 1
---

An open-source game research framework from [[Google DeepMind]], with an API covering both perfect-information and imperfect-information games. It is the foundation for the multi-board-game [[Game AI]] in Phase 2 of the project.

## Key facts

- Released by [[Google DeepMind]], it supports 50+ games (chess, Go, poker, Hanabi, etc.) through a unified `pyspiel` API.
- Distinguishes between **perfect-information games** (chess/go) and **imperfect-information games** (poker/mahjong), with a built-in information set abstraction for the latter.
- Ships with multiple algorithms: CFR, MCTS, [[RLHF]]-style self-play, linear programming solvers, etc., which makes benchmark comparison convenient.
- **Phase 2** of the project uses OpenSpiel to manage game logic in a unified way, with [[Stockfish]] from Phase 1 plugged in as the chess submodule.
- It has no direct coupling with robotics frameworks such as [[NVIDIA]] Isaac Sim and belongs purely to the [[Game AI]] layer; physical execution is handled by [[xArm 6]] + [[ROS2]].

## Related

- [[Google DeepMind]]
- [[Stockfish]]
- [[Game AI]]
- [[xArm 6]]
- [[ROS2]]
- [[YOLOv8]]

## Appears in

- [[Boardgame Robot Arm Plan]]
