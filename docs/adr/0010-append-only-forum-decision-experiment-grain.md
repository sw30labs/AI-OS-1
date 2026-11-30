# ADR 0010: Knowledge lives in an append-only forum at Decision and Experiment grain, stored as files in the repo

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

Ralph-style outer loops and Karpathy-style inner loops need a shared place to ask whether something was tried. Inner loop L4 compared post-per-event (5000 posts), per-experiment (40) and per-Decision (12) by how many posts a fresh agent must scan to recover `DoNotPPDecode`.

## Decision

Use an append-only forum (paper Decision D5): files under `forum/YYYY/<id>.json` validated against `schemas/forum-post.schema.json`, plus one line per post appended to `forum/index.jsonl`. Challenge forks and `supersedes` is explicit; old files are never rewritten. Decisions and Experiments are the consult default; Observations roll up per Experiment or per 10 s bin. Consult in v1 is grep plus the index (`has_tried`, `best_claim`, `open_challenges`). Wins and dead ends both publish; repeating a dead end without citing it is a process defect. There is no shared mutable world-state file.

## Consequences

### Positive

- A fresh agent can recover `DoNotPPDecode` from one query on `sched.budget.decode`.
- Storage is plain files, which can be ingested later by a service.

### Negative

- Per-token or per-event posts are not allowed as the consult default, so fine-grained history is lost unless rolled up.
- Consult quality depends on grep and a small index; the paper says it is not a reasoner.
- Only 12 posts exist, and D6, D8, D9 and D10 have no forum post (see assumptions).

## Alternatives considered

- Post per event: rejected (H-fab-1 false).
- A mutable blackboard of current beliefs: rejected, listed as a dead end.

## Evidence

- PAPER.md 5.3, 10.3, 13 (D5), 15.3 (L4), 15.5
- forum/README.md, forum/index.jsonl, forum/2026/*.json
- schemas/forum-post.schema.json
- CONTRIBUTING.md (How to add a post)
- commit e63d0c7
