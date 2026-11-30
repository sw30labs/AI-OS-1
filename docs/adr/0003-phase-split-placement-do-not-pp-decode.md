# ADR 0003: Phase-split hybrid placement: single-box decode for fitting q2, PP only for prefill or capacity

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

Flash q2 GGUF is 80.8 GiB and fits a 128 GB Spark with 12 GB OS headroom and 4 GB scratch. DwarfStar documents PP as a capacity and long-prefill tool; on two M5 Max machines over Thunderbolt 5 it reports prefill up to 1.85x and decode falling from 30.59 to 24.67 t/s (-19.4%). Decode cannot pipeline micro-batches of one Session because token N+1 needs token N's logits.

## Decision

Adopt the phase-split hybrid (paper Decision D2, inner loop L1). For Flash q2 on a fitting box, decode runs as a `single` Assembly on a decode-home. PP is legal for prefill with a timed layer cut (from `--debug` hop telemetry, not n_layers/2) and for models that do not fit. After a PP prefill, gather KV to a decode-home if predicted gather cost is below the predicted remaining PP-decode tax. Flash q4 needs a TP pair if a Spark transport exists, else PP as a capacity fallback expected to fail the SLO gate. N-box clusters are replica groups (q2) or TP pairs (q4), not an N-wide expert-parallel fabric. The Claim `DoNotPPDecode` records this and the scheduler denies `pp_decode_forbidden`.

## Consequences

### Positive

- Avoids the documented PP decode tax on a model that already fits.
- Worked example: for a 200k prompt, gather is about 171 ms at the 16 GB/s prior versus about 69 extra seconds of PP-decode tax on 4000 tokens (paper 7.4).
- Gives the second box a job (replica decode-home or prefill helper).

### Negative

- The key hop-cost inputs are C2 priors on Spark (8 ms PP hop, 16 GB/s KV payload). If Phase 0 measures a far smaller hop, the thesis weakens (paper Problem statement counter-experiment).
- Standing prefill/decode pools are not available as a default, which gives up datacenter-style PD goodput.

## Alternatives considered

- Always PP; always 50/50 TP; N-wide expert parallelism (Wide-EP); standing DistServe-style PD pools as default (D2 rejects).
- Layer cut by index (0:21 / 22:output): rejected because layers 0-1 are SWA, 0-2 hash-routed and CSA/HCA alternate (paper 4.1).
- PP-decode as accelerator: recorded as a dead end (`dead-pp-as-decode-accelerator`).

## Evidence

- PAPER.md 2 (P1-P3), 3.3, 4.1, 6.2, 7.3, 7.4, 13 (D2), 15.3 (L1), 15.5
- forum/2026/claim-donotppdecode.json, dec-d2.json, loop-l1.json, dead-pp-as-decode-accelerator.json
- research/ledger.md (dead ends)
- commit e63d0c7
