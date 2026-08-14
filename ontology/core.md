# Tier 0 — stable core

Do not proliferate synonyms. Never silently rename these types.

## Types

| Type | Meaning |
|---|---|
| `Agent` | A reasoning or systems actor (human, Ralph instance, auto-research worker, scheduler, critic) |
| `Loop` | A reasoning strategy. Loop ≠ Agent. Many agents may run one loop type |
| `LoopInstance` | One bounded run of a Loop, with objective, budget, and termination |
| `Topic` | A subscription key (`placement.affinity`, `sched.budget.decode`, …) |
| `Hypothesis` | A falsifiable statement |
| `Experiment` | A protocol that would raise or lower confidence (thought-experiments and sims are typed as such) |
| `Observation` | A dated, sourced measurement or reading |
| `Evidence` | A typed link from Observation/citation → Hypothesis (`supports` \| `contradicts` \| `refines`) |
| `Claim` | A statement that has left the lab notebook and entered the design |
| `Decision` | A kept choice, with rejected alternatives and the Claims it rests on |
| `Challenge` | A versioned objection to a Claim or term; does not delete, it forks |
| `OpenQuestion` | A blocking unknown with options |
| `Artifact` | A document, API, metric table, trace, or diagram |
| `ConfidenceAssessment` | `{grade, rater, evidence_ids, as_of}` |
| `OntologyTerm` | A named concept; flag `core` or `extension` |

## Relations (closed verbs)

`proposes`, `tests`, `supports`, `contradicts`, `refines`, `supersedes`, `subscribes_to`, `publishes_to`, `ratifies`, `challenges`, `owns`, `consumes`, `produces`.

## Governance

The ontology service (specified in the paper, not implemented here) proposes terms, detects collisions, requires a definition + parent + one worked example, ratifies or rejects, and never silently renames core types.
