# Wiki Schema — Knowledge Base Maintenance Rules

> This is the schema file of this vault's **meta-wiki** (corresponding to the "third layer" in the LLM Wiki methodology).
> It tells the LLM how this knowledge base is organized, what conventions it has, and what process to follow for ingest / query / lint.
> **The human is responsible for** sourcing / exploring / asking good questions; **the LLM is responsible for** all summarizing / cross-referencing / filing / bookkeeping.
> You (the LLM) read the raw sources, *compile* the knowledge into this wiki, and *keep it updated*, instead of re-deriving it from scratch on every query.
> For the original text of the methodology, see [[LLM Wiki]] in the vault root directory.

---

## 0. How the Three-Layer Architecture Maps onto This Vault

| Layer | Location | Owner | Description |
|---|---|---|---|
| **Raw sources** | The domain folders in the vault: `Surgery Robotics/`, `Robotics/`, `Course/`, `Interview/`, `Blog/`, `Podcast/`, `Boardgame Robot/`, `Qualifying Exam/`, and the PDFs / existing `Notes_*.md` / lecture notes / summaries within them | Human | **Read-only, immutable**. They are the source of truth. The LLM reads from here and never modifies them. |
| **The wiki** | `Wiki/` (this directory) | **LLM** | Fully owned by the LLM. All `.md` files here are generated/maintained by the LLM: overview, domain hubs, entities, concepts, source cards, index, log. The human reads, the LLM writes. |
| **The schema** | `Wiki/CLAUDE.md` (this file) | Co-evolved by human + LLM | Conventions and workflows. Continuously refined through use. |

**Key distinction**: the long, detailed `Notes_*.md` / lecture notes / summaries in the raw sources are **not part of** the wiki — they are *sources* that have already been distilled. The source cards in the Wiki are a **thin synthesis layer** on top of them: they point back to the original, extract the key points, and connect entities/concepts, making the whole base navigable and cross-referenceable. **Do not copy long notes into Wiki/.**

---

## 1. Directory Structure

```
Wiki/
  CLAUDE.md          # This schema (the only configuration file)
  index.md              # [Router] Lists only the domains and their entry points, ~24 lines. The first hop of a query reads it
  index/<Domain> Catalog.md # The full catalog of that domain (page name + one-sentence summary). The second hop of a query reads it
  log.md             # Timeline: append-only, one line per ingest/query/lint
  overview.md        # Map of the whole base + evolving overall thesis. The highest-level synthesis page
  Domains/           # One hub page per top-level domain (namespace landing page)
  Entities/          # People, labs/institutions, organizations/companies, systems/models, datasets, benchmarks
  Concepts/          # Methods, techniques, theories, recurring ideas
  Sources/<Domain>/  # One thin synthesis card per ingested source, in subdirectories by domain
  Syntheses/         # Cross-page syntheses, comparisons, topical arguments (flat, same as Entities/ Concepts/)
  Templates/         # Page templates for entity / concept / source / synthesis
```

**Why the index is split into a router + per-domain catalogs** (decided 2026-08-02, see §5.0): a single-file index grows linearly with the number of pages, and under the full-base compilation goal it would swell to 240–290 KB (about 60–70k tokens). Yet §5.2 requires every query to **read the index first** — that would swallow more than half of the effective context window just to locate one page. After splitting into two hops, the first hop is a constant ~30 lines, and the second hop pays only for the domain in question.

**Why synthesis has its own directory and is flat** (established 2026-08-03): the semantics of `Sources/` is "one card per ingested source", so putting syntheses in it would distort the `Sources/` count (there were once 3 non-source cards mixed in among 358), and would also make the `source_path` field optional for them. It is flat for the same reason as Entities / Concepts — **syntheses are inherently cross-domain**, and subdirectories by domain would force a false choice of ownership.

> ⚠️ Creating this directory also patched a hole where **the rules had declared something but the implementation had not caught up**: §6 had long specified that the catalog is divided into the four sections `Entities / Concepts / Sources / Syntheses`, but `wiki_split_index.py` implemented only three of them and globbed only `Sources/**`. Had the syntheses been moved straight out of `Sources/` at that time, they would have **silently disappeared from the catalogs** (the drift check would not catch it either, because its scan scope was also just those three directories). **Read the script's glob list before changing the directory structure** — this class of "moving a file makes a page permanently invisible to §5.2 queries" is the most hidden kind of failure in this base.

**Why source cards are split into `<Domain>/` subdirectories**: it avoids thousands of files in a single directory; it also makes sources of the same domain cluster together in graph view. Entities / Concepts are **shared across domains**, so they sit flat at the root of `Entities/` `Concepts/` without domain separation — this is exactly where the value of the meta-wiki lies (the same [[Imitation Learning]] is shared by Surgery Robotics and Robotics).

---

## 2. Naming Conventions

- **Page filename = the canonical entity/concept name itself**, with no prefix. E.g.: `Entities/Lilian Weng.md`, `Concepts/Diffusion Policy.md`, `Domains/Surgery Robotics.md`.
  - This way `[[Lilian Weng]]` links directly to that page (following an existing habit in the vault, see `Blog/Lilianweng's Blog/Why We Think.md`).
