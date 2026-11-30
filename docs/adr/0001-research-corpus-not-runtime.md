# ADR 0001: AI-OS-1 is a research corpus with no runtime code

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

The project designs a model-aware inference OS for DeepSeek V4 Flash on two or more NVIDIA DGX Spark boxes. The first public commit (e63d0c7, 2026-08-14) contains a paper, schemas, a forum, an ontology, a ledger and a writing brief, and no source tree.

## Decision

Keep the repository as a research corpus. `PAPER.md` is the source of truth. There is no `src/`, no container and no engine fork in the tree. Implementation starts only after the Phase 0 measurements in the paper's lab plan. Contributions are forum posts, schema-preserving edits or lab Observations.

## Consequences

### Positive

- A reader cannot mistake a design for a working system. README says "There is no container that runs the OS in this tree."
- Review effort stays on the paper, schemas and ledger.
- Non-goals (kernels, DwarfStar fork, Dockerfiles, weekend prototype) are enforced in `AGENTS.md` and `CONTRIBUTING.md`.

### Negative

- Nothing in the repo can be run or benchmarked. Every hardware-dependent number stays a prior until Phase 0 is done elsewhere.
- A contributor with a prototype has no home for it in this tree.

## Alternatives considered

- A runnable prototype in the same repo: rejected by AGENTS.md ("Implement DwarfStar kernels, MMA, Docker, or a weekend prototype as if it were the OS" is a Do-not).
- A DwarfStar fork: rejected, see ADR 0002.

## Evidence

- README.md ("What it is not", "There is no `src/` on purpose", "Status")
- AGENTS.md (Do / Do not)
- CONTRIBUTING.md ("What not to send")
- PAPER.md section 1 (document status)
- commit e63d0c7
