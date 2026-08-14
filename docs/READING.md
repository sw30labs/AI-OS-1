# How to read AI-OS-1

The paper is one document. Do not treat the folders in this repo as a second paper. They are the living attachments the paper specifies.

## Short path (about 30 minutes)

| Order | Section | Why |
|---|---|---|
| 1 | Abstract + thesis (top of `PAPER.md`) | The claim you will accept or Challenge |
| 2 | §2 Problem, §2.1 non-problem, §2.2 fact table | Hardware and engine numbers, graded |
| 3 | §4 Threats to the obvious design | Why "split layers in half" and "TP 50/50" are incomplete |
| 4 | README figures, then §5 Architecture + §5.4 Why this is an OS | Session / Slice / Assembly. Mermaid originals: `docs/diagrams/mermaid/` |
| 5 | §7 Placement + §9 Budget vector | The two mechanisms that are not slogans |
| 6 | §13 Key Decisions, §14 Open Questions | What is kept, what is still a fork |

## If you will implement

Read §6 (DwarfStar adapter: hook vs refuse), §9.3 (admit rule), §11 (do-no-harm gate), then `schemas/`. Do not invent a second activation protocol. Do not start `--cuda-tensor-parallel` on Spark.

## If you will run a research loop

Read §10, then `forum/README.md` and `ontology/`. Subscribe to Topics you did not author. Publish dead ends. Do not write a Slice from a research worker.

## If you will measure

Phase 0 in §12 first: reproduce the DwarfStar Spark q2 table, measure `kvcache_bytes`, measure CX7 16 KB hop cost. Those three replace C2 priors in the paper. Until then, do not compile a scheduling heuristic.