- **Source card filename**: `Sources/<Domain>/<short source title>.md`. The title uses a human-readable form, without the `Notes_` prefix (that is the prefix of raw sources).
- **Each concept has only one canonical page**. Aliases are handled through the in-page `aliases:` frontmatter or Obsidian `[[Canonical Name|Display Name]]`; no separate page is created.
- **Page name language = English canonical name** (technical terms / models / methods / institutions / personal names all use the original English name as the `.md` filename), to avoid ambiguity and unify graph/index.
- **Mandatory bilingual aliases (key invariant)**: because the raw notes are written in a mix of Chinese and English, and Obsidian `[[links]]` are exact matches — **every entity/concept page must list both the common Chinese name and the English name (plus common abbreviations) in `aliases:`**. E.g.: the `Backpropagation` page has `aliases: [<Chinese term for "backpropagation">, Backprop]`; the `Reinforcement Learning` page has `aliases: [<Chinese term for "reinforcement learning">, RL, Deep Reinforcement Learning]`. Otherwise the same concept gets split by its Chinese and English spellings into two half-connected nodes or red links.
  - When ingest creates a new concept page, **first think "how would this concept be written in Chinese notes" and put that spelling into aliases**; terms used only in English (LoRA / ZeRO / KV Cache / Flash Attention) need not be forced to have a Chinese alias.
  - Body text is mainly in Chinese with proper nouns kept in English (following the vault style); only **the page name itself** is required to be English.

---

## 3. Page Types and Frontmatter

All wiki pages carry YAML frontmatter, to facilitate Dataview queries and lint. Templates are in `Wiki/Templates/`.

**Common frontmatter fields**:
```yaml
type: entity | concept | source | domain | synthesis | overview
aliases: []            # Other names, for search/linking
domains: []            # Associated domains, e.g. [Surgery Robotics, Robotics]
tags: []
updated: 2026-06-04    # Date of the most recent update to this page (lint uses it to check staleness)
sources: 0             # How many sources this page synthesizes (for entity/concept)
```

- **entity**: additionally `category: person | lab | org | system | dataset | benchmark`. Body: one-sentence definition → key facts → related entities/concepts (`## Related`) → which sources it appears in (`## Appears in`, listing `[[source]]`).
- **concept**: body: definition → why it matters (including the **counterfactual**: what problem it solves + what would happen without it) → **Prerequisites** (a directed learning chain, distinct from the undirected Related) → key variants/lineage → differences from neighboring concepts (`## vs.`) → Related → Appears in → **Next** (the next lead: whom to read next after understanding this one + one sentence on why). See `Templates/concept.md` for the template. `Prerequisites` / `Next` are new, additive sections — old pages can be filled in the next time they are touched.
- **source**: thin card. The frontmatter includes `source_path:` (a `[[...]]` pointing to the raw source, a PDF or existing Notes), `authors`, `venue`, `date`. Body: TL;DR (2–4 sentences) → key contributions/claims (bullets) → entities/concepts involved (`[[...]]`) → Related sources. **Target length: within half a screen.** Details stay in the raw source and are not carried over.
- **domain**: the hub of that domain. Body: what the domain is + current thesis → subtopic map → key entities/concepts (links) → key sources (links, may be grouped) → pointer to the raw source folder → open questions.
  - ⛔ **A hub is a curated narrative landing page, not an index. The word "key" is meant literally — it need not, and should not, link to every page in the domain.** The index's duty lives in `index/<Domain> Catalog.md` (§6), where coverage must be 100% and is forcibly reconciled by `wiki_split_index.py`; the hub's duty is to answer "what is this domain arguing about, and how far has it got", and its links are footnotes to the argument rather than an inventory.
  - **Hub coverage is therefore a meaningless metric; do not try to "top it up".** Measured on 2026-08-03, hub coverage for the four major domains was 50–68% (Surgery Robotics 54% · Robotics 50% · LLM & Deep Learning 68% · Podcasts 54%), which is **a design outcome, not a backlog**. Before this, the same misunderstanding had led it to be recorded as a problem at least twice (the log entry of 2026-06-26, "hub coverage 57/97 is on the low side ... not force-expanded", was the first). If a hub really is to be changed, the criterion is "does this page make the state of the domain clear", not "what percentage does it link".
- **synthesis**: cross-page analysis, comparison tables, topical arguments. A good answer produced by a query, once filed back, becomes a synthesis page. Stored in `Wiki/Syntheses/` (flat, see §1 for the reason), **not in `Sources/`** — the semantics there is "one card per ingested source".

---

## 4. Linking Conventions (This Is Where the Wiki's "Value" Lies)

- **Link generously**. Every time an entity/concept/source is mentioned, `[[link]]` it. Pointing to a page that does not yet exist is also OK — it marks a "to be written" red link, not an error.
- Bidirectional: when writing an entity page, list the sources that cite it under its `## Appears in`; when writing a source card, link the entities/concepts it involves in the body.
- Contradictions must be **explicitly marked**: when a new source conflicts with an old claim, add `> ⚠️ Contradiction: [[Source A]] states X, but [[Source B]] (newer) states Y` to the relevant page instead of silently overwriting.
- overview / domain hubs are pivots (hubs) and should be backlinked by many pages.

---

## 5. The Three Operations

### 5.0 Inclusion Boundary (Coverage Policy)

> Established 2026-08-02. It had never been written down explicitly before, which led to the mechanism (the Stop hook forcing all new notes into the base) and actual practice (including only AI/robotics-related ones) contradicting each other for a long time.

**Boundary = full-base compilation.** **Every single item** in the eight raw folders `Surgery Robotics/` `Robotics/` `Course/` `Interview/` `Blog/` `Podcast/` `Boardgame Robot/` `Qualifying Exam/` should eventually have a source card. No pre-filtering by folder, no pre-filtering by topic.

**Uniform depth**: all sources go through the full §5.1 process, with no tiers.

**⛔ Exclusions (established and expanded 2026-08-03)**. The following four categories get **no card, and are removed from the denominator when computing coverage** — otherwise a false backlog that can never be cleared would be displayed permanently (Course once showed 83 owed this way when only 27 were actually owed; Robotics/Interview/Surgery Robotics once showed 61 owed when only about 29 were actually owed).

