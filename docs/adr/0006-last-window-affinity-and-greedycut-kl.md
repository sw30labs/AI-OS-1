# ADR 0006: Affinity graph updated by last-window counts; GreedyCut-KL only when sharding is required

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

Placement needs an expert affinity graph. The paper compared update rules on a synthetic Zipf plus top-6 router with class switches (inner loop L2, 20 windows of 2000 tokens, hot-set 48). Next-window hit mean: last window 0.688, last two windows 0.685, EMA 0.3 0.689, EMA 0.7 0.672, class-conditioned 0.636.

## Decision

Use the last window of 2048 tokens as the default update rule (paper Decision D3). Leaving the window is the only decay. Token-class-conditioned graphs are an extension term and not a v1 API field. When sharding is required, run GreedyCut-KL (greedy seed with lambda 0.7, then Kernighan-Lin refine, max 8 passes, stop under 1% gain). If the model fits one node in decode, do not shard; the graph still drives hash-layer prefetch, a hot-set drift watchdog (Jaccard 0.5), gather-target choice and cache colors. An expert moves only after four consecutive windows outside the node's top-k, with predicted hit-rate gain of at least 0.05 and move cost below predicted savings over 2048 tokens.

## Consequences

### Positive

- Simple rule with no second time constant.
- The thrash rule and hysteresis limit placement churn.

### Negative

- The evidence is a synthetic and C3; real Flash routing may be flatter or more peaked than Zipf-40.
- Lambda 0.7 is C1 and must not become an invariant.
- Last-window and EMA 0.3 were within 0.001 of each other in the table, so the choice rests on the class-switch behaviour, not on the mean.
- The repo contains a conflicting statement of the keeper, see Calls for Pedro in the PR.

## Alternatives considered

- Slow EMA, last two windows, fast EMA (a legal Experiment), class-conditioned graphs (lost on this draw, needs a ratified TokenClass).
- Static 50/50 by expert id (incomplete, ADR 0004).

## Evidence

- PAPER.md 7.1-7.5, 13 (D3), 15.3 (L2), 14 (Q7)
- forum/2026/dec-d3.json, loop-l2.json
- schemas/affinity-graph.schema.json
- research/inner-loops/results.json (keepers.affinity says "EMA default", conflicting)
- README.md (Keepers table)
- commit e63d0c7
