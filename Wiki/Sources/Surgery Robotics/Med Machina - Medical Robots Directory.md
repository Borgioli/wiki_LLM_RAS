---
type: source
aliases:
  - Med Machina
  - Medical Robots Directory
  - medmachina
domains: [Surgery Robotics]
source_path: "https://medmachina.github.io/"
authors: Med Machina (anonymously community-maintained, accepts PR submissions)
venue: "GitHub Pages directory site + open dataset (repository medmachina/medmachina.github.io, MIT)"
date: 2026-08-27
tags: [directory, database, regulatory, fda-510k, ce-mark, surgical-platform, industry-landscape, reference-resource]
updated: 2026-08-29
---

## TL;DR

**The only directly downloadable, structured "species catalog" in the field of surgical robotics**: **72 systems × 56 companies**, one JSON file per system (`public/robots/<id>.json`), with fields covering year of introduction, morphological tags, clinical specialties, **individual regulatory approvals** (289 records, each with agency / year / product code / original link), representative literature and images. Its value to this vault lies not in any single record but in the fact that **it provides the denominator**: the research thread has long revolved around three machines, [[dVRK (da Vinci Research Kit)|dVRK]] / [[da Vinci]] / [[Versius]], and this table is the first thing that lets judgments such as "first / only / mainstream" be checked against the whole population. **⚠️ Living resource**: all numbers on this card are a snapshot captured on **2026-08-27** and must be re-verified before use.

## Key Contributions / Claims

- **The morphological vocabulary is itself a contribution**. The tags are not topic labels but a set of **comparable axes for classifying devices**: teleoperation 36 · RAMIS 35 · multiport 23 · single patient cart 15 · haptics 15 · wristed instruments 13 · **mechanical RCM vs. software RCM** (see [[Remote Center of Motion (RCM)]]) · OEM components 8 · Commercial 44 · Retired 6. Cross-cutting questions such as "which platforms use software RCM" could previously only be answered by going through vendor websites one by one.
- **The regulatory data is per clearance, not per device**, which is the easiest thing to misread when using it. The 289 records cover only 43/72 systems, and **a single platform accumulates dozens of entries as its indications expand**: da Vinci Xi has 29, Zimmer ROSA 26, Stryker Mako 25, da Vinci SP 25, and the first-generation [[da Vinci]] 20 (2001–2024). [[Intuitive Surgical]] alone accounts for 113/289 = **39%**. The "number of 510(k)s" therefore measures **how actively indications are being expanded**, not installed base, and still less technical sophistication.
- **It is a regulatory map from a US perspective**: FDA 510(k) 254 · CE family 29 · FDA De Novo 4 · UKCA 1 · FDA IDE 1. NMPA / PMDA are effectively zero, even though China accounts for 6 of the companies by country and Japan and Korea for 5. **Do not use it to argue about the market-access landscape outside the US.**
- **The time distribution confirms that "the 2020s are when commercialization really took off"**: of the 59 systems with a year of introduction, **41 date from the 2020s** (2010s: 8 · 2000s: 7 · 1990s: 2 · 1987: 1 system). This gives an empirical handle on the "regulatory pathway" open question in the hub: for most systems, the route from benchtop demonstration to clinical deployment has only been completed in the last five years.
- **The specialty distribution is heavily concentrated in the three laparoscopic specialties**: abdominal 29 · gynecology 26 · urology 25, followed by a sharp drop to thoracic 12 · spine 7 · knee 6 · hip 5 · transoral 5 · bronchoscopy 3. This matches the indication sequence of [[Versius]] / [[da Vinci]], and also explains why surgical AI datasets ([[Cholec80]] / [[CholecT50]]) are overwhelmingly cholecystectomy.
- **[[dVRK (da Vinci Research Kit)|dVRK]] is listed separately in the table as a "machine"** (`dvrk_dvrk`, 2012, under the DVRK Consortium), with the tags `Research system · Open source · Open architecture · Autonomous motion`, and with both `regulatory` and `usages` empty. The table uses **structurally empty fields** to separate "research platforms" from "clinical platforms in service", which is exactly external corroboration of the dVRK / Versius division of labor on the [[Versius]] page.
- **On the company side it covers 19 countries** (US 17 · China 6 · France 5 · Korea 4 · Switzerland 4 · Canada 4 · UK 3), and places the OEM layer (KUKA, Stäubli, Force Dimension, Haption, Kinova) in the same table as complete-system manufacturers, making "who supplies whom" visible, which is rare. Vendors with multiple product lines: [[Intuitive Surgical|Intuitive]] 8 (all da Vinci generations + Ion) · [[Johnson & Johnson MedTech]] 3 ([[Ottava]] / Monarch Quest / Velys) · [[Medtronic]] 2 ([[Hugo RAS]] / Mazor) · MicroPort MedBot 2 ([[Toumai|Toumai]] / SkyWalker).
- **The `/links` page is a ready-to-reuse list of search entry points**: the three FDA databases 510(k) / PMA / De Novo, EU NANDO-EUDAMED, Japan's PMDA, Australia's TGA ARTG, China's NMPA, Brazil's ANVISA, as well as Google Patents / Lens.org / Espacenet / WIPO PATENTSCOPE. These have already been registered in the vault's [[Surgical Robotics Information Sources]].

## ⚠️ Data Quality and Usage Notes

- **The `body` field is not normalized** and must be unified before any script consumes it: `FDA denovo` / `FDA De Novo` coexist, and the three spellings `CE` / `CE mark` / `CE MDR` coexist. A direct `groupby` will split the same agency into multiple categories.
- **Descriptive coverage is incomplete**: **24 of the 72 systems have an empty `description`**; 36 have `publications`. An empty field does not mean there is no information about that machine, only that nobody has filled it in.
- **Not an authoritative source**; the author describes it as "spare-time, best-effort". Use it **as an index and denominator**; for any conclusion, trace back through `regulatory[].url` to the original FDA / company page before citing.
- The data can be fetched directly with `curl`: `https://medmachina.github.io/robots/<id>.json` via the site, or pull the whole of `public/robots/` from the repository. The repository also has JSON Schemas (`robots.schema.json` / `companies.schema.json`, Draft 2020-12) and validation scripts; field semantics are defined by the schema.

## Covers

- Entities (platforms): [[da Vinci]] · [[Versius]] · [[Hugo RAS]] · [[Ottava]] · [[Senhance]] · [[Dexter]] · [[hinotori]] · [[Toumai]] · [[Maestro]] · [[dVRK (da Vinci Research Kit)]]
- Entities (vendors): [[Intuitive Surgical]] · [[Medtronic]] · [[Johnson & Johnson MedTech]] · [[CMR Surgical]]
- Concepts: [[Remote Center of Motion (RCM)]] · [[Teleoperation]] · [[Levels of Autonomy (LASR)]] · [[Surgical Data Science]]

## Related sources

- [[Lit Review - Autonomous Surgery Robotics (Organized)]] — two complementary panoramas: the review gives the denominator of the **research literature**, while this directory gives the denominator of **devices in service**. For platform names that recur in the review, their regulatory and morphological coordinates can be looked up here
- [[SurgToolLoc (SurgVU Challenges)]] — the device behind the dataset is the single [[da Vinci]] platform; this directory shows how large a sampling bias that represents among 72 systems
- [[Surgical Robotics Information Sources]] — the list of search sources in the vault root directory; this site is registered in its "Databases / Directories" section

> For details see the original: `source_path` <https://medmachina.github.io/>, and for data and schema see <https://github.com/medmachina/medmachina.github.io>. This card only synthesizes and cross-references; it does not reproduce the full text of entries.