| Category | Criterion | Examples |
|---|---|---|
| **Build intermediates** | Raw material fetched by a skill in order to generate the official product | `**/_workspace_claude/**` (textbook chapters `textbook/`, slide text `slide_text/`) |
| **Cloned upstream repositories** | A third-party repo copied wholesale, not curated by a human | `Interview/Deprecated/System Design/system-design-primer-master/**` (containing the same README in four languages, en/ja/zh-Hans/zh-TW), the various `code/README.md`, `Courses/*/README.md` |
| **Multilingual copies of the same document** | Equivalent content, differing only in language | `Robotics/Survey/*_CN.md` (corresponding section by section to the EN version of the same name). **Take the English original**, since page names and card names are required to be English anyway (§2); the card body is still written in Chinese. ⚠️ If both are named `Notes_*.md` (the safety net catches both), that single card must **declare both `source_path`s at once**, otherwise the other half stays pending forever — see "How to write `source_path` for bilingual copies" below |
| **Draft versions of the same document** | When there is a finished version, drafts/independent attempts get no separate card | `Papers/JEPA/JEPA-Survey-draft-*.md`, `JEPA-Survey-Independent.md` (the finished version is `JEPA-Survey.md`) |
| **Pure bookkeeping indexes** | Lists/catalogs/download records containing no knowledge content | `Surgery Robotics/Download Summary.md`, `PDF Downloads Index.md`, `Robotics/Survey/00_Index.md` |

> **How to write `source_path` for bilingual copies** (set 2026-08-30, triggered by the dVRK Calibration Atlas): one card can carry multiple declarations — `source_path:` points to the English original, plus `source_path_zh:` (or any `source_path_<suffix>:`) points to the Chinese version. `wiki-ingest-detect.py` uses `source_path\w*:` + **findall** to collect all declarations, so both notes are claimed by this one card and the queue drains naturally.
>
> ⛔ **Do not work around it by "creating another thin card that points over there"** — that is exactly the duplicate card this section means to exclude, and it would distort the `Sources/` count (§1 already recorded one such case: 3 non-source cards mixed in among 358).
>
> Background: previously none of the multilingual copies were `Notes_*.md`, so the safety net did not catch them, and this conflict never surfaced; the hook originally used `.search()` to take only the first declaration, so one card could claim only one basename, which made it mechanically impossible to satisfy this section's "create only one card". **The hook has been changed (backup at `~/.claude/hooks/wiki-ingest-detect.py.bak-20260830`).**

> **Common criterion**: it is not "a source curated by a human in order to understand something", but "a by-product generated by a machine or process / another copy of the same content". When unsure, ask: **would creating a card for it produce a card whose content overlaps heavily with an existing card?** If so, exclude it.

Detailed reasons for the original `_workspace_claude` entry: these are **build intermediates** of `lecture-notes-builder` — fetched textbook chapters (`textbook/`) and extracted slide text (`slide_text/`), which are the raw material for generating the `lecture_NN_*_claude.md` lecture notes, not sources curated by a human. Creating cards for them would violate both §0 "Do not copy long notes into Wiki/" and §5.1 "Do not redo the skill's work", and their content overlaps heavily with the lecture-note cards (`textbook/ch03_pick.md` ≈ `lecture_03_pick_place1_claude.md`). **They are also removed from the denominator when computing coverage** — otherwise a false backlog that can never be cleared would be displayed permanently (Course once showed 83 owed this way when only 28 were actually owed).

> 2026-08-03: `Journal/` (personal diary) and `Planner/` have been deleted by the user, shrinking the raw sources from eight folders to seven. Neither had ever produced a source card, and there are no dangling references within the wiki.

**Supervision tiers** (what is tiered is human attention, not process depth):

| Tier | Scope | Practice |
|---|---|---|
| Human-in-the-loop | Research line: Surgery Robotics / Robotics / Course / Interview / Qualifying Exam | Ingest one by one, discussing the key points with the human per step 2 of §5.1 |

> **The human-in-the-loop tier can also run in parallel, but "human in the loop" applies to review rather than writing** (established 2026-08-03). When a batch of research-line sources is so large that discussing them one by one is unrealistic (e.g. Course owes 28 lecture notes, ~375k tokens), parallel agents may be dispatched to write first drafts, but:
> ① **The gate does not apply** — creating new pages from research-line material is free to begin with and is not constrained by the §5.0 backlink criterion;
> ② An agent **writes only the source cards of its own batch and does not touch any existing file**; new entities/concepts are only proposed, never created (to avoid concurrent writes to shared pages, and to preserve review);
> ③ **The main session reviews the card content and every page-creation proposal one by one** — this is where "human in the loop" lands in this mode, and it cannot be omitted.
> Difference from the batch low-supervision tier: in that tier the human only spot-checks and relies on the gate as a backstop; this tier has no gate and relies on card-by-card review as the backstop.
| Batch low-supervision | Periphery: Podcast / Boardgame Robot | Run in parallel batches, with the human only spot-checking at the end of each batch; **must** obey the gate below |

**⛔ Gate: mandatory backlinking for new pages (constrains only the batch low-supervision tier)**

In the batch tier, a **newly created** entity / concept page must satisfy the **backlink criterion**, otherwise **no standalone page is created** — the concept stays in the source card body as ordinary text and does not go into `Entities/` `Concepts/`.

**Backlink criterion (machine-verifiable; do not change it into subjective wording)**:

1. The new page's body links to at least one **existing** page whose `domains:` includes one of `Surgery Robotics`, `Robotics`, or `LLM & Deep Learning`;
2. **And** that page also links back to this page (bidirectional, consistent with §4).

One-way does not count. Linking to a page that is likewise peripheral does not count (philosophy forming its own internal graph does not constitute backlinking).

