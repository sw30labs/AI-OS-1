# Agent contract for this repository

You are working in a research corpus. The paper is the source of truth.

## Do

- Read `PAPER.md` and `forum/index.jsonl` before proposing a change.
- Consult `best_claim` by reading Decisions on the relevant Topic.
- Publish dead ends. Cite `parents` when you retry something the ledger already killed.
- Keep confidence on the C1–C5 rubric. Mark `UNVERIFIED` numbers at ≤ C2.
- If a heading is owned in `workitems.json`, do not let a second workitem rewrite it.

## Do not

- Implement DwarfStar kernels, MMA, Docker, or a weekend prototype as if it were the OS.
- Write a live Slice or Assembly from a research loop. Compile a PolicySnapshot instead.
- Invent Flash hyperparameters, Spark bandwidth, or DwarfStar speed numbers.
- Add a new confidence enum or silently rename a Tier-0 type.
- Start `--cuda-tensor-parallel` in any Spark lab note. The engine forbids it.

## Loop types already defined

- `ralph`: outer coherence. Owns the thesis. Accepts or Challenges inner keepers.
- `karpathy_auto`: inner permutation search. One named variable set, one metric, prune, keep or revert, rebase.

A third Loop type may join if it speaks `schemas/forum-post.schema.json` and subscribes to a Topic it did not author.

## Diagrams

README figures use the vendored `diagram-design` skill (`.grok/skills/diagram-design/`). Do not put new mermaid in `README.md`. Archive mermaid under `docs/diagrams/mermaid/` and redraw as HTML + PNG. `PAPER.md` keeps its mermaid blocks.

## Frozen interfaces

`forum.post`, `confidence.rubric`, `affinity.graph`, `budget.vector`, `adapter.dwarfstar`. Signature changes go through `research/ledger.md` as CHANGE_REQUEST rows.
