---
type: source
domains: [Robotics]
source_path: "[[lecture_14_adding_poles_zeros_lead_lag_compensation]]"
authors: Ning Jin (UIC)
venue: ECE 451 Principles of Modern Control, 2026 Fall — Lecture 14 (Notes06W)
date: 2026-09-30
aliases: [ECE451 Lecture 14, Notes06W]
tags: [course, control-systems, root-locus, lead-compensator, lag-compensator, asymptotes, compensation, lecture]
updated: 2026-10-05
---

## TL;DR

ECE 451 Lecture 14 (week 6 Wednesday, 5 pages of handwritten scans, blank paper with no annotations). **The first lecture in this course that "covers only qualitative conclusions, without a single number in the whole lecture"**, and also the turning point from "drawing the [[Root Locus|root locus]]" to "designing with the root locus". Two pages of diagrams answer one question: **how does a root locus change when you add a pole / add a zero to it** — adding a pole raises $n-m\uparrow$ and pushes toward instability, adding a zero lowers $n-m\downarrow$ and pulls toward stability; so "if you want stability, you need a zero", but a pure zero cannot be physically built, so a far-away pole must be added back, and this is the [[Lead-Lag Compensation|lead compensator]]. The last page gives his own reformulation of the criterion: **lead ⟹ the asymptote center moves left, lag ⟹ it moves right**.

## Key Contributions / Claims

- **There is only one formula behind the eight diagrams on p.1–p.2**: $\theta_{\min}=\frac{180°}{n-m}$ (the smallest positive asymptote angle of the [[Root Locus]]). In the whole lecture he wrote only two numbers, $60°$ and $45°$, which are exactly $\frac{180}3$ and $\frac{180}4$. It can be written as a strict version of the criterion: **$n-m\ge3$ ⟹ there is necessarily an asymptote angle falling in $(-90°,90°)$ ⟹ there exists a $K$ that makes the closed loop unstable**; $n-m=2$ is the borderline case (the asymptotes are vertical, so you have to look at the center $\sigma_A$).
- **The compensator definition matches [CT] Eq. (5.70) verbatim**: $D(s)=\frac{s+z}{s+p}$, $|z|<|p|$ is lead, $|z|>|p|$ is lag. This time there is none of his usual "board shorthand trap".
- ⭐ **The "first try" on p.3, $D=s+3$ with $G=\frac1{s(s+2)}$, is Example 2 of [[ECE451 L10 - Intro to Root Locus - Closed-Loop Pole Migration with K and Open-Loop Zero Attraction|L10]] completely unchanged** — same plant, same zero, same circle (center $-3$, radius $\sqrt3$, recomputed $K$ by $K$, agreeing to four decimal places). The statement recorded in the L10 card, "this is just [[PID Control|PD control]]" (at the time a note supplement, not said in the original), **was covered by him in person three lectures later**, and he presented it precisely in the order "first add a pure zero, then add the pole back". This is the second time, after [[ECE451 L13 - Breakaway Point Correction, Departure and Arrival Angles by Hand|L13]], that a "note supplement was confirmed by the lecturer" — ⚠️ but what was confirmed this time is the **narrative** rather than a **number**, so the reliability is one notch lower: the supplement itself came from the same thread in [CT] §5.4.1 and was not an independent inference.
- **He rewrote the textbook's qualitative statement into a computable number**: [CT] only says that a zero will "move the locus to the left", while he recast it as the displacement of the asymptote center. It can be proved in one line: the compensator does not change $n-m$, so $\Delta\sigma_A=\frac{z-p}{n-m}$, negative for lead and positive for lag. **This reuses exactly the centroid formula already practiced in [[HW4]] Q4.**
- ⚠️ **But this conclusion is only directional**: $\sigma_A$ determines the asymptotes, not the dominant poles. When recomputing $D=\frac{s+3}{s+10}$, $\sigma_A=-4.5$, but the slowest closed-loop pole as $K\to\infty$ stops at the **compensator zero $-3$** ($-3.056$ at $K=400$) — this is the real reason for [CT]'s advice that "the zero should be placed near the target $\omega_n$".
- ⚠️ **He did not explain the purpose of the lag compensator** (raising $K_v$, see [[System Type]]); p.4 only shows that it pushes $\sigma_A$ to the right, which makes it sound purely harmful. Supplementary calculations give the truth: the textbook-style $\frac{s+0.1}{s+0.01}$ moves $\sigma_A$ only from $-1$ to $-0.955$, and the dominant complex poles barely move ($-0.95$ vs $-1$), at the cost of one extra slow pole at $\approx-0.10$ (hugging the zero, with a small residue); whereas the aggressive $\frac{s+1}{s+0.1}$ drives the real part of the dominant poles from $-1$ to $-0.18$, **destroying the dynamics**. Both have the same $D(0)=z/p=10$ ⟹ **lag must be placed close to the origin; this is not a matter of style.**
- **Exam signal**: **not a single question in [[HW5]] tested** the content of this lecture (all three HW5 questions correspond to L12/L13 and [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters|L15]]). ⟹ Compensators take over from departure angles as the new highest-risk item of "a whole lecture on it, zero practice in the homework".

