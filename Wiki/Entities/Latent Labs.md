---
type: entity
category: org
aliases: [Latent Labs]
domains: [Interview Prep]
tags: [entity, ai-for-bio, de-novo-protein, protein-design, platform]
updated: 2026-06-26
sources: 1
---
A London / San Francisco company founded in 2022–23 by Simon Kohl, a co-lead on DeepMind's AlphaFold2. Its flagships, **Latent-X / Latent-X2**, are atom-level frontier models for generating protein binders, delivered through a free web platform plus a paid API. Among the nine companies, it is the clearest "sell models, not drugs" player.

## Key facts
- **Founder**: Simon Kohl (former DeepMind AlphaFold2 senior scientist + co-lead of the protein design team); shares the DeepMind / [[AlphaFold]] lineage with [[Isomorphic Labs]] but has the opposite business model.
- **Latent-X** (arxiv 2507.19375, 2025-07): an atom-level frontier model that co-samples the sequences and structures of binder + target jointly, directly modeling non-covalent interactions; launch modalities were macrocyclic peptides + mini-binders; the first version used only public data (PDB + AFDB). On benchmarks, its mini-binder / macrocycle hit rates beat [[RFdiffusion]] / AlphaProteo in multiple cases and it is ~10× faster (though not SOTA on everything).
- **Latent-Y** (2026-03): an autonomous AI agent built on top of Latent-X2; a single prompt → a complete antibody design campaign (67% target-level hit rate, 56× expert speedup).
- **Business model**: free web tier + paid API + partnerships, explicitly positioned against the in-house pipeline route of [[Xaira Therapeutics]] / [[Isomorphic Labs]]. Raised $50M ($40M Series A / 2025-02); ⚠️ Dario Amodei appears in the list of subsequent backers (not Series A).

## Related
- [[AlphaFold]] · [[De Novo Protein Design]] · [[Drug Discovery]] · [[RFdiffusion]] (benchmark comparison baseline)
- [[Isomorphic Labs]] — same DeepMind lineage, platform vs in-house development comparison
- [[Inceptive]] — opposite in modality / business / data strategy

## Appears in
- [[AI for Bio 9 Companies Research]]
