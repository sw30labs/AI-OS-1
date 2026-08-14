# Frozen interfaces

These objects are defined in `PAPER.md` and frozen as of the first public draft. A later workitem that needs a signature change files a CHANGE_REQUEST in `research/ledger.md`. It does not silently edit the schema.

| File | Interface | Paper home |
|---|---|---|
| `forum-post.schema.json` | `forum.post` (v0.1 after CR-4 `relations[]`) | §10.3 |
| `budget-vector.schema.json` | `budget.vector.v0` | §9.1 |
| `affinity-graph.schema.json` | `affinity.graph.v0` | §7.1 |
| `session-slice-assembly.schema.json` | process model | §6.1 |
| `confidence.md` | C1–C5 rubric (closed) | §10.1 |

The DwarfStar adapter is a hook/refuse table in the paper (§6.3), not a JSON schema. Do not add fields here that the engine does not export.
