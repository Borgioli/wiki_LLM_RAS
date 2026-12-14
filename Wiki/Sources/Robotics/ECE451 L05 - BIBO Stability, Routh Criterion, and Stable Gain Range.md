---
type: source
domains: [Robotics]
source_path: "[[lecture_05_stability_bibo_routh]]"
authors: UIC ECE 451 handwritten class notes (author unconfirmed; not Ning Jin's LaTeX lecture notes)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 05 (Notes02W)
date: 2026-09-02
aliases: [ECE451 Lecture 05, ECE 451 Lecture 5, Notes02W]
tags: [course, control-systems, stability, bibo, routh-hurwitz, pole-location, gain-range, lecture]
updated: 2026-09-05
---

## TL;DR

ECE 451 Lecture 5 (week 2, Wednesday). The first four lectures wrote systems as $H(s)$; this one asks **the first real yes-or-no question**: given $H(s)$, will it blow up on its own? And if it contains an adjustable gain $K$, over what range of $K$ does it not blow up? The chain is "[[BIBO Stability|BIBO definition]] → s-plane pole criterion → [[Routh-Hurwitz Criterion|Routh criterion]] → stabilizing gain range", and that last link is precisely the entry point to [[Root Locus|root locus]] in weeks 4–9.

## Key Contributions / Claims

- **Stability is a property of the system itself, independent of the input**. Throughout the derivation, the poles contributed by the input $x(t)$ are discarded ("they are bounded if $x(t)$ is bounded"), and **only the poles of $G(s)$ determine whether the system is stable**. This is the whole point of the lecture.
- **Three-way split of the s-plane**: all poles with negative real parts ⟺ BIBO stable; any pole with a positive real part ⟹ unstable; everything else is marginal.
- **The real value of Routh is not that it is "faster", but that it "works even with parameters"**. The roots of $s^4+3s^3+5s^2+7s+10$ cannot be found by hand, but a 5-row Routh table gives the answer; when the coefficients contain $K$, the table is built in the same way, so "over what range of $K$ is it stable" becomes an algebraic inequality.
- **The final answers to both worked examples in the handout are correct**. The first column of the Routh table on p.3, $[1,3,\frac83,-\frac{17}4,10]$, agrees entry by entry with an independent reconstruction; "2 sign changes ⟹ 2 right-half-plane poles" was independently confirmed by **direct numerical root finding** (the roots are $0.2156\pm1.5777j$ and $-1.7156\pm1.0002j$, exactly two with positive real parts) ✅. The $K$ example on p.5 and the pole expressions also agree term by term.
- **Time-domain reading of unity feedback around $\frac{K}{s(s+4)}$** (added in the note; the handout stops at "stable for $K>0$"): closed loop $s^2+4s+K$ ⟹ $\sigma=2$ is **independent of $K$**, $\omega_n=\sqrt K$, $\zeta=2/\sqrt K$. Three conclusions: **$t_s$ does not change with $K$ at all** ($\sigma$ is locked by the $4s$ of the plant, and $K$ only pushes the imaginary part) · **the larger $K$, the larger the overshoot** (53% at $K=104$) · as $K$ increases, the two real poles meet at $-2$ and then separate along the vertical line $\mathrm{Re}=-2$ — **that vertical line is the root locus of this system**.

## Teaching Signals Worth Noting

- ⚠️ **The "⟺ negative real part" reasoning in the last line of p.1 of the handout has a hole**: $y$ bounded $\iff e^{p_it}$ bounded $\iff p_i$ has a negative real part — for the imaginary-axis direction, the resonance counterexample is missing (if the input frequency equals the frequency of an imaginary-axis pole, $t\sin\omega t$ appears in the output). This does not affect the examples, but **the criterion must be stated with the strict open left half-plane** $\mathrm{Re}\,p_i<0$.
- ⚠️ **One conclusion on p.6 of the handout is written incorrectly**: "a 0 appears in the first column ⟹ there are poles on the imaginary axis" conflates two different cases (leading element 0 but the row not entirely 0 ⟹ use the $\epsilon$ method or $s\to1/s$, and there are **not necessarily** imaginary-axis poles, as counterexamples show; only an entirely zero row corresponds to symmetric roots ⟹ auxiliary polynomial). **Copying it into an exam answer would be wrong.** The canonical page [[Routh-Hurwitz Criterion]] states both cases correctly.
- ⚠️ **The handout does not distinguish the two terms for marginal behavior**: marginally stable (simple imaginary-axis poles, constant-amplitude oscillation) and marginally unstable (repeated imaginary-axis roots, $t\sin\omega t$ diverges). **Neither is BIBO stable** — when asked "is it BIBO stable?", the answer is no whenever there are poles on the imaginary axis. This is the definitional ambiguity most likely to cost points.
- **Spend 5 seconds screening with the necessary condition first** (added in the note): the coefficients of a stable polynomial must all have the same sign, with no missing terms. **The example in this handout is a ready-made counterexample of "satisfies it but is unstable"** ($1,3,5,7,10$ are all positive, yet there are two right-half-plane poles) — "all coefficients are positive, so it is stable" is a standard trap.
- **A common mistake when reading the table**: what is counted is the **number of sign changes between adjacent elements**, not the number of negative elements. This example has only one negative element but contributes two sign changes.
- 📄 The whole document is blue pen on green paper with **no digital annotations** (the `/Annot` count in the PDF is 0), unlike the 23 red Ink annotations in [[ECE451 L04 - Block Diagrams, Signal Flow Graphs, and Mason's Gain Formula|Lecture 4]].

## Related Topics

- Concepts: [[BIBO Stability]] (the center of this lecture; its canonical page was newly created by this ingest) · [[Routh-Hurwitz Criterion]] (the algorithmic side; the two special cases in this lecture, the $\epsilon$ method and the auxiliary polynomial, are stated correctly on that page) · [[Root Locus]] (the $K>0$ question is its entry point; the vertical-line locus has already been drawn in the note) · [[Block Diagram]] (the closed-loop denominator is $1+GH=0$) · [[Second-Order System]] / [[Transient Response Specifications]] (the $K$–overshoot–settling time table in §4.5) · [[Linear Time-Invariant System]] · [[Laplace Transform]]
- The source itself is a **scan with no text layer** (Canon iR-ADV 6870, 2026-09-02 13:30:56 CDT, i.e. the same day as the class), and `pdftotext` returns 0 bytes. The raw note is its only searchable form in the vault.

## Related sources

- [[ECE451 L04 - Block Diagrams, Signal Flow Graphs, and Mason's Gain Formula]] — the denominator obtained by simplification in the previous lecture is exactly what this lecture tests for stability.
- [[ECE451 L06 - Step Response Time-Domain Specs and the Second-Order Prototype]] — the next lecture. **This lecture answers "is it stable"; that one answers "how good is the stability"**; the table of $K$ versus overshoot in §4.5 uses exactly the four formulas from that lecture.
- [[ECE451 L01 - Describing Systems with Differential and Difference Equations]] — the $|a|<1$ in the credit card example is a discrete first-order instance of the same criterion.
- [[QE Control Systems|QE Control Systems (2024)]] — Problem 1 directly tests the auxiliary polynomial and $0<K<10$, and is a practical refutation of the incorrect conclusion in this lecture.

> For details, see the original: [[lecture_05_stability_bibo_routh]] in the vault (includes a page-by-page transcription, an entry-by-entry recomputation of the Routh table reconciled against direct root finding, five supplementary sections, and seven open issues).