## Topics Involved

- Concepts: [[Lead-Lag Compensation]] (this lecture is its first appearance in this course) · [[Root Locus]] (asymptote angle and center upgraded from "sketching rules" to "design criteria") · [[PID Control]] (lead ≈ PD, lag ≈ PI; also fills in what L09 did not say, that "an ideal D term cannot be built") · [[System Type]] (the true purpose of the lag compensator, which he did not cover)
- Not covered: the numerical design procedure for compensators (not a word on [CT] §5.4.1's "place the zero near the target $\omega_n$ and the pole 5–20 times farther away") · notch compensation ([CT] §5.4.3) · the frequency-domain origin of phase lead/lag (Ch6) · the magnitude condition $|K|=1/|G(s_1)|$ (missing for four consecutive lectures since L11)

## Related sources

- [[ECE451 L10 - Intro to Root Locus - Closed-Loop Pole Migration with K and Open-Loop Zero Attraction]] — **the "first try" on p.3 is its Example 2**; the circle and the "this is PD" in that card were covered by the lecturer himself in this lecture.
- [[ECE451 L15 - Root Locus Design - Stable Gain, K for a Given Zeta, Two Parameters]] — **the next lecture, the complementary other half**: this lecture is entirely qualitative with zero numbers, L15 is entirely quantitative with six pages of calculations. Only the two lectures together make one complete root locus design; the "lag improves steady state" not covered in this lecture is exactly the cure for the 31% steady-state error in L15 §2.6.
- [[ECE451 L09 - PID Control and Ziegler–Nichols Tuning]] — lead ≈ PD, lag ≈ PI; L09 said the D term "adds damping", and this lecture gives the root locus view of it.
- [[ECE451 L11 - Root Locus Rules - Real-Axis Segments, Angle Condition, Axis Crossings, Breakaway Points]] — the source of the asymptotes $iA+\frac A2$.
- Textbook provenance: [CT] *Feedback Control of Dynamic Systems* 7th ed §5.4 (book pages 264–271), Eq. (5.70), Fig. 5.21–5.23, the `rltool(sysG,sysD)` call. He replaced the textbook's plant $\frac1{s(s+1)}$/zero $-2$ with his own $\frac1{s(s+2)}$/zero $-3$ from L10.

> For details, see the original: [[lecture_14_adding_poles_zeros_lead_lag_compensation]] in the vault (page-by-page transcription, the derivation unifying the eight diagrams through $\theta_{\min}$, the one-line proof of $\Delta\sigma_A$, the table of centroids and closed-loop poles for five lead/lag worked examples, the three qualifications on "what can be guaranteed/what cannot be guaranteed", six free checks, and the exam risk table).