> **Why the criterion must be verifiable**: it is precisely because the semantics of the `sources:` field were vague that 312 of 407 pages were wrong (see log 2026-07-28). Verify with `scripts/wiki_sources_count.py --audit` — its existing one-way link detection logic covers criterion 2 exactly.
>
> **Source of evidence**: in practice, of the 5 pages derived from the already-ingested `Overthink Ep109 - Predictive Brain with Andy Clark`, 4 have no external inbound links at all. `Predictive Processing` / `Prediction Error` should have been connected to [[_PLWM (subtopic)]] (the same family of ideas) but were not. Peripheral material **does not connect automatically even when it ought to topically** — this is the reason the gate exists.

**The convergent result of this policy**: coverage heads toward 100% (all 313 backlogged items get cards), but the entity/concept graph essentially grows only along the research line. Philosophy material that genuinely connects to the research line (such as Ep109) is automatically retained and well connected; material that does not (disgust / masculinity) is automatically demoted to paragraphs in the card body. **It is not pre-cut by domain, but decided after the fact by whether it can backlink.**

### 5.1 Ingest (Taking In a Source)

The human hands you a source (PDF / clipped article / existing Notes / podcast summary), or points to something already in a raw folder. Process:

1. **Read the source** (for a PDF, use alphaxiv-paper-lookup to grasp the main thread + read the PDF when necessary; read existing Notes directly).
2. **Discuss the key points with the human** (except in batch low-supervision mode).
3. **Write/update the source card** `Sources/<Domain>/<title>.md` (thin card, see §3).
4. **Update related entity pages**: newly appearing people/labs/models/datasets → create a page or add to it; add this source to its `## Appears in`.
5. **Update related concept pages**: methods/concepts involved in this source → create a page or add new variants/evidence/rebuttals.
   - ⚠️ **In the batch low-supervision tier, the "create a page" part of steps 4/5 is constrained by the §5.0 gate**: a new page must satisfy the backlink criterion (bidirectional + the other page is in a research-line domain), otherwise no page is created and the content stays in the source card body. Adding to existing pages is not subject to this restriction.
6. **Update the domain hub**: attach this source to the source list/subtopic of the corresponding domain.
7. **Update [[index]]**: add/modify an entry under the corresponding category (one-line summary).
8. **Append one line to [[log]]** (see §6 for the format).
9. If a contradiction with an existing page is found → mark it per §4.
10. **Refresh `sources:` to wrap up**: `python3 scripts/wiki_sources_count.py --apply`. This field is maintained by the script; **do not write it by hand** — a hand-written value almost certainly disagrees with the real inbound link count (at the first full correction on 2026-07-28, 312 of 407 pages were wrong). It is already attached to the Stop hook and runs automatically; this step is an explicit backstop.

One source usually touches ~5–15 wiki pages. **By default ingest one at a time with a human in the loop**; batch low-supervision is also possible, but the process used must be recorded in this schema. See §5.0 for the tier division.

> Collaboration with existing skills: `paper-notes-builder` / `lecture-notes-builder` are responsible for producing deep, long `Notes_*.md` / lecture notes at the raw layer. During ingest, **do not redo** their work — write thin source cards directly based on these existing Notes and do the cross-referencing.

#### 5.1.1 Automatic Ingest (Stop Hook + Queue)

This project is configured with **hard automatic ingest**: whenever you generate/update a note in this vault, it is automatically compiled into the wiki. Mechanism:

- The **Stop hook** (`.claude/settings.json` → `python3 ~/.claude/hooks/wiki-ingest-detect.py`) detects, every time Claude stops, whether there are "new/modified notes not yet in the base", and if so it **blocks and requires you to ingest them per §5.1**, letting you through only once every note has a fresh card.
- **Determining "already ingested"**: the `source_path:` of some `Sources/**` card points to the note's basename, and the card's mtime ≥ the note's mtime. So **an old note that has been edited triggers again** (the card becomes stale → needs re-sync, as in the GAIL case).
- **Detection sources**: ① the explicit queue `Wiki/.ingest-queue` (one absolute note path per line); ② the safety net: `Notes_*.md` added/modified after the install watermark (paper notes are covered automatically, no registration needed).
- **loop guard**: if the same note has blocked more than 3 times and is still unresolved, blocking stops (it stays in the queue + a notice is shown), so you will not get stuck.

**Your responsibility (critical)**: for any new note named **other than `Notes_*.md`** (typically **lecture notes**, such as `lecture_*.md` / `01_*.md`), the safety net cannot catch it, so **after generating it you must append its absolute path to the queue**, otherwise it will not be ingested automatically:

```bash
VAULT=/Users/shiyuliu/Documents/obsidian
[ -f "$VAULT/Wiki/CLAUDE.md" ] && printf '%s\n' "<absolute path of the just-generated lecture notes>" >> "$VAULT/Wiki/.ingest-queue"
```

`Notes_*.md` (paper notes) need no manual registration — the safety net picks them up automatically. The queue / watermark / attempts are transient state and are gitignored.
(The registration step has been written into the post-freeze process of `paper-notes-builder` (step 8) and `lecture-notes-builder` (step 7), so notes generated via a skill are registered automatically; this section is the fallback convention for when the main session writes notes by hand.)

#### 5.1.2 Batch Low-Supervision Process (for Peripheral Material Only)

For the scope of application, see the table in §5.0. **Each batch** proceeds as follows:

