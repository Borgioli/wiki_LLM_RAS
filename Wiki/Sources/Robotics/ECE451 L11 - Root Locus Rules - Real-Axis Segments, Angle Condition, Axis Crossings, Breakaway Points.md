---
type: source
domains: [Robotics]
source_path: "[[lecture_11_root_locus_rules_realaxis_angle_marginal]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 11 (Notes05W)
date: 2026-09-23
aliases: [ECE451 Lecture 11, ECE 451 Lecture 11, Notes05W]
tags: [course, control-systems, root-locus, angle-condition, marginal-points, breakaway-point, routh, lecture]
updated: 2026-09-28
---

## TL;DR

ECE 451 Lecture 11 (Wednesday of week 5, 6 pages of scanned handwriting). The [[ECE451 L10 - Intro to Root Locus - Closed-Loop Pole Migration with K and Open-Loop Zero Attraction|previous lecture]] gave only intuition and no rules; this lecture gives the rules, and only the three that hand calculation really needs -- in his own numbering, **7 real-axis segments · 8 angle condition · 9 imaginary-axis crossings**, plus a proof on the last page that **breakaway point = repeated root of the characteristic equation**. The running example $G=\frac{K_0}{(s+2)(s+3)(s+4)}$ is third order and its roots cannot be solved for by hand, **which is the answer to "why do we need rules"**. The imaginary-axis crossings are $\omega=\pm\sqrt{26}$, $KK_0=210$; in class he computed them in two ways (substituting $s=j\omega$ and separating real and imaginary parts / a row of the [[Routh-Hurwitz Criterion|Routh]] array becoming zero) and the results agreed.

## Key Contributions / Claims

- **The angle condition is the only principle; everything else is a corollary**: $1+KG=0\Rightarrow G=-\frac1K$, and for $K>0$ the right-hand side is a negative real number ⟹ $\sum\angle(s-z_i)-\sum\angle(s-p_j)=180°$. The "odd number" rule for real-axis segments is just this condition applied on the real axis (each pole or zero to the right contributes $180°$, and conjugate pairs cancel).
- **His method for imaginary-axis crossings does not use Routh**: substitute $s=j\omega$ into $D+KN=0$, and solve the two equations, one for the real part and one for the imaginary part, for $(\omega,K)$. In this example the imaginary part contains only $\omega$, so it takes one table fewer than Routh; the $\omega=0$ branch gives $K<0$, which belongs to the complementary locus and must be discarded.
- **Proof for the breakaway point** (last page): $f=(x-a)^2p$ ⟹ $a$ is a root of both $f$ and $f'$; $f=(x-a)p$ (simple root) ⟹ $f'(a)=p(a)\neq0$. The two halves together show that $f'$ picks out exactly the repeated roots -- this is the basis for "solving $D+KN$ simultaneously with its derivative" (his red-pen formulation in [[Table]] §7.5), and this formulation **also gives the value of $K$ at that point for free**.
- ⚠️ **His mnemonic for real-axis segments is conditional**: "the segment starting from the leftmost pole belongs to $K>0$" holds only when $n+m$ is odd. A counterexample is $\frac{1}{(s+1)(s+2)}$ (i.e., Example 1 of L10) -- §1.2 of the note gives the counterexample and switches to the textbook rule "an odd number of poles and zeros to the right".
- ⚠️ **His numbers 7/8/9 are not the row numbers of Kuo's table** (in the table they are 6/7/8), and **there are no lecture notes at all for his rules 1-6** (L10 has only two examples): for their content, [[Table]] §7 is authoritative, and the only thing missing is his blackboard version.
- ✅ Recalculation in the note: the breakaway point was not computed in the original, so it is added here: $s=-3+\frac{\sqrt3}{3}=-2.4226$, $KK_0=\frac{2\sqrt3}{9}=0.3849$ (the other candidate, $-3.5774$, corresponds to $K<0$, lies on the complementary locus, and is filtered out); the imaginary-axis crossings are independently reconciled with the Routh auxiliary polynomial; the sum of the roots is always $-9$, which can serve as a sanity check that takes only seconds.

## Related Topics

- Concepts: [[Root Locus]] (rule level) · [[Routh-Hurwitz Criterion]] (imaginary-axis crossing = upper bound on the stable gain, $KK_0<210$) · [[BIBO Stability]]
- Not covered: the magnitude condition $|K|=1/|G(s_1)|$, a systematic treatment of the $K<0$ complementary locus, and the angle rule for the $2q$ equally spaced rays at a repeated root.

## Related sources

- [[ECE451 L10 - Intro to Root Locus - Closed-Loop Pole Migration with K and Open-Loop Zero Attraction]] -- **previous lecture**: its two second-order examples can be checked with the rules from this lecture; the example in this lecture is third order, and its roots cannot be solved for by hand.
- [[ECE451 L12 - Pole Departure Angles and Complex Pole Examples]] -- **next lecture**: departure angles are obtained by taking the limit $s\to p_0$ in the angle condition; the two methods from this lecture are run again on an example with complex poles and zeros.
- [[ECE451 L05 - BIBO Stability, Routh Criterion, and Stable Gain Range]] -- the $K$ at which the root locus crosses the imaginary axis **is** the stable gain boundary from that lecture; this lecture demonstrates in class that the two approaches give the same solution.
- [[QE Control Systems|QE Control Systems (2024)]] -- Problem 1 calls for exactly this set of rules, and poses them as derivation questions (why real-axis segments follow the odd-number rule, where the angle condition comes from).

> For details, see the original: [[lecture_11_root_locus_rules_realaxis_angle_marginal]] in the vault (page-by-page transcription, mnemonic counterexample, all four items of the worked example computed, Routh reconciliation, repeated-root proof, six free checks, predicted exam topics, and comparison with HW4).
