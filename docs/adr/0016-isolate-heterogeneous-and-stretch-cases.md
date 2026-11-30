# ADR 0016: Mac Studio, Flash q4/mxfp4 and Pro are isolated stretch cases outside the Spark admit set

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

The lab may not own a 512 GB Mac Studio. Flash q4 is 153.3 GiB, mxfp4 about 156 GB and Pro is 1.6T/49B; none fits a 128 GB Spark.

## Decision

Design the Spark OS around two or more 128 GB Sparks and Flash q2. A 512 GB Mac Studio is an isolated capacity node for Pro, outside the Spark CX7 admit set, with an optional Forum Topic `fabric.hetero.mac` the v1 scheduler policy does not read (paper Decision D9). Pro on Spark clusters is a stretch case after q4 TP is real. Phase 4 (N=4) does not use Wide-EP.

## Consequences

### Positive

- The core design does not depend on hardware the lab may lack.
- Keeps the happy-path claims limited to Flash q2.

### Negative

- Heterogeneous setups (for example Spark prefill and Mac decode, called EXO-style in the Porter note) are not scheduled by v1.

## Alternatives considered

- Design around the 512 GB node (rejected in D9).
- A general N-wide expert-parallel fabric (rejected, D2).

## Evidence

- PAPER.md 2.2, 7.4, 12 (Phase 4), 13 (D9)
- research/porter-five-forces.md (section 4)
- commit e63d0c7
