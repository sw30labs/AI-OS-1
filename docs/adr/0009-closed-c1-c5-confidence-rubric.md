# ADR 0009: One closed C1 to C5 confidence rubric for every claim, loop and agent

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

The research fabric mixes published hardware numbers, first-principles models and simulations. The writing brief forbids private scales and unsourced performance claims, and the critic scores evidence proximity.

## Decision

Use one closed rubric: C1 speculation, C2 plausible, C3 supported, C4 corroborated, C5 settled. Original mechanisms start at C2, reach C3 with an analog, envelope or simulation, and cannot be C4/C5 without a lab on DwarfStar + Flash + Spark. Published DwarfStar/NVIDIA/DeepSeek numbers are C4 for the exact quantity and C2 if extrapolated. Unsourced quantitative hardware or model claims are marked `UNVERIFIED` at C2 or below. A Decision resting on C1/C2 lists it as a risk. Confidence is revised, never silently overwritten. No second scale or new enum.

## Consequences

### Positive

- Every claim is comparable and gated (only C4+ may become a scheduling heuristic).
- The rubric is a JSON-schema enum in `forum-post.schema.json`.

### Negative

- Adding a grade or finer scale requires a CHANGE_REQUEST.
- Grading is by convention and by critic pass, not by tooling.

## Alternatives considered

- Per-loop private scales (rejected by the brief and CONTRIBUTING).
- Finer grades as an enum: allowed only as a note.

## Evidence

- schemas/confidence.md
- PAPER.md 10.1
- CONTRIBUTING.md (Confidence)
- schemas/forum-post.schema.json (confidence enum)
- prompts/handoff-model-aware-inference-os.md (section 1b)
- commit e63d0c7
