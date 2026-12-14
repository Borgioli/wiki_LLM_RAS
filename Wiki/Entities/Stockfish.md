---
type: entity
category: system
aliases:
  - Stockfish
domains:
  - Projects
tags: []
updated: 2026-06-04
sources: 1
---

The strongest open-source chess engine, used in Phase 1 of the project as the AI opponent baseline, with playing strength far beyond that of ordinary players (ELO ~3500+).

## Key facts

- Based on an **alpha-beta pruning** search tree + an **NNUE** (Efficiently Updatable Neural Network) evaluation function, with extremely fast evaluation.
- Fully open source (GPL license); can be embedded in the project as a referee or AI opponent without an internet connection.
- In **Phase 1** of the board game robot project: receives the board state recognized by [[YOLOv8]] (as a FEN string) and returns the best move; the robot executes the move with [[xArm 6]].
- **Phase 2** shifts to the [[OpenSpiel]] framework, extending to more board games and imperfect-information games; Stockfish is relegated to the chess submodule.
- In [[Game AI]] research, it is often used as a playing-strength benchmark (superhuman baseline) for comparing the strengths and weaknesses of neural network methods such as AlphaZero.

## Related

- [[OpenSpiel]]
- [[YOLOv8]]
- [[xArm 6]]
- [[Intel RealSense D435i]]
- [[Game AI]]

## Appears in

- [[Boardgame Robot Arm Plan]]
