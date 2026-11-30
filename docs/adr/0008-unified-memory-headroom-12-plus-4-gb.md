# ADR 0008: Budgets reserve 12 GB for the OS and 4 GB for scratch on every 128 GB box

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

CPU and GPU share one 128 GB LPDDR5x pool at 273 GB/s on a Spark. The paper treats a research worker that pins 8 GB next to a 110 GB 1M-context Session as an isolation bug.

## Decision

Use a fixed headroom of 12 GB OS plus 4 GB scratch in all v1 budgets (paper Decision D10). Never budget to 128.0 GB. The Resource Intelligence Layer publishes `resource.obs.agent_tax` and a policy snapshot may cap research workers to a CPU set and memory ceiling.

## Consequences

### Positive

- All working-set tables use one comparable constant (for example q2 at 64k is 97.7 GB).
- Makes CPU-side agents a first-class budget item.

### Negative

- The paper labels the number C2 taste. It may be too tight or too loose until RIL meters replace it.

## Alternatives considered

- Budget to full 128 GB (rejected in D10).

## Evidence

- PAPER.md 2.2 (working-set walk), 8, 13 (D10)
- commit e63d0c7
