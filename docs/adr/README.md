# Architecture Decision Records

Retrospective ADRs for AI-OS-1, inferred 2026-11-30 from the repository at commit 37c940c (every file in the tree was read except the vendored third-party skill, see `docs/assumptions.md` A-018). They record decisions the corpus evidences, mostly the paper's Key Decisions D1 to D10 (`PAPER.md` section 13) plus repo-level choices. They do not replace the paper, which remains the source of truth. Rationales not stated in the repo are marked "(inferred)" and logged in [`../assumptions.md`](../assumptions.md).

| ADR | Title |
|---|---|
| [0001](0001-research-corpus-not-runtime.md) | AI-OS-1 is a research corpus with no runtime code |
| [0002](0002-os-above-dwarfstar-via-narrow-adapter.md) | The OS sits above DwarfStar and touches it only through a read/hint/refuse adapter |
| [0003](0003-phase-split-placement-do-not-pp-decode.md) | Phase-split hybrid placement: single-box decode for fitting q2, PP only for prefill or capacity |
| [0004](0004-tp-only-as-spark-experiment.md) | Spark-to-Spark tensor parallelism is an Experiment, never a default, and CUDA TP is forbidden on Spark |
| [0005](0005-streaming-is-a-capacity-mode.md) | Expert streaming is a capacity and cold-start mode, not the decode default for a fitting model |
| [0006](0006-last-window-affinity-and-greedycut-kl.md) | Affinity graph updated by last-window counts; GreedyCut-KL only when sharding is required |
| [0007](0007-budget-vector-admission-and-refusal.md) | Admission uses a phase-split budget vector with a p50 reservation, a p95 hard cap and a closed deny list |
| [0008](0008-unified-memory-headroom-12-plus-4-gb.md) | Budgets reserve 12 GB for the OS and 4 GB for scratch on every 128 GB box |
| [0009](0009-closed-c1-c5-confidence-rubric.md) | One closed C1 to C5 confidence rubric for every claim, loop and agent |
| [0010](0010-append-only-forum-decision-experiment-grain.md) | Knowledge lives in an append-only forum at Decision and Experiment grain, stored as files in the repo |
| [0011](0011-research-plane-cannot-write-live-state.md) | Research loops never write live Slices; the inference plane consumes only compiled PolicySnapshots |
| [0012](0012-two-tier-ontology-with-governance.md) | A two-tier ontology: frozen core types and closed verbs, ratified extensions |
| [0013](0013-frozen-interfaces-and-change-requests.md) | Interfaces are frozen and change only through CHANGE_REQUEST rows; each paper heading has one owner |
| [0014](0014-do-no-harm-gate-vs-single-box-q2.md) | The lab gate is do-no-harm versus single-box q2 Flash, with quality scored separately from speed |
| [0015](0015-hash-layer-prefetch-until-expert-id-export.md) | Use hash-layer prefetch and the compiled hotlist until DwarfStar exports expert ids |
| [0016](0016-isolate-heterogeneous-and-stretch-cases.md) | Mac Studio, Flash q4/mxfp4 and Pro are isolated stretch cases outside the Spark admit set |
| [0017](0017-measure-before-heuristics-phase-0.md) | Phase 0 measurements gate every scheduling heuristic |
| [0018](0018-editorial-diagrams-via-vendored-skill.md) | README figures are editorial HTML plus PNG from a vendored diagram-design skill; mermaid stays in PAPER.md |
| [0019](0019-public-apache-license-and-ai-os-1-name.md) | The project is public under Apache-2.0 and named AI-OS-1 (drafting name Keel) |
