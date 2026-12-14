---
type: entity
category: system
aliases:
  - LeRobot
  - lerobot
  - 🤗 LeRobot
  - LeRobotDataset
domains:
  - Robotics
tags: [entity, system, open-source, dataset-format, imitation-learning, tooling]
updated: 2026-09-29
sources: 1
---

An open-source robot learning library and **dataset format** maintained by [[Hugging Face]]. In the material this vault has ingested, it appears mainly in the latter role: `LeRobotDataset` has become the de facto interchange format for teleoperated demonstration data ([[Teleoperation]]), and both community datasets and the fine-tuning pipeline (`lerobot_train`) for [[Vision-Language-Action Model (VLA)]] are organized around it.

## Key Facts

- **The v3.0 storage layout is its design choice with the greatest engineering consequences**: an episode is **not a standalone file**, but a contiguous run of rows in a shared `data/**.parquet` plus a `(from_timestamp, to_timestamp)` window in a shared `videos/**/*.mp4`; `codebase_version` in `meta/info.json` declares the version, `meta/tasks.parquet` stores the task text and `task_index`, and `meta/stats.json` stores the aggregate statistics.
- **"Trimming a dataset" therefore means changing pointers, not pixels**: cutting the first k frames of an episode = `from_timestamp += k/fps` + k fewer parquet rows, without touching a single byte of the mp4. Deleting an episode means deleting its rows and renumbering the remaining episodes `0..N-1`; the deleted video segment stays in the mp4 as unreferenced bytes. This property is the whole reason [[LeRobot Dataset Editor]] can ensure that a dataset "is still read correctly by `LeRobotDataset` / `lerobot_train` / Rerun after editing".
- Correspondingly, any modification requires **recomputing the derived fields**: `frame_index`, `timestamp`, the global `index`, `episode_index`, `dataset_from_index` / `dataset_to_index`, the video windows, and the per-episode and aggregate statistics. The library itself exposes `get_feature_stats` / `aggregate_stats`; external tools must reuse them to write statistics that are **bit-for-bit consistent** with those on the training side.
- The official library also provides `dataset_tools.delete_episodes`, which works by **writing a new copy** (and can therefore reclaim the bytes); this and "changing pointers in place" are two different trade-offs.
- The v2.x and v3.0 layouts are incompatible, and third-party tools generally support only one of them.

## Related

- [[Hugging Face]] —— the maintainer
- [[Teleoperation]] —— where the data it carries comes from
- [[Demonstration Data Curation]] —— its format determines how cheap curation operations can be
- [[Behavior Cloning]] · [[Imitation Learning]] —— downstream uses
- [[Vision-Language-Action Model (VLA)]] · [[π₀ (pi-0)]] —— consumers via the fine-tuning pipeline
- [[DROID]] —— a large-scale teleoperation dataset, sitting with the LeRobot format in the same "demonstration data infrastructure" layer

## Appears in

- [[LeRobot Dataset Editor]] —— the first card in this vault to take the LeRobot v3.0 data layout as its subject; the "change pointers, not bytes" argument comes from this source
