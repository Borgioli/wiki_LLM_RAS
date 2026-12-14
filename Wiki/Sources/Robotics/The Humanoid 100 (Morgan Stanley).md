---
type: source
domains: [Robotics]
source_path: "(no raw file -- PDF not retrieved, see ⚠️ provenance below)"
url: https://advisor.morganstanley.com/john.howard/documents/field/j/jo/john-howard/The_Humanoid_100_-_Mapping_the_Humanoid_Robot_Value_Chain.pdf
authors: Adam Jonas (Head of Global Autos and Shared Mobility Research, Morgan Stanley) + MS Global Equity Research team
venue: Morgan Stanley Research (sell-side research report, 86 pages)
date: 2025-02
tags: [humanoid, value-chain, supply-chain, BOM, market-sizing, sell-side-research]
updated: 2026-07-27
---

> ⚠️ **Provenance warning (must read before using this card)**: **The original PDF could not be retrieved**. In this attempt, the URL on the Morgan Stanley advisor portal completed the TLS handshake but returned no data (both curl and WebFetch timed out), and the manuals.plus mirror returned 403. Therefore **this card was compiled from secondary sources and is not a reading of the original report**. Items marked 🟡 below are secondhand accounts with medium confidence and must be checked against the original report before being cited.

## TL;DR

This Morgan Stanley sell-side research report from February 2025 organizes the **publicly listed** companies exposed to the humanoid robot theme into a list of 100, and segments the value chain into three parts: **Brain / Body / Integrators**. Its value lies not in forecasting but in **providing an industry-recognized structural map of the value chain** -- [[Humanity's Last Machine]] uses it as the starting point for its BOM analysis, while explicitly noting that it is "outdated on specific humanoid designs and costs, but the structure of the value chain still holds."

The stock selection criterion is **1st derivative enablers** -- that is, the companies necessary to build, train, and integrate the humanoid ecosystem, rather than end applications.

## Key Contributions / Claims

- **Three-segment value chain taxonomy** (the most widely cited output of this report):
  - **Brain** — AI, semiconductors, software: the core compute and model layer that lets robots perceive the environment, learn from it, and interact with it.
  - **Body** — sensors, actuators, batteries: the physical body.
  - **Integrators** — companies that build complete robots.
- **Composition weighted toward the physical layer**: most of the 100 companies fall in the Body segment, and more than half of the Body segment is located in Asia -- this is quantitative support for the judgment that "robot manufacturing and the supply chain are in Asia," and it corroborates the on-the-ground observations of [[Humanity's Last Machine]].
- **China accounts for more than half**: more than half of the companies on the list are headquartered in China.
- 🟡 **TAM $60T**: the order of magnitude of the long-term total addressable market given in the report. ⚠️ Be careful not to conflate this with another Morgan Stanley report from 2025-04, "A $5 Trillion Global Market" (which forecasts $5T by 2050) -- **the two figures come from different reports with different definitions**, and secondary articles often mix them up.
- 🟡 **BOM structure (with [[Tesla Optimus]] as reference)**: actuators account for about **56%** of the complete-robot BOM; planetary roller screws number about 14 per robot, at a unit price of $1,350–2,700, together accounting for about **19%** of complete-robot cost. Both sets of figures come from secondhand accounts and **have not been checked against the original**.

## Relationship with [[Humanity's Last Machine]] (Important)

The two documents are **complementary rather than redundant**:

| | The Humanoid 100 | [[Humanity's Last Machine]] |
|---|---|---|
| Perspective | Sell-side research: public-market names and value chain structure | Industry side: factory visits + engineer interviews |
| Granularity | Company level / sector level | Component level (motors, reducers, screws, bearings…) |
| Use | Knowing "in whose hands the money and production capacity sit" | Knowing "which item physically cannot be driven down, and why" |
| Currency | 2025-02, specific designs and costs are outdated | Newer, and explicitly takes the former as a reference and revises it |

> ⚠️ Contradiction/tension: the 🟡 MS figure that "actuators account for 56% of BOM" is defined differently from [[Humanity's Last Machine]] -- the latter gives a breakdown **within the actuator** ([[Strain-Wave Reducer|reducer]] 45–50%, motor 20–25%, encoder 10–15%), not the actuator's share of the complete robot. The two do not conflict, but they **cannot be directly added or interchanged**; when citing, state whether it is "share of the complete robot" or "share of the actuator."
>
> In addition: if it is true that planetary roller screws account for ~19% of the complete robot, this agrees closely with [[Humanity's Last Machine]] singling them out as a "currently supply-constrained + high-priced industry bottleneck," and the two can corroborate each other.

## Involves

- Entities: [[Tesla Optimus]] · [[Unitree]] · [[NVIDIA]] · [[Nabtesco]] · [[Harmonic Drive Systems]] · [[LeaderDrive]]
- Concepts: [[Bill of Materials (BOM)]] · [[Humanoid Robotics]] · [[Strain-Wave Reducer]]

## Related sources

- [[Humanity's Last Machine]] — takes this report as the starting point for its BOM analysis, and substantially updates and revises it at the component level
- [[AI for Robotics 7 Companies Research]] — primary-market/company-side perspective, complementary to the public-market perspective of this report

## To-Do (handle during lint)

- [ ] Retrieve the original PDF (switch network environment / find another mirror / go through a brokerage channel) and check all 🟡 items, especially the BOM percentages and the TAM definition.
- [ ] If retrieved, place the PDF in `Robotics/Papers/` and point `source_path:` to it.
- [ ] Verify the exact figures for the segment distribution of the "100-company list" and China's share (currently there is only the qualitative statement "more than half").
