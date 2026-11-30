# ADR 0005: Expert streaming is a capacity and cold-start mode, not the decode default for a fitting model

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

DwarfStar streams routed experts from SSD with a cache. Every decode token re-routes, so misses are paid per token. The paper's miss model: a 5% miss on 1.81 GB of active expert weights is about 90 MB, about 26 ms at 3.5 GB/s NVMe (UNVERIFIED, C2), on a token that took about 55 ms.

## Decision

Do not stream a model that fits. Use streaming and pin sets only when streaming is the only way to run (q4 on one box, Pro on 128 GB) or for an intentional oversubscribe. Do not swap experts of a fitting q2 to make room; preempt Sessions instead. Do not pick the 32 GB pin budget by taste when DwarfStar's automatic budget is in play; the 32 GB flag is an Experiment. Miss rate enters admission only as time (`t_miss_ms`).

## Consequences

### Positive

- Avoids inventing a miss rate that the admit rule would have forbidden.
- Keeps the 273 GB/s memory path as the remaining bound.

### Negative

- Ruling out streaming for fitting models forgoes any benefit if the lab later measures that streaming q2 beats resident q2 (the paper names that as a counter-experiment that would falsify the rule).
- 3.5 GB/s NVMe is a prior only.

## Alternatives considered

- Stream everything and treat RAM as a cache (paper 4.3).
- Preempt by evicting experts from a resident model (rejected in 9.4).

## Evidence

- PAPER.md 2 (second counter-experiment), 4.3, 7.3, 9.1, 9.4, 15.3 (L1)
- commit e63d0c7
