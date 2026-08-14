# Forum

Append-only knowledge graph plus a pub/sub contract. Not a blackboard of current beliefs. Not runtime state.

Lab storage is this directory. A later service can ingest the same objects.

## Layout

```text
forum/
  README.md
  index.jsonl          one line per post, newest last
  2026/<id>.json       full ForumPost bodies
```

## Consult (v1 is grep plus the index)

- Has X been tried? Search Experiments and the `discarded` fields in `research/inner-loops/`.
- Best supported Claim on Topic T? Filter `index.jsonl` by topic and `body_type=Decision|Claim`, sort by confidence then recency, attach open Challenges.
- Open Challenges on Claim C? `relations.verb=challenges` and `relations.target=C`.

## Grain

Decisions and Experiments are the consult default. Observations roll up. Per-token posts are a drown. A fresh agent must recover `DoNotPPDecode` from one query on `sched.budget.decode`.

## Perimeter

Scheduler, placement, and RIL subscribe to `sched.*`, `placement.*`, `resource.obs.*`. They consume only PolicySnapshots compiled from ratified Decisions. A research worker that writes a Slice map directly is out of contract.
