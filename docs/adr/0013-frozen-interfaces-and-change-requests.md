# ADR 0013: Interfaces are frozen and change only through CHANGE_REQUEST rows; each paper heading has one owner

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

The paper was produced by eleven workitems. Silent edits to the schemas or to a heading owned by another workitem would break coherence.

## Decision

Freeze `forum.post`, `confidence.rubric`, `affinity.graph`, `budget.vector` and `adapter.dwarfstar`. Signature changes go through `research/ledger.md` as CHANGE_REQUEST rows (CR-1 to CR-4 exist). `workitems.json` assigns exclusive heading ownership (W1 to W11); two workitems must not rewrite one heading. `forum.post.v0` grew to v0.1 via CR-4 (`relations[]` and `EvidenceBody.verb`) after critic defect D-005. The adapter is a hook/refuse table in the paper and deliberately not a JSON schema.

## Consequences

### Positive

- Changes are visible and reviewable.
- Schemas use `additionalProperties: false` on the main objects.

### Negative

- Version naming is inconsistent between files (see assumptions): the paper's closing line says `forum.post.v0`, while schemas/README says v0.1 after CR-4.
- The schema files do not carry a version field.

## Alternatives considered

- Silent schema edits (rejected by AGENTS.md and CONTRIBUTING).
- A JSON schema for the DwarfStar adapter (schemas/README: do not add fields the engine does not export).

## Evidence

- workitems.json
- schemas/README.md
- research/ledger.md (CHANGE_REQUEST log)
- PAPER.md 15.1, 15.2, end note
- research/critic/iter1.json (D-005), iter2.json
- AGENTS.md (Frozen interfaces)
- commit e63d0c7
