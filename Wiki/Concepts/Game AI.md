---
type: concept
aliases:
  - Game AI
domains:
  - Projects
tags: []
updated: 2026-06-04
sources: 1
---

**Game AI** in the context of this wiki refers specifically to the AI decision layer in chess and board games: given the current game state, output the optimal (or sufficiently strong) move/action. The decision engine of the Boardgame Robot project is provided by [[Stockfish]] (chess, perfect information) and [[OpenSpiel]] (many kinds of board games, with support for imperfect information), and a standard interface decouples the AI decision from its physical execution by the robot arm ([[Pick and Place]]).

## Why It Matters

Game AI plays the role of the "brain" in the Boardgame Robot project: the system has a clear division of labor, with Game AI computing the optimal action and the [[Robot Manipulation]] layer responsible for moving the piece from point A to point B. The value of this layered architecture lies in:

- **Module reuse**: different board games (xiangqi/Go/checkers) share the same physical execution pipeline, with only the upper-level AI engine swapped out.
- **Separation of reliability concerns**: AI decision errors vs. robot arm execution errors can be diagnosed independently, reducing debugging complexity.
- **Educational value**: board game AI is a classic demonstration scenario for reinforcement learning/search algorithms (MCTS, alpha-beta pruning, self-play).

Historically, Game AI has provided the milestone settings in the development of AI: breakthroughs such as Deep Blue (1997) and AlphaGo (2016) all debuted in board games.

## Variants/Lineage

- **Perfect information games**: both players can see the complete game state.
  - **[[Stockfish]]**: the strongest open-source chess engine, based on alpha-beta search + NNUE neural network evaluation, with an Elo above 3500.
  - **AlphaZero / Leela Chess Zero**: self-play reinforcement learning + MCTS, requiring no hand-crafted features and offering strong generalization.
- **Imperfect information games**: players hold private information (hand cards, dice values, etc.), and the classic solution method is CFR (Counterfactual Regret Minimization).
  - **[[OpenSpiel]]** (DeepMind): a unified framework for a variety of game environments and algorithms, supporting imperfect information games such as poker and mahjong, and also covering perfect information games.
- **Real-time strategy (RTS)**: such as StarCraft II (AlphaStar), with high decision frequency and a continuous state space, representing a harder direction of extension.

## vs.

- **vs. [[Robot Manipulation]]**: in Boardgame Robot, Game AI is the decision layer (what to do) and Robot Manipulation is the execution layer (how to do it); the two are decoupled through an interface and can each be upgraded independently.
- **vs. [[Reinforcement Learning from Verifiable Rewards]]**: RLVR is a training paradigm that applies RL to LLM reasoning (e.g., [[DeepSeek-R1]]); self-play RL in board game AI is its spiritual predecessor, but the two target different systems (discrete games vs. language models).
- **vs. [[World Model]]**: MCTS tree search in board game AI is in a sense an explicit World Model (with the exact game rules as the transition function), whereas a learned World Model implicitly learns the dynamics from data.

## Related

- [[Stockfish]]
- [[OpenSpiel]]
- [[Pick and Place]]
- [[Robot Manipulation]]
- [[Full-Stack Robotics]]
- [[Reinforcement Learning from Verifiable Rewards]]
- [[World Model]]
- [[ROS2]]
- [[xArm 6]]
- [[YOLOv8]]
- [[Intel RealSense D435i]]

## Appears in

- [[Boardgame Robot Arm Plan]]
