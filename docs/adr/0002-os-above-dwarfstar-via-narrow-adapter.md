# ADR 0002: The OS sits above DwarfStar and touches it only through a read/hint/refuse adapter

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

DwarfStar (antirez/ds4) already ships asymmetric quants, SSD expert streaming, layer-sliced pipeline parallelism (PP) over TCP, Mac tensor parallelism (TP) and intra-node CUDA TP. Its distributed protocol is trusted-network, no auth, same commit on all ranks. The paper's own related-work section argues vLLM, SGLang, TGI, Dynamo and Kubernetes do not treat routed expert ids and CX7 hop tax as scheduled resources.

## Decision

AI-OS-1 is an OS above DwarfStar, not a fork, not a vLLM port and not a Kubernetes operator (paper Decision D1). The adapter is the only engine-facing surface. It may read layer maps, `--layers` coverage, SSD cache counters, `kvcache_bytes`, `--debug` hop telemetry, DSpark counters and continuation fixtures. It may write hints using existing flags (`--layers`, roles, prefill chunk/window, KV snapshot/load, pin sets). It refuses to hook kernel bodies, quant recipes at runtime, sampler math, tokenizer, the unauthenticated protocol, and `--cuda-tensor-parallel` on Spark. AI-OS-1 introduces no second activation protocol or KV format.

## Consequences

### Positive

- Scope stays small and engine work is not duplicated.
- If DwarfStar absorbs a feature, the OS can consume it instead of reinventing it (Porter note, position 2 and 5).
- The refuse list is explicit and testable.

### Negative

- Everything depends on one engine author. The Porter note rates supplier power Very high and names DwarfStar the most concentrated software supplier.
- Expert-id export does not exist on the CUDA-Spark path (CR-1), so affinity data is limited, see ADR 0015.
- Inherits the trusted-network, no-auth data path as a lab invariant.

## Alternatives considered

- vLLM port, from-scratch engine, Kubernetes as scheduler (all listed as rejected in D1).
- Multi-engine support: the Porter note calls it a different product and a concession to NVIDIA's Dynamo layer.
- Gang-scheduled `ds4` ranks under Kubernetes: described in PAPER 4.4 as a runbook that cannot refuse, rehome or publish router entropy.

## Evidence

- PAPER.md 3.1-3.6, 4.4, 5.4, 6.3, 13 (D1)
- forum/2026/dec-d1.json
- research/porter-five-forces.md (sections 2.4, 6, 9)
- CONTRIBUTING.md (What not to send)
- commit e63d0c7