1. **Cut the batch**: 8–12 items per batch, same domain and same kind (e.g. one batch of Overthink, one batch of Lex Fridman). ⚠️ **Concurrency cap of 8** — this vault sits under iCloud FileProvider, where too much concurrency triggers EMFILE.
2. **Output per item**: a source card (the §3 thin card spec, within half a screen) + links to **existing** entities/concepts.
3. **New pages are subject to the gate**: create one only if the §5.0 backlink criterion is met; if not, the concept stays in the card body, **with no page created and no red link left** (red links would pollute the missing-concept-page detection of §5.3).
4. **End-of-batch verification** (cannot be skipped, all three must be run):
   ```bash
   python3 scripts/wiki_sources_count.py --audit --domain "<domain name>"   # Verify bidirectional links
   python3 scripts/wiki_sources_count.py --apply                     # Refresh sources:
   python3 scripts/wiki_split_index.py --apply                       # Rebuild catalogs + drift check
   ```
   - One-way links reported by `--audit` are evidence that the gate has been violated; fix them on the spot.
   - `wiki_split_index.py` reports **catalog drift** (pages that exist on disk but not in the catalogs). **Pages newly created in this batch will inevitably show up here** — because the script will not write summaries for you. Add them to the corresponding domain catalog as prompted and rerun until it reports "no drift". Skip this step and the new pages are permanently invisible to §5.2 queries.
5. **Human spot check**: randomly pick 2 cards from each batch and verify whether the TL;DR is distorted and whether long raw-layer content has been carried over (forbidden by §0).
6. **Write the log**: one entry `## [date] ingest | Batch: <domain> batch N (M items)`, listing the **newly created** entity/concept pages (usually very few, which is exactly what is expected).

**Pilot batch**: use **8 Overthink episodes** as the first batch. The gate applies only to the batch tier, so it has to be tested on genuinely peripheral material; only then can we verify whether the criterion is executable and whether `--audit` can really catch violations. Deliberately mix in 1–2 episodes that obviously should link back (e.g., ones involving embodiment / prediction) and a few that obviously cannot be connected (disgust / masculinity), to see whether the gate judges both sides correctly. Once the pilot passes, scale up to the remaining 156 in Podcast.

### 5.2 Query (asking questions against the wiki)

1. **Two-hop lookup**: first read [[index]] (router, ~30 lines) to determine which domain the question falls in → then read `index/<Domain>.md` to find candidate pages → if necessary, read [[Wiki/overview]] / the relevant domain hub to narrow down.
   - **Do not read several domain catalogs at once.** For cross-domain questions, first read the router and pick the 2 most relevant domains, then decide after reading whether to expand. Under full-vault compilation every domain catalog is sizable, and reading them all indiscriminately will consume the entire context window.
2. Drill into the relevant entity / concept / source pages and synthesize an answer **with citations** (cite in the form `[[Page Name]]`).
3. Answer format as needed: markdown page / comparison table / Marp slides / matplotlib figure / canvas.
4. **File good answers back into the wiki**: valuable comparisons/analyses/new findings → save as a `synthesis` page or merge into relevant pages, and update index + log. Do not let them vanish in the conversation.

### 5.3 Lint (health check, periodic)

Scan and report:
- **Contradictions**: pages that conflict with each other.
- **Stale claims**: content superseded by newer sources but not updated (use frontmatter `updated` to find old pages).
- **Orphan pages**: pages with no inbound links (graph view / grep for backlinks).
- **Concepts missing a page**: concepts mentioned repeatedly but without a page of their own → create the page.
- **Missing cross-references**: pages that should link to each other but do not.
- **Data gaps**: those that can be filled by web search.
- While at it: **suggest new questions and new sources to look for**.

**Run the script first, then think** (saves a great deal of manual checking):

```bash
python3 scripts/wiki_sources_count.py --audit --domain "<domain name>"
```

- `--audit` reports **one-way links**: a page's `## Appears in` claims it is cited by some source card, but the body of that card does not link back (violates §4). Judge case by case whether to **add the link** or **change the claim**; do not patch mechanically.
- It also lists pages with inaccurate `sources:`; `--apply` fixes them.

⚠️ Known false positives of the scanner (**verify before acting**; do not change blindly): `[[Notes_*]]` / `[[*.pdf]]` / `source_path` links pointing into the raw layer will necessarily show up as red links (a Wiki-only scan cannot see the raw layer); orphan detection is unreliable (it misreports when a name is also an alias elsewhere); the "bilingual alias gap" for purely English proper names is exempt per §2.

**Two classes of `--audit` false positives (measured 2026-08-03)**:

- **Links inside explanatory text are treated as citation claims.** `--audit` treats **any** `[[card]]` within the `## Appears in` section as a citation claim, including those embedded in the explanation of another item. Example: the Appears-in of [[UC San Diego]] has an item `- [[Open-H-Embodiment]] — …corresponding to what [[Cosmos-Surg-dVRK]] argues…`, where the Cosmos link is an in-text reference rather than a claim, yet it is reported as one-way. **Criterion**: only lines that **begin** with `- [[card]]` are claims.
- When an **entity page and a source card share the same name** they cannot be distinguished, which manifests as "a page claims to be cited by the card of the same name". This is a signal that §2 "one concept has only one canonical page" is being violated, not a linking problem. **Fix** (following the dVRK precedent): give the source card a qualifying suffix (`Qwen-RobotManip (paper)`) and note the same-named entity page at the top of the card; `[[name]]` in body text still refers to the entity, and only the entries in `Appears in` that point to the source card are changed.

**⛔ The red-link detector has a third class of false positive: escaped pipes in tables.** In Obsidian tables `|` must be written as `\|`, so `[[Page Name\|Display Name]]` is a valid link; if the regex captures with `\[\[([^\]|#]+)`, it swallows that backslash too and reports a nonexistent target such as `[[Surgery Robotics Index\]]`. **Correct form**: `\[\[([^\]|#]+?)(?:\\?\||\]\]|#)`, and apply `.rstrip("\\")` to the captured result. Likewise, **path-style links** (`[[Course/MIT-6.8210.../lecture_01_intro_claude]]`) must be indexed by the relative path without extension rather than by basename.

> Measured 2026-08-03: without these two fixes the whole vault reported 133 red-link targets; after fixing, only **14** remain (all of them to-be-written markers deliberately left per §4). **False positive rate 89%** — before acting on any red-link figure, first confirm the scanner itself.

