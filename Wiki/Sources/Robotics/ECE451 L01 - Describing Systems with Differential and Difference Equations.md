---
type: source
domains: [Robotics]
source_path: "[[lecture_01_systems_and_state_variables]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 01
date: 2026-08-24
aliases: [ECE451 Lecture 01, ECE 451 Lecture 1]
tags: [course, control-systems, state-space, difference-equation, lecture]
updated: 2026-09-05
---
## TL;DR

ECE 451, Lecture 1. It makes just one point: **the same system can be written down in two equivalent ways** — a single high-order **I/O equation**, or a set of first-order **state equations**. Three examples are laid out along the two axes of "continuous vs. discrete" and "linear vs. nonlinear": an RLC circuit (linear, continuous), a simple pendulum (nonlinear, continuous), and credit card minimum payments (linear, **discrete**), and **each one is given in both forms**.

## Key Contributions / Claims

- **[[Linear Time-Invariant System|State variables]] = the states of the independent energy-storage elements**, and their number = the system order. The circuit takes $i_L, i_R$; the pendulum takes $\theta, \dot\theta$; the credit card takes the balance before/after payment.
- **The two descriptions have the same characteristic polynomial** — the original lecture notes did not verify this, and the raw note fills it in: the circuit's $\det(sI-A) = s^2+\frac{1}{CR}s+\frac{1}{LC}$ agrees with the I/O equation. That is, **the eigenvalues of $A$ = the poles of the transfer function**, which is the foundation for later topics such as [[Pole Placement]] and [[Controllability]].
- **The pendulum is nonlinear** ($\sin x_1$ cannot be written as $A\mathbf{x}+Bu$), and its input is identically zero (an autonomous system). The raw note adds two linearizations: eigenvalues $\pm j\sqrt{g/l}$ at the hanging point (imaginary axis, constant-amplitude oscillation) and $\pm\sqrt{g/l}$ at the inverted point (includes a right-half-plane root, inherently unstable) — the latter is exactly why the inverted pendulum became the signature example of control courses.
- **The credit card example is a ready-made instance of the BIBO criterion**: the I/O equation is $y[n]=(1-p)(1+r)y[n-1]+(1-p)sp[n]$, with pole $a=(1-p)(1+r)$. By the [[BIBO Stability|discrete BIBO criterion]] ([[Linear Time-Invariant System]]), convergence $\iff |a|<1$, with critical point $p = 1-\frac{1}{1+r} \approx 1.96\%$ — **the minimum payment rate must exceed the monthly interest**. With the $p=4\%$ given in the lecture notes, $a=0.9792$, and it takes about **219 months ≈ 18 years** for the balance to decay to 1%.

## Teaching Signals Worth Noting

- **State equations in matrix form appear in the very first lecture**. The syllabus schedules State Space Design for weeks 10–12, but the teaching evidently steers toward state space from day one — the course is called "Principles of **Modern** Control".
- **Notation**: Jin uses square brackets $y[n]$; the assigned textbook, Franklin/Powell/Workman *Digital Control*, uses subscripts $u_k$. Two ways of writing the same object.

## Related Topics

- Concepts: [[Linear Time-Invariant System]] (canonical page, aliases include "state-space representation") · [[z-Transform]] (the unit-circle criterion $|a|<1$ in Example 3 comes from it) · [[Controllability]] (later) · [[Pole Placement]] (later)
- ⚠️ **Not the same thing** as [[State Space Model (SSM)]] — the latter refers to the Mamba family of linear recurrent sequence models. For disambiguation, see the `## vs.` section of [[Linear Time-Invariant System]].

## Related sources

- For the rest of the materials from the same course, see `Course/UIC-ECE451-Principles of Modern Control/` in the raw layer (syllabus, schedule, textbook PDF, self-made slides and quick-reference cards).
- [[QE Control Systems]] — 12 questions from three sittings of the control section of the ECE PhD qualifying exam. This lecture's "eigenvalues of $A$ = poles" is a prerequisite for its categories C and D (state-space analysis and design).

> For details, see the original: [[lecture_01_systems_and_state_variables]] in the vault (includes an example-by-example transcription, the filled-in intermediate derivations, and consistency checks).
