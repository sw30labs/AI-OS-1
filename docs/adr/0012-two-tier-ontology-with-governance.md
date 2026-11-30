# ADR 0012: A two-tier ontology: frozen core types and closed verbs, ratified extensions

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

Research vocabulary will grow (HotSet, CacheColor, HopTax and others). The brief requires a stable core now and ratified, not ad hoc, extension later.

## Decision

Tier 0 has 15 frozen types (Agent, Loop, LoopInstance, Topic, Hypothesis, Experiment, Observation, Evidence, Claim, Decision, Challenge, OpenQuestion, Artifact, ConfidenceAssessment, OntologyTerm) and 13 closed relation verbs. Tier 1 extension terms need a definition, a parent, one worked example and one Hypothesis, and become usable in `api.sched.admit` field names only after `ratifies`. `BudgetVector` and `Assembly` are treated as ratified for the lab. `TokenClass` is explicitly not a v1 API field. A governance service checks collisions and synonyms and never silently renames core types; it is specified in the paper and not implemented.

## Consequences

### Positive

- Core names stay stable for scheduler and forum.
- Unratified terms can live in ledgers without leaking into the external API.

### Negative

- The governance service does not exist, so ratification is manual.
- Ontology collision checking is string-based; embeddings are optional and C1.

## Alternatives considered

- Freeze all vocabulary (rejected by the brief).
- Free-form terms with OWL-style modelling (the brief says do not write six pages of OWL).

## Evidence

- ontology/core.md, ontology/extensions.md
- PAPER.md 10.2
- prompts/handoff-model-aware-inference-os.md (section 1c)
- forum/2026/*.json (ontology_types use core types only)
- commit e63d0c7