**⛔ The red-link detector must read the aliases of the whole vault (including `Sources/`), otherwise the false positive rate is extremely high.** It tripped up twice on the same day, 2026-08-03: an ad hoc checker collected aliases only from `Concepts/` `Entities/` `Domains/`, and so reported three perfectly valid links as red links —

| Misreported | Actually resolves to | Type |
|---|---|---|
| `[[DAgger]]` / `[[GAIL]]` | aliases of `Sources/…/DAgger - Imitation Learning via Dataset Aggregation.md` etc. | source card alias |
| `[[SurgWM (Surgical Vision World Model)]]` | alias of `Sources/…/Surgical Vision World Model (SurgWM).md` | same as above |
| `[[Differential Inverse Kinematics]]` | alias of `Concepts/Inverse Kinematics.md` | concept alias |

**The SurgWM one is especially dangerous**: it looks like "an important missing page on the main research line", and if you went ahead and "filled" it, you would recreate exactly the **three-page merge** the user approved on 2026-07-14 (entity page merged into the canonical source card) — a checker defect directly inducing a duplicate page creation in violation of §2.

**Rule**: before reporting a red link, first build an index from "all filenames in the vault ∪ all aliases in the vault (including `Sources/`)"; **any conclusion that "a page is missing" must be double-checked before creating the page**, especially when it is referenced by four or five pages — widely referenced but with no page most likely means it exists under an alias, not that everyone collectively forgot it.

**⛔ When adding links, do not use regex to replace plain-text hits in the body.** A pitfall hit on 2026-08-03: when replacing "feedback motion planning" with a link, the one hit happened to be **inside an existing link**, producing a broken nested link:

```text
Original:  [[UR L23 - Feedback Motion Planning and Funnels]]
Became:    [[UR L23 - [[Feedback Motion Planning|feedback motion planning]] and Funnels]]
```

A single-character lookbehind cannot prevent this. **Safe practice**: always add links in the `## Related` section, leaving the body untouched.

Post-hoc check: `grep -rn -o '\[\[[^]]*\[\[' Wiki --include='*.md'`. Note that the counterexample in this section is written inside a code block precisely so that this check does not flag it as real breakage — if such counterexamples are written into the schema again, wrap them in code blocks too.

Output a lint report (may be saved as a `synthesis` page), with each item actionable.

---

## 6. index.md and log.md conventions

**index.md (router)**: lists only domains and their entry points, **kept within ~30 lines**. Each entry: `[[Domain]] — one-sentence scope description → index/<Domain>`. No individual pages are listed. New domains are registered here (same as §7).

**`index/<Domain> Catalog.md` (content catalog)**: the complete catalog for that domain, sectioned by category (Entities / Concepts / Sources / Syntheses). Each entry: `[[Page Name]] — one-sentence summary`. After each ingest, update **the one for the corresponding domain**.

- ⚠️ **The filename must carry the "Catalog" suffix; it cannot be omitted.** Obsidian resolves `[[link]]` by basename; a file named `index/Robotics.md` would share its name with `Domains/Robotics.md`, making the 117 bare links to the domain hub across the vault resolve ambiguously. The suffix is how this constraint is implemented.

- **Where do cross-domain pages go**: entities/concepts are shared across domains (§1), so per frontmatter `domains:` they are **listed once in the catalog of every domain they belong to**. The duplicate registration is deliberate — a catalog is a navigation view, not a declaration of ownership.
- **Summaries cannot be omitted.** They are exactly what lets the LLM judge relevance without opening a page; dropping them does shrink the size, but then locating things relies on guesswork. And because summaries cannot be generated mechanically, catalogs must be maintained by hand — so drift is inevitable, and the check below is needed as a backstop.
- **Drift check (must run)**: `python3 scripts/wiki_split_index.py` reconciles disk and catalog in both directions, reporting "on disk but not in catalog" (new page not registered → query will never see it) and "in catalog but not on disk" (dead link). The exit code is 1 when there is drift, so it can be hooked into pre-commit / CI; rebuilding proceeds as usual, and drift does not block it.
  - The first run on 2026-08-02 found **160 pages** (29% of 558 pages) that had never entered a catalog, and this predated the index split — showing that a hand-maintained catalog without reconciliation inevitably rots, the same class of failure as `sources:` and `domains:`.
  - ⚠️ Apply **Unicode NFC normalization** before comparing: macOS filenames are in NFD decomposed form while catalog body text is in NFC composed form, so names like `Raphaël Millière` would be misreported as dead links.
- At medium scale, index + generous linking is enough to substitute for embedding RAG. **If a single domain catalog exceeds ~150 KB**, consider the local full-text search mentioned in §8 (qmd etc.) rather than continuing to split into more levels.

