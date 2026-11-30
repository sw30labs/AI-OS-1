# ADR 0007: Admission uses a phase-split budget vector with a p50 reservation, a p95 hard cap and a closed deny list

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

A 128 GB unified-memory box shares weights, KV, OS, CUDA scratch, DSpark and any CPU agents. Inner loop L3 compared four admit policies on 800 arrivals with a mix of chat, agent, think and long Sessions and a 32-live cap: peak (384 admitted, 0 OOM), p95 only (413, 39 OOM), phase current-KV (402, 28 OOM), phase plus p50 floor plus p95 cap (383, 0 OOM).

## Decision

Adopt the frozen `budget.vector.v0` and the admission rule of paper 9.3 (Decision D4). Reserve decode-home memory at predicted p50 KV plus resident bytes, cap at predicted p95, and deny before the first prefill chunk when no decode-home fits. The closed DenyReason set is `no_decode_home`, `p95_kv_exceeds`, `predicted_tps_below_slo`, `pp_decode_forbidden`, `dspark_plus_ctx_exceeds`, `quality_unsatisfied`. Decode time is modelled as `t_mem + t_miss + t_hop`. On misprediction (`meas_tps` under 0.85 of predicted for 64 tokens, or KV over p95) offload, then preempt, then kill. Admission uses predictors (C2/C3); retune uses meters (C4).

## Consequences

### Positive

- Safety matches the peak policy with zero OOM in the toy mix.
- The vector places reservations per phase, so a PP prefill can release one box after gather instead of stranding a decode-home.
- Refusal reasons are enumerable for the admit-refuse metric.

### Negative

- On the toy mix the keeper does not admit more than peak (383 vs 384); the paper says its value is where the reservation sits, not admit rate.
- `gen_p50`/`gen_p95` defaults (chat 512/2k, agent 4k/16k, think 16k/32k) are a guess until real traces exist.
- KV bytes use the C2 prior of 3.5 GB per 256k tokens until `kvcache_bytes` is measured.

## Alternatives considered

- Scalar peak held on all ranks for the whole Session, current-KV-only admit (OOM 28), p95 only (OOM 39).
- SLO of 1.00x or an absolute 12 t/s: the default is 0.95x the engine table (Open Question Q4).

## Evidence

- PAPER.md 9.1-9.4, 13 (D4), 15.3 (L3), 14 (Q2, Q4)
- schemas/budget-vector.schema.json
- forum/2026/dec-d4.json, loop-l3.json
- commit e63d0c7
