# wiki_LLM_RAS

An LLM-maintained knowledge base for **robot-assisted surgery (RAS)**, robot learning, and the deep-learning background behind them, plus the paper library it was compiled from.

## Layout

| Path | Contents |
|---|---|
| `LLM Wiki.md` | The method: how an LLM agent incrementally compiles raw sources into a persistent, interlinked wiki. |
| `Wiki/` | The compiled knowledge base (Obsidian markdown with `[[wikilinks]]`). |
| `Wiki/overview.md`, `Wiki/index.md` | Entry points. |
| `Wiki/Concepts/` | Concept pages (methods, ideas, terms). |
| `Wiki/Entities/` | People, labs, models, datasets, systems. |
| `Wiki/Sources/<Domain>/` | One short card per source (paper, lecture, podcast, blog post). |
| `Wiki/Domains/`, `Wiki/index/` | Per-domain overviews and per-domain indexes. |
| `Wiki/Syntheses/` | Cross-source syntheses. |
| `Wiki/Templates/` | Page templates. |
| `Wiki/CLAUDE.md` | Schema and workflows (ingest / query / lint) the agent follows. |
| `Papers/Robotics/` | Robotics paper PDFs (`Papers/`) and surveys (`Survey/`), grouped by topic. |
| `Papers/Surgery Robotics/` | Surgical-robotics paper PDFs, grouped by theme and lab (01-13). |

## Notes

- Open the repository folder as an Obsidian vault for working wikilinks and graph view.
- Source cards point to longer per-paper reading notes (`Notes_*`) that are **not** included here, so those links are unresolved.
- The wiki was originally written in Chinese and machine-translated into English.
- Paper PDFs remain the property of their authors and publishers and are included for research reference only.