**log.md (time-oriented)**: append-only. Each entry starts with a consistent prefix, for easy parsing with unix tools:
```
## [YYYY-MM-DD] ingest | <source title>       — pages touched: [[..]], [[..]]
## [YYYY-MM-DD] query  | <question summary>   — output: [[synthesis page]]
## [YYYY-MM-DD] lint   | <scope>              — found N items, fixed M items
## [YYYY-MM-DD] schema | <what changed>       — sections affected: §X.Y
```
The `schema` prefix records changes to this file (the conventions) itself. Previously schema changes were recorded as `lint` (e.g., two entries on 2026-07-28), which was semantically wrong and not retrievable; from now on always use `schema`.
`grep "^## \[" log.md | tail -5` shows the latest 5 entries. Use absolute dates (today's date is available from the currentDate context).

---

## 7. Domain namespaces (current in this vault)

See each `Domains/*.md` hub for details. Current top-level domains:

- **[[Surgery Robotics]]** — the user's main research line: autonomous surgical robots, surgical scene reconstruction, predictive latent world models, surgical imitation learning. The richest (~100+ PDFs + several lit reviews).
- **[[Robotics]]** — general robotics / embodied intelligence learning: manipulation, VLA, world model, control, numerous university courses.
- **[[LLM & Deep Learning]]** — LLM / deep learning fundamentals and courses: Karpathy nn-zero-to-hero, Transformer/tokenizer, Lilian Weng's blog, Transformer Math.
- **[[Interview Prep]]** — preparation for research/engineering interviews at AI companies (OpenAI / Anthropic / AI-for-bio / AI-for-robotics etc.).
- **[[Qualifying Exam]]** — problem-by-problem solutions and topic analysis for three sittings of the ECE PhD qualifying exam (Spring 2024/2025/2026): classical control, sampled-data/digital control, state space, DSP transforms and filtering, random signals and Wiener, wavelets and filter banks. **Like [[Interview Prep]], a domain divided "by purpose rather than by topic"** (following §7.0: its concept pages additionally get research-line domains such as `Robotics` by topic).
- **[[Podcasts]]** — Lex Fridman, Whynot TV (Chinese-language ML interviews), Overthink (philosophy).
- **[[Projects]]** — hands-on projects such as Boardgame Robot, and resource lists.
- **[[Blog]]** — technical blog clippings: test-time compute, Transformer Math, paper writing.
- **[[_PLWM (subtopic)]]** — a Surgery Robotics subtopic. **No separate catalog**; its pages belong to the Surgery Robotics catalog.

When a new domain appears: create the `Domains/<New Domain>.md` hub, register it in this section, hook it into the [[Wiki/overview]] and [[index]] routers, and create `index/<New Domain> Catalog.md`.

### 7.0 Operational definition of `domains:`

**`domains:` = the domains the page "belongs to by topic", not "which domain the ingest that produced it came from".**

On 2026-08-02 it was found that this field had all along been filled in as ingest provenance: `Human Data` ([[Danfei Xu]]'s first-person human motion data) was tagged `[Podcasts]`, `Robot Manipulation` was tagged `[Projects]`, `ZeRO Optimization` was tagged `[Blog]`, `GRPO` was tagged `[Interview Prep]`. **88 entity/concept pages were not in any research-line domain at all**, and therefore did not appear in the Robotics / Surgery Robotics / LLM & Deep Learning catalogs.

This is precisely the **root cause** of the evidence in §5.0: [[Predictive Processing]] could not connect to [[_PLWM (subtopic)]] not because nobody wrote the link, but because at the time it only had `[Podcasts]`; it was not in the research-line namespace at all and could not serve as an anchor for the gate. Provenance information is carried by source cards and `## Appears in`; `domains:` does not need to record it on the side.

**Filling rule**: **add, do not replace**. A page can belong to several domains at once, and often does — `GRPO` is both an LLM topic and an interview topic → `[LLM & Deep Learning, Interview Prep]`. §6 already makes clear that an index is a **navigation view, not a declaration of ownership**, and duplicate registration across domains is deliberate design, so when adding a topic domain, **keep** the existing domain values.

**Fixed**: 49 pages had topic domains added, and the number outside research-line domains dropped from 88 to 39 (the remainder genuinely have no research-line affiliation: philosophy and ethics, AI-for-bio companies, project tools such as Stockfish / RunPod).

### 7.1 `domains:` controlled vocabulary and alias mapping

**`domains:` may only contain the 9 registered values above.** (Increased from 8 to 9 on 2026-08-16: `Qualifying Exam` added. The **single source of truth** for the controlled vocabulary is the `REGISTERED` list in `scripts/wiki_split_index.py`, which `wiki_normalize_domains.py` reuses; **adding a domain requires changing both that list and `ROUTER_DESC` in the same file**, otherwise pages of that domain will be silently discarded by `wiki_split_index.py`, neither entering a catalog nor being reported as drift — the same class of failure as "moving files makes pages permanently invisible to §5.2" warned about in §1.) When the index was split on 2026-08-02, this field was found to have drifted to **74 distinct values** (31 of 407 entity/concept pages used no registered value at all). The cause was that early batches filled in **topic tags** as domains — for example, [[Russ Tedrake]] had `Robot Control / Motion Planning` written in Chinese, and [[Kaiming He]] had `Computer Vision / Deep Learning`, also in Chinese. The same kind of drift also included Chinese/English splits (the Chinese term for reinforcement learning vs `Reinforcement Learning`) and near-synonym duplicates (`Surgical Robotics` vs the registered name `Surgery Robotics`).

**This is the same class of failure as `sources:`** (field has no controlled vocabulary → silent drift → everything downstream becomes inaccurate).

**✅ Cleaned up (2026-08-02)**: `scripts/wiki_normalize_domains.py --apply` rewrote **43 pages** in place (31 pages with no registered value + 12 pages mixing registered and stray values); `domains:` across the vault has converged from **74 values to 7**, all registered, and the script is idempotent (rerun shows 0 pending changes). The table below is retained as a **blacklist of historical values**: these values **must no longer appear in `domains:`**; if lint finds them again, it means there is new drift, and they should be converted per the table and changed back to registered values in place.

| Folded into | Historical values (do not add again; treat as pending cleanup if encountered; "(zh)" marks a value written in Chinese) |
|---|---|
| **Robotics** | Robot Learning · Robot Manipulation · Grasping · Control Theory · Control · Planning · Autonomous Systems · Autonomous Driving · Embodied AI · Embodied Intelligence · Behavior-based Robotics · Human Data · Imitation Learning · Deformable Object Manipulation · World Models · Reinforcement Learning · Robot Learning (zh) · Robot Control (zh) · Robot Manipulation (zh) · Robot Grasping (zh) · Robot Reinforcement Learning (zh) · Motion Planning (zh) · Motor Learning (zh) · Cloud Robotics (zh) · Human-Robot Interaction (zh) · Cross-Embodiment Learning (zh) · Meta-Learning (zh) · Reinforcement Learning (zh) · Imitation Learning (zh) · Deep Learning and Robotics (zh) · Generative Models and Robotics (zh) |
| **LLM & Deep Learning** | Deep Learning · Machine Learning · Computer Vision · NLP · Natural Language Processing · Transformer · Transformer Architecture · Large Language Model · LLM Post-Training · Fine-Tuning · Generative Models · Diffusion Models · Score Matching · Self-Supervised Learning · Representation Learning · Inference Optimization · Graph Learning · Research Infrastructure · Systems · AI Research · Deep Learning (zh) · Computer Vision (zh) · Self-Supervised Learning (zh) · Self-Supervised Representation Learning (zh) |
| **Surgery Robotics** | Surgical Robotics · Surgical AI · Medical Robotics |
| **Podcasts** | Philosophy of Mind · Cognitive Science · Predictive Processing · Philosophy of AI · AI and Cognition · AI Policy · Science and Technology Studies |

> ⚠️ **`AI Safety` and `Game AI` belong to LLM & Deep Learning, not Podcasts / Projects.** The initial version mapped them according to the context of the pages carrying the value (Shazeda Ahmed is an Overthink guest → Podcasts), with the result that [[Stefano Ermon]] (a Stanford professor of generative models) was also filed under Podcasts. **Topic values must be mapped by topic, not by whichever domain the page carrying them happens to belong to.**
>
> Similarly, `Reinforcement Learning` → Robotics is correct for two of three pages (CUHK, [[Inverse Reinforcement Learning (IRL)]]) but not for [[Stefano Ermon]] — that page has been manually changed to `[LLM & Deep Learning]`. **A single-valued mapping table cannot express context dependence; after the mechanical run, outliers must be reviewed by hand.**

**Tool**: `python3 scripts/wiki_normalize_domains.py [--apply]` (dry-run by default; exit code 1 when changes are pending, so it can be hooked into CI). After changing `domains:`, rerun `python3 scripts/wiki_split_index.py --apply` so the per-domain catalogs keep up — that script automatically rebuilds from `index/*.md` when `index.md` contains only the router, and can be run repeatedly.

---

## 8. Tools and tips

- **Obsidian graph view** to see the shape of the wiki (hubs / orphans).
- **Dataview**: generate dynamic tables from frontmatter (type/domains/updated/sources).
- **Marp**: generate slides directly from wiki content.
- The wiki is just a git repo — versioning/branching/collaboration come for free. The vault is configured to auto-commit every 30 minutes (see recent `vault backup` commits).
- Once it grows larger, full-text search over the wiki can be introduced (e.g., qmd, local BM25+vector), but at medium scale index + links are enough.

---

## 9. Quick instructions for future sessions

> When the user says "ingest this / process this source / add this to the wiki" → follow §5.1 (**first check §5.0 to determine which supervision tier applies**).
> When the user says "look up / ask the wiki / what does it say about this" → follow §5.2 (two hops: router → domain catalog).
> When the user says "lint / health check / find contradictions" → follow §5.3.
> When the user says "clear the backlog / batch ingest" → follow §5.1.2.
> At all times: link generously, flag contradictions, update the index of **the corresponding domain** + log, keep source cards thin.

**Two things that are known and deliberate** (do not "fix" them as bugs):

- **The Stop hook in §5.1.1 does not cover the historical backlog**, because it is based on the install watermark. This is deliberate — if it could see the backlog of 313 items, every session would be blocked (the loop guard only lets it through after 3 full rounds). The backlog is burned down manually via §5.1.2; the hook only handles increments.
- **The gate (§5.0) constrains only the batch low-supervision tier**; page creation is free in the human-in-the-loop tier. The gate exists to compensate for "nobody watching", and is not a universal page-creation standard.
- **No separate cards for the PDF layer; wait until a human has written notes** (user decision, 2026-08-03). The raw layer has **1,317 PDFs**, with the measured distribution: 213 are in directories already covered by a carded `.md` · 108 are named in card bodies · **996 are unattended** (= 627 course slide decks, belonging to 23 courses with zero notes; 369 papers/books, of which 135 belong to the Surgery Robotics main research line and 131 are in the abandoned `Interview/Deprecated/`).
  - **Do not propose batch ingest**, and do not propose creating "course-level cards" as a substitute — the user has explicitly said to write notes first and process afterwards. The division of labor in §0 is that **humans are responsible for sourcing**: a PDF becomes an ingestible source at the moment a human writes notes on it. Once written, the Stop hook in §5.1.1 will detect it automatically and require it to be added, with no special process needed.
  - These figures **need not be recounted**. If verification is really needed: set of carded `source_path` ∩ same-named PDF → direct coverage; a carded `.md` exists in the PDF's directory → collective coverage (note that survey filenames are not only `_SURVEY.md`; there are also ones like `JEPA-Survey.md`, so matching only the former will underestimate).
  - Also noting one data problem in the raw layer (**read-only, untouched**): `Robotics/Courses/Stanford-AA 203…` and `Stanford-AA203…` are duplicate directories for the same course, with 22 PDFs each.

- **The raw layer lagging behind the origin is a normal state; do not propose having the LLM fill the gap.** Measured on 2026-08-03, Overthink had published up to Ep180, while the vault's `Podcast/Overthink/` stops at Ep168, 12 episodes behind. The user explicitly chose to accept the lag. §0's "raw is read-only, sourcing belongs to humans" is the foundation of the three-layer architecture and is not to be breached to fill in a few episode summaries; moreover, the RSS description and the vault's structured "Topic Overview / Detailed Content / Key Takeaways" format do not come from the same source. **Once the user has added new episodes to raw themselves, proceed with regular ingest.**
