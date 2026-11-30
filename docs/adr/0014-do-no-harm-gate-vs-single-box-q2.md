# ADR 0014: The lab gate is do-no-harm versus single-box q2 Flash, with quality scored separately from speed

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

Single-box DwarfStar q2 is the engine baseline (825.76 prefill and 18.05 t/s generation at 2k, 13.84 t/s at 64k). The Porter note calls it the primary substitute: any OS that cannot beat it on a fitting model substitutes for itself.

## Decision

Adopt the gate of paper 11.3 (Decision D8). A configuration fails if it mismatches the frozen greedy continuation set for `byte_identical` Sessions, decodes below 0.95x the engine table at 2k or 64k when `single` was available, selects `pp_tcp` decode on fitting q2 without a superseding compiled Challenge, or OOM-kills a second Session instead of refusing it. Quality (continuation match, `ds4-eval` q1-q4 gate, optional KL) is never blended into speed. TP and DSpark Sessions are outside the byte-identical gate and are reported in a separate table. Phase 0 must reproduce the README Spark q2 table first.

## Consequences

### Positive

- A clear stop condition: speedups are allowed, slowdowns of the happy path are not.
- Metrics are collectable with `ds4-bench`, `ds4-eval`, adapter counters and `ethtool`.

### Negative

- The gate needs a two-Spark lab that has not been run.
- The `ds4-eval` token-count expectations are quoted from the DwarfStar README (q1 2048, q2 438, q3 666, q4 FAILED 2048); the paper's critic fixed an earlier uncited claim.

## Alternatives considered

- A blended quality-per-watt score (rejected in D8).
- Mixing quality into the speed score.

## Evidence

- PAPER.md 11.1-11.4, 13 (D8), 12 (Phase 0)
- research/porter-five-forces.md (section 4)
- research/critic/iter1.json (D-006), iter2.json
- commit e63d0c7
