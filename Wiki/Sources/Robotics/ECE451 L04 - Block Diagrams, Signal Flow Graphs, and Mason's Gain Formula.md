---
type: source
domains: [Robotics]
source_path: "[[lecture_04_block_diagrams_signal_flow_graphs]]"
authors: UIC ECE 451 handwritten class notes (author unconfirmed; not Ning Jin's LaTeX lecture notes)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 04 (Notes02M)
date: 2026-08-31
aliases: [ECE451 Lecture 04, Notes02M]
tags: [course, control-systems, block-diagram, signal-flow-graph, masons-rule, transfer-function, lecture]
updated: 2026-09-05
---

## TL;DR

ECE 451 Lecture 4 (Monday of week 2). The first three lectures dealt with **one** system (equations → transform → transfer function → time domain); this lecture changes the question: **a real system is a bunch of subsystems pieced together; given how they are connected, how do you find the overall $Y/X$**. It gives two equivalent languages ([[Block Diagram|block diagrams]] and [[Signal Flow Graph|signal flow graphs]]) and one formula (Mason's gain formula), together with two worked examples deliberately set up as a contrast.

## Key contributions / claims

- **A block diagram has only two parts**: transfer function blocks and **signed** summing junctions (plus the constant gain triangle). The lecture notes explicitly write "2 parts". A branch point only copies the signal and is not a part.
- **$1/s$ is the primitive of this language**; the lecture notes write "the simplest form of $G(s)$ is $\frac1s$". ⚠️ The side annotation $(d/dt)$ contradicts the parenthetical note that immediately follows — $1/s$ is an **integrator**, while $s$ is differentiation; the reasonable reading is that "$1/s$ is the inverse of $d/dt$" was written in haste with words dropped (the three expressions that follow are all correct). **Why the primitive is integration rather than differentiation** is not answered in the lecture notes; the vault note adds four reasons: an integrator is realizable (op-amp + capacitor) · an ideal differentiator cannot be physically built and amplifies noise (this is also why the D term of PID must be paired with a low-pass filter) · the history of analog computers · **each integrator output is a state variable**, leading straight to weeks 10–12.
- **Unity negative feedback $\Rightarrow\frac{Y}{X}=\frac{G}{1+G}$**; the lecture notes derive only this case. **The general form $\frac{G}{1+GH}$ and the positive feedback form $\frac{G}{1-GH}$ are not written there, but are needed on the exam** (added in the vault note).
- **Mason turns "reduction" into "counting"**: count the forward paths → count the loops → find the combinations of non-touching loops. The price is three pitfalls: the non-touching condition in $\Delta$, the definition of $\Delta_k$, and the fact that the formula **can only be used between a source node and an output node**.
- **Of the two worked examples, one is the positive case and one the negative, evidently a contrast by design**: in Ex1 the bridging branch $3$ lands **inside a loop** ($\Delta_1=1$); in Ex2 the bridging branch $5$ lands on the **output node**, so path 1 does not touch $L_3$ and $\Delta_1=1+\frac4s\ne1$ — **this is the easiest place to go wrong in this lecture**.
- **The final answers to both worked examples in the lecture notes are correct** ($\frac{3s^2+1}{s^2+4s}$ and $\frac{5s^2+20s+1}{s^3+5s^2+12s}$); the vault note solves each one independently from scratch by **eliminating variables from the node equations**, and they agree term by term ✅.

## Teaching signals worth noting

- ⚠️ **The definition of $\Delta$ in the lecture notes omits "non-touching"** (it only says "2 of loopgain"). The author applies it correctly in Ex2 (taking only the single pair of non-touching loops), so this is an omission in transcription rather than a conceptual error — **but copying that line verbatim when solving problems is guaranteed to give wrong results**: including the two extra terms $L_1L_2$ and $L_2L_3$ makes the answer completely wrong.
- ⚠️ **Textbook gap**: **the main text of [CT] 7ed has no Mason formula**; §3.2.3 is only three lines and defers the whole topic to online Appendix W3.2.3. This is exactly why he separately hands out a **Kuo 9ed table** (`reference/Table - SFG and Mason's Gain Formula`) and marks "in Canvas" in red on p.3. **[CT] demoting Mason shows that mainstream teaching already treats it as optional, but he specifically distributes material on it and specifically works two examples ⟹ he is going to test it. Do not allocate effort according to [CT]'s weighting.**
- **Three free checks** (added in the vault note; the lecture notes do not do them): `deg`(denominator) = number of $1/s$ blocks in the diagram · $H(\infty)$ = gain of the path that bypasses all integrators · relative degree = number of integrators traversed by the shortest forward path. $H(\infty)=3$ in Ex1 and relative degree 1 in Ex2 both check out on the spot.
- ⚠️ **Ink color**: blue pen on white paper throughout; the red on p.3 **is not pen but a digital Ink annotation** — 23 red Ink annotation strokes inside the PDF, timestamped **2026-09-01 06:08–06:09**, that is, added the morning after scanning. **The annotator is unconfirmed.**

## Related items

- Concepts: [[Block Diagram]] (the three connection types and the closed-loop formulas; canonical page newly created by this ingest) · [[Signal Flow Graph]] (Mason's formula; canonical page newly created by this ingest) · [[Linear Time-Invariant System]] (still LTI after interconnection; a $1/s$ chain is the state equation) · [[Laplace Transform]] (block diagram algebra holds on the premise of zero initial conditions) · [[BIBO Stability]] (both Ex1 and Ex2 have a pole at the origin ⟹ only marginally stable)
- The source itself is a **scan with no text layer** (Canon iR-ADV 6870, 2026-08-31 13:48, that is, the same day after class); `pdftotext` returns 5 bytes. The raw note is its only searchable form in the vault, and the topology of the diagrams was reconstructed by the note.

## Related sources

- [[ECE451 L02 - Laplace Transform, Partial Fractions, and Transfer Functions]] —— That one answers "where does the $H$ of one system come from"; this lecture answers "where does the $H$ of a bunch of systems pieced together come from".
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] —— The immediately following lecture. The denominator obtained by reduction in this lecture is exactly the object whose stability is assessed there; $1+GH=0$ and Mason's $\Delta$ are the same polynomial.
- [[QE Control Systems|QE Control Systems (2024–2026)]] —— All three Category A problems open with block diagram reduction; Mason's formula can be used as a second route that gets the result in one pass.

> For details see the original: [[lecture_04_block_diagrams_signal_flow_graphs]] in the vault (includes a page-by-page transcription, reconstruction of the topology of both worked examples and independent verification via node equations, four supplementary sections, and open questions).
