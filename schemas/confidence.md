# Shared confidence rubric (closed)

No other scale is legal. Finer grain is a note, not an enum.

| Grade | Name | What the critic would actually see | Legal uses |
|---|---|---|---|
| **C1** | Speculation | Analogy, aesthetic preference, or "models often…" with no citation and no model | Brainstorming only. Must not constrain the architecture |
| **C2** | Plausible | First-principles argument *or* a citation from a *related* system, no measurement on this stack | Design alternatives, backlog. Must not become an invariant |
| **C3** | Supported | One measurement, one simulation with stated assumptions, or a direct citation whose setup matches the claim's variables | Default maximum for this paper's new mechanisms |
| **C4** | Corroborated | Two independent evidence sources, *or* one measurement on the target stack (DwarfStar + Flash + Spark, or a faithful replay of its traces) | May become a scheduling heuristic |
| **C5** | Settled | Reproduced on the target stack, failure modes named, not overturned by a later forum Challenge | May become an invariant or a default policy |

Rules:

- Original mechanisms start at C2. C3 needs an analog, an envelope, or a sim. C4/C5 need a lab.
- Published DwarfStar / NVIDIA / DeepSeek numbers are C4 for the *exact* quantity, C2 if extrapolated.
- A Decision that rests on C1/C2 lists that claim as a risk.
- Confidence is revised, never silently overwritten. The forum keeps the old grade.
- Auto-research declares its target grade before running (usually C3).
