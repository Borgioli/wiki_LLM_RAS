---
type: source
domains: [Surgery Robotics]
source_path: "[[Notes_Surgical Data Science - Enabling Next-Generation Surgery]]"
authors: Lena Maier-Hein, Swaroop Vedula, Stefanie Speidel, Nassir Navab, Ron Kikinis, ..., Russell Taylor, Gregory D. Hager, Pierre Jannin (25 authors)
venue: "arXiv preprint 1701.06482 (2017); published version Nature Biomedical Engineering 1, 691–696 (2017)"
date: 2017-01-23
tags: [surgical-data-science, survey, vision-paper, plwm-background, context-aware-assistance, surgical-workflow, clinical-translation]
updated: 2026-07-23
aliases: [SDS, Surgical Data Science, Surgical Data Science (paper), Surgical Data Science for Next-Generation Interventions]
---
> This card is the source card for the **foundational vision paper** (Maier-Hein et al. 2017); for the **concept page** on the field of "Surgical Data Science" as a reusable concept, see [[Surgical Data Science]] (Concepts/).

## TL;DR

A 2017 consensus/vision paper that **names, delimits, and sets out the agenda for the interdisciplinary direction of "surgical data science"** (establishing SDS as a new discipline, rather than equating all of "surgical AI" with SDS). Twenty-five researchers from institutions including DKFZ, [[Johns Hopkins University]], Strasbourg, and Imperial jointly proposed the new discipline of **Surgical Data Science (SDS)**, with a consensus definition: an emerging science that aims to improve the quality and value of interventional healthcare through the capturing / organization / analysis / **modeling** of data. At its core is a paradigm shift: surgery moving from an "artisanal craft based on individual experience" to "objective decision-making based on large-scale data" (implicit→explicit, subjective→objective, qualitative→quantitative). The paper defines four categories of data (patient / effectors / sensors / domain knowledge), three major applications (decision support / context-aware assistance / surgical training), two major challenges (data availability, analysis of heterogeneous multimodal data), and a roadmap. It has no experiments and no methods; its value lies in **framing the problem space**: later work on surgical workflow/phase recognition, surgical world models, and surgical VLA are all branches of this blueprint.

## Key contributions / claims

- **Naming is itself a contribution**: it gave surgical data science a name + consensus definition + roadmap, and serves as the field-level charter/root node for many later subfields (including world models, VLA, and workflow recognition)
- Defines the perception → **modeling** → decision problem chain — PLWM/world models sit squarely in the middle modeling stage and directly serve context-aware assistance (predicting remaining duration, phase recognition, anticipating needs)
- Identified early on the three hardest nuts to crack, which remain the most painful today: costly data acquisition/annotation, privacy and regulation, and difficulty of clinical translation — that is, the reasons why surgical synthetic data/world models later came to exist
- Insists on clinical translation as the end goal, and holds that the bottlenecks of SDS are both technical and institutional (registry / ontology / career paths)

## Involves

- Entities: [[Lena Maier-Hein]] (first author) · [[Gregory Hager]] and [[Pierre Jannin]] (joint co-senior authors) · [[Russell Taylor]] · [[Swaroop Vedula]] (co-author) · [[Imperial College London]] ([[Hamlyn Centre]], co-affiliated institution) · [[LCSR (Laboratory for Computational Sensing and Robotics)]] · [[Johns Hopkins University]] · [[Nicolas Padoy]] (co-author · workflow recognition [17]) · [[Intuitive Surgical]] (robotic surgery ecosystem)
- Concepts: [[Surgical Data Science]] · [[Surgical Phase Recognition]] · [[Surgical Anticipation]] · [[World Model]] · [[Levels of Autonomy (LASR)]]

## Related sources

- [[Cosmos-H-Surgical]] — a contemporary realization of this paper's modeling vision in video world models (generating "dream" data to supplement real data, labeling actions by inverse inference, training surgical policies)
- [[EndoNet (Cholec80)]] · [[CholecT50 (Data Splits and Metrics)]] · [[SurgToolLoc (SurgVU Challenges)]] — surgical datasets/benchmarks spurred by the data availability bottleneck that this paper calls out (ingested in the same batch)
- [[SurgFUTR]] · [[Predictive Latent Models for Deformable Surgical Scene Dynamics (Source Card)]] · [[Background Roadmap - PLWM Getting-Started Roadmap]]

> See the original text for details.
> Frozen (codex review + PDF verification, 2026-07-23).
</content>
