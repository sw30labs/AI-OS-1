# ADR 0017: Phase 0 measurements gate every scheduling heuristic

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

Many numbers in the paper are C2 priors: KV per token, NVMe rate, PP hop, RDMA gate, CX7 payload efficiency. The paper says original mechanisms cannot be C4/C5 without a lab.

## Decision

Run Phase 0 before implementing: reproduce the DwarfStar Spark q2 table, measure `kvcache_bytes` at 2k/16k/64k/256k, measure CX7 RTT and a 16 KB ping-pong over TCP, confirm `--cuda-tensor-parallel` refuses on Spark, and export or log expert ids for 10k tokens each of Promessi Sposi and a code corpus. Until those three measurements replace the C2 priors, do not compile a scheduling heuristic (docs/READING.md). Phase 0 leaves nothing to auto-research. The phases then proceed: 1 OS without a new transport, 2 affinity and streaming as capacity, 3 Spark TP as Experiment, 4 N=4 if hardware exists.

## Consequences

### Positive

- Priors are replaced by meters in a defined order.
- Auto-research is confined to named variables per phase.

### Negative

- Nothing downstream can be promoted beyond C3 until hardware time is spent.
- Phase 0 depends on two Sparks that the repo does not show as available.

## Alternatives considered

- Prototype first and measure later (non-goal, AGENTS.md).
- Let auto-research own Phase 0 (paper: it owns nothing there).

## Evidence

- PAPER.md 12, 14 (Q2), 15.2 (CR-2), 15.4
- docs/READING.md (If you will measure)
- CONTRIBUTING.md (What to send)
- commit e63d0c7
