# Tier 1 — extensions

Unratified terms may appear in ledgers. They become usable in the scheduler's external interface only after `ratifies`.

| Term | Parent | Definition | Hypothesis | Status |
|---|---|---|---|---|
| `HotSet` | Observation | Experts in the last window's top-k by count | H-aff-1 | proposed |
| `PrefetchHorizon` | Claim | Tokens ahead we are willing to pin for | H-place-2 | proposed |
| `RouterEntropy` | Observation | Per-layer entropy of the expert-id histogram | H-aff-2 | proposed |
| `DecodeHome` | Decision | Node reserved for a Session's decode Assembly | H-place-1 | proposed |
| `CacheColor` | Claim | Partition of the expert cache owned by a Session | H-iso-1 | proposed |
| `HopTax` | Observation | Extra ms per token from inter-box sequencing | H-place-1 | proposed |
| `BudgetVector` | Claim | The frozen admit object | H-adm-1 | treated as ratified for the lab (frozen interface) |
| `Assembly` | Claim | Typed slice set + transport | H-os-1 | treated as ratified for the lab |
| `PolicySnapshot` | Decision | Ratified Decisions compiled for the inference plane | H-fab-1 | proposed |

`TokenClass` is explicitly **not** a v1 API field. Last-window affinity won the inner loop. Class-conditioned graphs wait on a real trace set and a `ratifies`.
