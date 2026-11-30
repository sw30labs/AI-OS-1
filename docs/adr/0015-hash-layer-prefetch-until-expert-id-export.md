# ADR 0015: Use hash-layer prefetch and the compiled hotlist until DwarfStar exports expert ids

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

Per-token expert ids on the CUDA-Spark path are not exported by DwarfStar as a stable API. Layers 0-2 of Flash are hash-routed, so their experts are a function of token id (first-party).

## Decision

Do not wait for an engine patch and do not infer ids from timings (H-eng-1, C1, not used). Until CR-1 lands, affinity updates use hash routing on layers 0-2 (prefetch from the prompt token ids before the first forward) and whatever counters the streaming hotlist already exposes. If the engine will not export ids, AI-OS-1 falls back to the compiled hotlist and hash layers only (paper Decision D6).

## Consequences

### Positive

- Real prefetch value on three layers from day one.
- The expert-id dependency is explicit as a risk and CHANGE_REQUEST.

### Negative

- Affinity on the other layers is uniform prior or hotlist only; the graph may be thin until CR-1.
- Resting D1, D3 and D6 on C2 for expert-id availability.

## Alternatives considered

- Wait for the engine patch.
- Timing-based inference of expert ids.

## Evidence

- PAPER.md 6.3 (CHANGE_REQUEST), 7.2 (cold start), 13 (D6), 14 (Q3), 15.2 (CR-1), 15.4 (H-eng-1)
- research/ledger.md
- commit e63d0c7
