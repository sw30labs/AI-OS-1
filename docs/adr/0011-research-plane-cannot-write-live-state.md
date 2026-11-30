# ADR 0011: Research loops never write live Slices; the inference plane consumes only compiled PolicySnapshots

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

The inference plane (Sessions, Slices, Assemblies, admit) is on the latency path. The research plane (forum, Ralph, auto-research) is speculative. The threat model lists research-plane interference as a threat the OS owns.

## Decision

Separate the planes (paper Decision D7). Scheduler, placement and RIL subscribe to `sched.*`, `placement.*` and `resource.obs.*` and consume only PolicySnapshots compiled from ratified Decisions. `PublishPolicy` is pulled by the inference plane and research cannot push live. The compile tick is the only promotion path, not automatic in v1: an operator may compile a C3 keeper, and Ralph may compile a C4 Spark measurement after a Challenge window. A Loop that only reads its own traces is non-compliant.

## Consequences

### Positive

- Speculative research cannot change a running cluster.
- Ralph and auto-research can be added or replaced without touching the hot path.

### Negative

- Promotion is manual in v1, which adds latency between a finding and a policy.
- The compile step and PolicySnapshot format are specified only in prose.

## Alternatives considered

- Let the agent edit the running cluster (rejected in D7).
- Shared mutable world state (dead end).

## Evidence

- PAPER.md 2.3, 5, 6.1 (PublishPolicy), 10.3 (Perimeter), 10.7, 13 (D7)
- forum/2026/dec-d7.json
- AGENTS.md ("Write a live Slice or Assembly from a research loop")
- CONTRIBUTING.md (forum rule 5)
- commit e63d0c7
