---
type: entity
category: person
aliases:
  - Jürgen Schmidhuber
  - Juergen Schmidhuber
  - Schmidhuber
domains:
  - Surgery Robotics
  - Robotics
tags: []
updated: 2026-06-23
sources: 2
---

A pioneer of deep learning, co-inventor of LSTM, and head of the Swiss AI lab IDSIA / NNAISENSE. His line of work on **RNN world model + controller** from 1990 to 2015 (including the 1990 "Making the World Differentiable") is the theoretical origin of the [[World Model]] paradigm: [[World Models (Ha & Schmidhuber)|World Models (2018)]] describes itself as a distillation of this series of concepts and a modern experimental validation of them.

## Key facts

- **RNN world model + controller**: the first to propose the parent architecture in which "one RNN serves as a world model that predicts the environment, another network serves as the controller, and the two interact and are optimized differentiably" (Fig.20/21 of the World Models paper are his hand-drawn diagrams from 1990).
- **Curiosity-driven exploration**: using the prediction model's error as intrinsic motivation, which is the intellectual source of later model-based exploration.
- **LSTM** (with Hochreiter, 1997): the M in World Models ([[Mixture Density Network (MDN-RNN)|MDN-RNN]]) uses an LSTM as its backbone.

## Related

- [[David Ha]] — co-author of World Models
- [[World Model]] — his 1990–2015 work is its theoretical origin
- [[Mixture Density Network (MDN-RNN)]] — built on his LSTM
- [[Recurrent State Space Model (RSSM)]] — the modern successor of the RNN world model
- [[Dreamer]] — a subsequent implementation of the latent imagination line of work

## Appears in

- [[World Models (Ha & Schmidhuber)]]
