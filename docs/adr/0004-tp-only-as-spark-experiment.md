# ADR 0004: Spark-to-Spark tensor parallelism is an Experiment, never a default, and CUDA TP is forbidden on Spark

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

DwarfStar Mac TP gives 50/50 routed-expert ownership with replicated dense/attention/shared layers and 16-24 KB partial sums per sync gate. CUDA TP is intra-server on even GPU counts, and the DwarfStar README says a DGX Spark must not be started with `--cuda-tensor-parallel`. A Spark-to-Spark TP transport over CX7 is not a published DwarfStar feature.

## Decision

Treat Spark-to-Spark TP as a possible future Assembly kind (`tp_rdma` or `tp_tcp`) that AI-OS-1 may request only as an Experiment (Phase 3). Never start `--cuda-tensor-parallel` in any Spark lab note. Do not TP q2 over TCP just because two boxes exist. The default for the open question Q1 is to run q4 as PP-capacity only with a live Challenge, until a TP path exists and the hop is shown to be hidden.

## Consequences

### Positive

- The design does not assume an engine capability that does not exist (CR-3).
- The hop model gives a falsifiable rule: at 0.45 ms per layer, 43 layers add 19.4 ms and TP q2 drops to about 13.4 t/s; at 1.0 ms it drops to about 10.2 t/s (both hop values UNVERIFIED).

### Negative

- q4 on Spark may be limited to PP-capacity, which the SLO gate is expected to fail.
- Quality: TP reduction order is not byte-identical to single-box, so TP Sessions live outside the byte-identical gate.

## Alternatives considered

- Static 50/50 expert split as the last word: rejected because top-6 routing is clustered and a cut through a hot clique sends 16 KB the wrong way on every layer (paper 4.2, D3).
- Waiting for the engine before designing: not chosen, the Assembly kind `tp_rdma` is kept as a hole.

## Evidence

- PAPER.md 2 (P2), 4.2, 6.2, 12 (Phase 3), 14 (Q1), 15.2 (CR-3), 15.4 (H-place-2)
- AGENTS.md ("Start --cuda-tensor-parallel")
- schemas/session-slice-assembly.schema.json (Assembly.kind enum)
- commit e63d0c7
