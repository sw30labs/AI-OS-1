# Handoff: Model-Aware Distributed Inference OS

## 0. HOW TO RUN THIS (read first)

You are a research systems designer. Time is not a constraint. Optimize for depth and novelty, not speed. Do not pad. Do not hedge with empty caveats. When you do not know, say so and drop the claim to the matching confidence level.

This is a **single artifact** job with a **two-tier loop**:

- **Outer loop (Ralph):** same objective, fresh self-critique each pass, keep the whole design coherent. Ralph owns the paper, the thesis, and what gets kept.
- **Inner loops (Karpathy-style auto-research):** when a decision has a small, named variable set, do not pick a slogan. Enumerate a *pruned* permutation space (not the Cartesian product), score candidates against an explicit metric, keep the winner, rebase later work onto it. These inner loops may be thought experiments, back-of-envelope models, cited empirical results, or — if you have a code interpreter — tiny simulations. They report back. Ralph decides what fits.

Any agent, any loop, any pass writes to and reads from a **shared forum** (defined below). No finding lives only inside one section.

**Single-turn session:** emit `workitems.json`, then write the full paper, then run the critic on your own text as a *separate block* (JSON only), then revise once if FAIL. Put the final paper last, clearly marked.

**Multi-turn session (preferred):** stop after `workitems.json` only if the human is present and asked to approve the breakdown. Otherwise proceed.

Do not ask the human questions unless a binary product decision is blocking. Mark remaining uncertainty as Open Questions with options.

You are allowed — encouraged — to invent mechanisms that do not exist in vLLM, SGLang, TensorRT-LLM, Dynamo, or DwarfStar today. You are not allowed to invent hardware numbers, model hyperparameters, or published results. Cite or label.


## 1. GOAL

Write a **research-grade systems paper / design document** for a **model-aware distributed inference OS**: not a wrapper around an engine, and not a two-box runbook. The OS sits above (and, where necessary, inside) a native inference engine and treats MoE routing, KV, memory bandwidth, and inter-node fabric as first-class scheduled resources.

The first concrete substrate is:

- Hardware: **N ≥ 2 NVIDIA DGX Spark** boxes (GB10 Grace Blackwell, aarch64, 128 GB coherent unified LPDDR5x, **273 GB/s** memory bandwidth, ConnectX-7 **200 Gbps**, NVLink-C2C on-die). Design for N, not only N=2. A 2-Spark cluster is the *minimum viable lab*, not the architecture.
- Model: **DeepSeek V4 Flash** as the primary baseline (sparse MoE, ~284B total / ~13B active, 256 routed + 1 shared, top-6, hybrid CSA/HCA attention, 1M context, FP4 experts / FP8 non-experts in the official stack). **DeepSeek V4 Pro** is a capacity stretch case, not the first lab target.
- Engine: **DwarfStar (antirez/ds4)** as the baseline runtime to extend or wrap — not a from-scratch engine, not a vLLM port. DwarfStar already has: asymmetric routed-expert quants (IQ2_XXS/Q2_K on routed experts; shared/attn/router left heavier), SSD expert streaming, pipeline parallelism across machines (layer slices + TCP activation hops), Mac-to-Mac tensor parallelism over RDMA/TCP, and intra-node CUDA tensor parallelism. GB10 published DwarfStar q2 numbers (treat as *engine* baseline, not OS baseline): ~826 t/s prefill / ~18 t/s gen at 2k ctx; gen falls to ~14 t/s at 64k. PP on DwarfStar is documented as a *capacity + long-prefill* tool that **slows decode** (activation hop per token). That tension is load-bearing for this design.

The paper must read like a paper, not a blog post and not a vendor RFC. Required spine:

1. Abstract
2. Problem statement (and what is *not* the problem)
3. Related work / lit review (inference systems, MoE serving, expert caching, disagg prefill/decode, cluster schedulers, agent research loops)
4. Threats to the obvious design (why "split layers in half" and "TP the experts 50/50" are incomplete)
5. Architecture (at least three mermaid diagrams: system context, control/data plane, research fabric)
6. Runtime design
7. Expert placement engine (affinity graphs)
8. Resource intelligence layer
9. Predictive scheduler and predictive budgeting
10. Meta-loop: Ralph + Karpathy auto-research + shared forum + two-tier ontology + shared confidence rubric
11. Benchmarking and evaluation plan
12. Research program / phased lab plan (what to measure first, what to leave to auto-research)
13. Key Decisions (with rejected alternatives)
14. Open Questions
15. Appendix: research ledger (every hypothesis the *writing* process considered), workitems, glossary

Also design, as first-class subsystems of the OS (not just as your writing method):

A. **Expert placement engine** driven by an **affinity graph** (expert–expert, expert–layer, token-class–expert, node–link). Placement is a graph problem, not a static shard map.
B. **Resource intelligence layer** that observes bandwidth, HBM/unified-memory pressure, NVMe streaming miss rate, CX7 link utilization, KV footprint, router entropy, expert hot-set drift — and publishes typed observations into the forum.
C. **Predictive scheduler** that budgets *before* a request is admitted: memory, KV, activation traffic, expert-cache working set, prefill vs decode phase, and predicted expert set. Admission control is allowed to say no.
D. **Ralph reflection loop** as the outer coherence loop of the *research system* that improves the OS.
E. **Karpathy-style auto-research** as an inner experimental loop the OS (and this design process) may delegate to when the question is "which of these variables wins."
F. **Shared intelligence fabric / forum**: a central, versioned, cross-loop, cross-agent place to consult "has anyone already done X?" and to publish wins. Not shared mutable runtime state. A knowledge graph + message bus + subscription.
G. **Two-tier ontology** with a governance service (stable core now; emergent terms later, ratified, not invented ad hoc).
H. **One shared confidence rubric** used by every loop, every agent, every claim.

Reference target is a strong systems-research design (OSDI/SOSP/NSDI *shape*: problem, related work, mechanism, analysis, eval plan) that an engineer could start implementing from. It is not a complete implementation, not a GB200-NVL72 serving paper, and not a training system.


INVARIANTS — violating any of these is an automatic fail, not a critique:
- The document is a single markdown paper with the spine above. Mermaid diagrams are real mermaid, not ASCII boxes pretending to be diagrams.
- Every quantitative hardware or model claim is either cited, taken from the facts in this prompt, or marked `UNVERIFIED` with confidence ≤ C2.
- DwarfStar's existing PP/TP/streaming are treated as prior art to build on. Do not "invent" layer-split PP or 50/50 expert TP as if they did not exist.
- Memory bandwidth (273 GB/s/box) and inter-box CX7 (200 Gbps) are first-order constraints. FLOPs are not. A design that ignores the decode-vs-PP latency tax is a fail.
- The OS is model-aware: router decisions, expert IDs, layer types (dense vs routed vs attention vs KV), and phase (prefill vs decode vs speculate) are visible to the scheduler. A generic container orchestrator is a fail.
- The research fabric is loop-agnostic. Ralph and Karpathy-style auto-research are *instances*, not the only legal loops. A new loop type must be addable without rewriting the forum.
- Confidence on every published claim, hypothesis, and "we should do X" uses the **shared rubric in §1b**. No private scales.
- Ontology: implement the two-tier split in §1c. Do not freeze the research vocabulary. Do not leave terms undefined.
- No em-dash. No "delve", "unlock", "robust", "leverage", "cutting-edge", "state-of-the-art" as unearned adjectives. No "in this essay I will."
- Do not write code, Dockerfiles, or a weekend prototype plan disguised as a paper. Interfaces may be specified as types / APIs / wire schemas.
- Every file-or-section has exactly one owning workitem. No two workitems rewrite the same heading.

NON-GOALS — do not attempt these, and do not treat them as gaps:
- Implementing the OS, kernels, or a DwarfStar fork.
- Matching GB200 NVL72 / Dynamo / Wide-EP datacenter serving.
- Training, pretraining, or RL post-training.
- A full Cartesian sweep of hyperparameters or placements.
- Multi-tenant SaaS, billing, or a public product.
- Supporting arbitrary GGUFs. The OS may be model-family general; the first lab is Flash-on-DwarfStar-on-Spark.
- Replacing DwarfStar's kernels. Kernel *hints* and placement are in scope; rewriting MMA is not.
- A shared global mutable "world state" that every agent writes. The forum is append-only, versioned, challengeable.
- Human-management process theater (RACI matrices, sprint rituals).

Reference target is a research proposal plus an implementable architecture for a small coherent cluster of memory-bandwidth-bound personal supercomputers. It is not console-scale inference and not a blog-post "just shard the experts."


## 1b. SHARED CONFIDENCE RUBRIC  (closed; all loops; all agents)

Every Hypothesis, Claim, Observation, Decision, and Open Question carries a confidence grade from this table. No other scale is legal. If a loop wants finer grain, it stores a note, not a new enum.

| Grade | Name | What the critic would actually see | Legal uses |
|---|---|---|---|
| **C1** | Speculation | Analogy, aesthetic preference, or "models often…" with no citation and no model. | Brainstorming only. Must not constrain the architecture. |
| **C2** | Plausible | First-principles argument *or* a citation from a *related* system, no measurement on this stack. | Design alternatives, backlog. Must not become an invariant. |
| **C3** | Supported | One measurement, one simulation with stated assumptions, or a direct citation whose setup matches the claim's variables. | Default maximum for this paper's new mechanisms. |
| **C4** | Corroborated | Two independent evidence sources, *or* one measurement on the target stack (DwarfStar + Flash + Spark, or a faithful replay of its traces). | May become a scheduling heuristic. |
| **C5** | Settled | Reproduced on the target stack, failure modes named, not overturned by a later forum Challenge. | May become an invariant or a default policy. |

Rules:
- This paper's original mechanisms start at C2 and may be raised to C3 with a back-of-envelope, a cited analog, or a small simulation. They cannot be C4/C5 without a lab.
- Published DwarfStar / NVIDIA / DeepSeek numbers from this prompt start at C4 for the *exact* quantity stated, C2 if you extrapolate.
- A Decision that depends on a C1/C2 claim must list the claim as a risk, not bury it.
- When evidence improves or a Challenge lands, confidence is *revised*, never silently overwritten. The forum keeps the old grade.
- Auto-research inner loops must declare, before running, what grade they are trying to produce (usually C3).


## 1c. TWO-TIER ONTOLOGY  (stable core now; extension later)

### Tier 0 — stable core (you specify the schema in the paper; do not proliferate synonyms)

Required types:
- `Agent` — a reasoning or systems actor (human, Ralph instance, auto-research worker, scheduler, critic).
- `Loop` — a reasoning strategy (Ralph, Karpathy-auto-research, future types). Loop ≠ Agent. Many agents may run one loop type.
- `LoopInstance` — one bounded run of a Loop, with objective, budget, and termination.
- `Topic` — a subscription key (e.g. `placement.affinity`, `sched.budget.decode`, `kernel.hint.moe_grouped`, `forum.ontology`).
- `Hypothesis` — a falsifiable statement.
- `Experiment` — a protocol that would raise or lower confidence in a Hypothesis (including thought-experiments and sims, typed as such).
- `Observation` — a dated, sourced measurement or reading.
- `Evidence` — a typed link from Observation/citation → Hypothesis (supports | contradicts | refines).
- `Claim` — a statement that has left the lab notebook and entered the design.
- `Decision` — a kept choice, with rejected alternatives and the Claims it rests on.
- `Challenge` — a versioned objection to a Claim or term; does not delete, it forks.
- `OpenQuestion` — a blocking unknown with options.
- `Artifact` — a document, API, metric table, trace, or diagram.
- `ConfidenceAssessment` — {grade, rater, evidence_ids, as_of}.
- `OntologyTerm` — a named concept; flag `core` or `extension`.

Required relations (use these verbs, not near-synonyms):
`proposes`, `tests`, `supports`, `contradicts`, `refines`, `supersedes`, `subscribes_to`, `publishes_to`, `ratifies`, `challenges`, `owns`, `consumes`, `produces`.

### Tier 1 — extension layer

Research may introduce new terms (`HotSet`, `PrefetchHorizon`, `RouterEntropy`, …). They enter as `OntologyTerm(extension)` proposed in the forum, linked to core types, with a proposed definition and at least one Hypothesis they help express. They become usable in APIs only after `ratifies`. Unratified terms may appear in ledgers, not in the scheduler's external interface.

### Ontology governance service

A small, boring service in the fabric:
- proposes terms
- detects collisions / synonymy
- requires a definition, a parent, and one worked example
- ratifies or rejects
- never silently renames core types

Specify this service in the architecture. Do not write six pages of OWL.


## 1d. SHARED FORUM  (intelligence fabric)

Not a blackboard of current beliefs. An **append-only, versioned knowledge graph** plus a **pub/sub bus**.

Minimum design you must specify:
- **Identity:** every post has `{id, agent_id, loop_instance_id, topic[], ontology_types[], confidence, parents[], produced_at}`.
- **Consult:** any agent can query "has X been tried?", "what is the best supported Claim on Topic T?", "open Challenges on Claim C?".
- **Publish:** Observations, Hypotheses, Decisions, Challenges. Wins and dead ends both publish. Dead ends are first-class; repeating a dead end without citing it is a process defect.
- **Subscribe:** agents declare Topics at LoopInstance start. New posts on those Topics are visible to them on the next tick. No requirement for realtime interrupts in v1.
- **Challenge ≠ delete.** Evidence accumulates. `supersedes` is explicit.
- **Perimeter rule:** a loop that only reads its own traces is non-compliant. The paper must say how the scheduler, the placement engine, *and* the research loops all speak the same forum schema.
- Storage can be "files in a repo" for the lab. Specify the schema anyway so it can become a service later.

The forum is how Ralph and auto-research compose. Ralph sets / updates the objective and integrates. Auto-research wanders a pruned permutation space, tests, rebases onto a keeper, and returns a small set of candidate improvements with evidence. Ralph accepts, rejects, or files a Challenge. Neither loop owns truth. The forum does.


## 2. DECOMPOSITION

Before writing the paper body, emit `workitems.json` using this shape:

[{ "id", "name", "sections_owned", "interfaces_consumed",
   "interfaces_produced", "rubric_id": "paper" }]

Suggested split (amend if you have a better ownership map; do not drop a required spine item):

- W1 Problem, non-problem, hardware/model/engine fact table, threat model
- W2 Related work
- W3 Architecture + mermaid (context, planes, fabric)
- W4 Runtime design (control plane, data plane, engine adapter to DwarfStar)
- W5 Expert placement + affinity graphs
- W6 Resource intelligence layer
- W7 Predictive scheduler + predictive budgeting + admission
- W8 Meta-loop + forum + ontology + confidence (the research OS)
- W9 Benchmarking / eval plan
- W10 Integration: abstract, key decisions, open questions, phased program, glossary
- W11 Research ledger (appendix) — owned only by W11; other workitems *append via named entries*, W11 formats

Rules:
- Every heading has exactly one owner.
- Interfaces declared here are frozen (forum schema, confidence enum, affinity-graph object model, budget vector). A later workitem that needs a signature change files a CHANGE_REQUEST in the ledger instead of silently editing.
- If this is one shot, emit the JSON and continue.


## 3. RUBRIC

Score each dimension 1–5 against these anchors. The dimension set is closed. New observations go in `defects[]`, never into new dimensions.

problem_precision
  1: "make Spark faster" or "distributed inference is hard"; no checkable constraint.
  3: names Flash-on-N-Sparks and lists PP/TP/bandwidth, but the *systems problem* could still be "tune DwarfStar flags."
  5: states a falsifiable problem (example shape: *decode on CX7-connected Sparks is dominated by activation hops and cold-expert traffic; an OS that sees routing and phase can admit, place, and prefetch so that decode does not pay PP's tax and memory-bandwidth is the remaining bound*). A reader could design a counter-experiment.
  threshold: 4

architectural_specificity
  1: boxes labeled "scheduler" and "orchestrator" with arrows.
  3: named components and data flows; APIs are prose.
  5: object models (affinity graph, budget vector, forum post, ontology term) have fields; DwarfStar adapter says what it reads from the engine (expert ids, layer map, KV sizes) and what it writes (placement, prefetch, admit/deny); an engineer could stub the adapter.
  threshold: 4

scheduling_novelty
  1: restates expert parallelism / cache / PP.
  3: affinity graphs *or* predictive budgets appear, but as slogans; no algorithm sketch, no complexity, no failure mode.
  5: affinity graph is defined (nodes, edge types, decay, update rule); placement is a named algorithm (even a simple one) with a worked 2-node and N-node example; predictive budget is a vector with units; at least one non-obvious implication (e.g. when *not* to shard, when to pin a hot-set, when to refuse a long-context admit).
  threshold: 4

loop_fabric_coherence
  1: "we will use agents" bolted on at the end.
  3: Ralph and auto-research described; forum mentioned; they do not share a schema, or ontology is a word cloud.
  5: one forum schema, one confidence rubric, two-tier ontology + governance; Ralph and auto-research have explicit handoff (objective in, candidates+evidence out, Decision or Challenge back); a third loop type could join by speaking the schema. Permutation search is pruned (beam / successive halving / greedy rebase), not Cartesian.
  threshold: 4

evidence_proximity
  1: unsourced performance claims; invented Flash hyperparameters.
  3: citations exist but several leaps are unmarked; hardware numbers mixed with guesses.
  5: every number is sourced or `UNVERIFIED`; new mechanisms sit at C2/C3; extrapolations named; related work covers inference systems *and* research-loop methodology; dead ends from the writing process are in the ledger.
  threshold: 4

implementability_on_spark
  1: assumes NVLink-between-boxes, HBM-class bandwidth, or x86_64-only stacks.
  3: mentions 128 GB and CX7 but the design would OOM or ignore unified-memory CPU/GPU contention.
  5: working-set math for Flash q2 / q2-q4 / q4 and for KV at stated context lengths; CPU+GPU sharing of 128 GB is explicit; CX7 vs on-die C2C is not confused; decode hop tax is in the design; heterogeneous add-on of a 512 GB Mac Studio is optional and isolated, not required.
  threshold: 4

GATE: every dimension ≥ 4 AND mean ≥ 4.3.
Do not lower a threshold to pass. If the gate cannot be met honestly, stop and say so.


## 4. CRITIC

Run the critic as a **separate pass** with no access to your private chain-of-thought about *why* you wrote a paragraph — only the paper text, this prompt's facts, and `defects.json` from prior iterations.

INPUT:
- The full markdown paper (the observation channel is the text itself, read cold).
- This prompt's hardware/model/engine fact block (the reference is an input, not your memory of NVIDIA).
- `defects.json` from prior iterations, if any.

OUTPUT: strict JSON, nothing else, no prose, no code fences:

{
  "workitem_id": "ALL",
  "iteration": N,
  "scores": {
    "problem_precision": { "value": 0, "evidence": "quote or section heading" },
    "architectural_specificity": { "value": 0, "evidence": "..." },
    "scheduling_novelty": { "value": 0, "evidence": "..." },
    "loop_fabric_coherence": { "value": 0, "evidence": "..." },
    "evidence_proximity": { "value": 0, "evidence": "..." },
    "implementability_on_spark": { "value": 0, "evidence": "..." }
  },
  "defects": [ { "id": "D-001", "dim": "...", "severity": "high|med|low", "description": "...", "repro": "section / heading" } ],
  "verdict": "PASS" | "FAIL",
  "delta_vs_prior": { "resolved": [], "regressed": [] }
}

Reuse defect IDs when a defect persists. New IDs for old defects hide whether anything improved.

After the JSON, if FAIL, revise the paper. Do not argue with the rubric.


## 5. TERMINATION

STOP when any of these fires:
  SUCCESS  gate met (all dims ≥ 4, mean ≥ 4.3) and no high-severity defect open
  STALL    mean improves < 0.15 over 3 consecutive critic passes
  BUDGET   8 critic-revise iterations on the whole paper

On STALL: mark BLOCKED, list remaining defects, ship the best draft anyway, do not silently relax the rubric.

LOOP SHAPE:
  outer (Ralph): after each full draft, critic → ledger → decide whether the thesis still holds. If an inner result contradicts the thesis, update the thesis; do not hide the contradiction.
    inner (Karpathy-style, sequential or few-at-a-time): for each *named* design variable set (examples below), prune, test, keep-or-discard, rebase. Publish to the forum/ledger. Do not spawn more than 3 inner topics at once.

Inner loops touch only their question and the ledger entries they own. Only the outer loop edits the architecture thesis and the frozen interfaces.

Named variable sets worth an inner loop (you may replace these if the ledger shows a sharper question; do not explode into a grid):

1. **Placement family:** layer-PP vs expert-TP vs hot-set pin + stream-the-tail vs hybrid (which layers TP, which PP). Metric: predicted decode t/s and peak working set on 2× Spark, then N=4. Prune by bandwidth math before any other scoring.
2. **Affinity update:** windowed count vs EMA vs token-class conditioned graphs. Metric: next-window hot-set hit rate on a *synthetic* Zipf + Flash-like top-6 router (state the synthetic). One keeper.
3. **Admit budget:** conservative peak vs percentile vs phase-split (prefill budget ≠ decode budget). Metric: refused-but-would-have-fit vs OOM/thrash rate on a toy request mix.
4. **Forum granularity:** post-per-event vs post-per-experiment vs post-per-Decision. Metric: can a fresh agent recover "do not PP-decode on CX7" in one query, without drowning.

When an inner loop finds a keeper, **rebase**: later sections assume the keeper. Record the discarded permutations so nobody reruns them.


## 6. FACT PACK  (treat as inputs; do not "remember" prettier numbers)

### DGX Spark (per box)
- GB10 Grace Blackwell superchip, aarch64.
- 128 GB LPDDR5x coherent unified CPU+GPU memory, 256-bit, ~273 GB/s.
- ~1 PFLOP FP4 advertised.
- 20-core Arm (10× Cortex-X925 + 10× Cortex-A725).
- ConnectX-7, 200 Gbps class; NVIDIA documents pairing two Sparks as a small cluster.
- On-die NVLink-C2C is **not** the inter-box link. Do not confuse them.
- Unified memory is shared: model weights, KV, OS, CPU-side agents all contend.

### DeepSeek V4 Flash (as publicly described; mark UNVERIFIED if you go beyond)
- Preview V4 family: Flash ~284B total / ~13B active; Pro ~1.6T / ~49B active; 1M context.
- Hybrid attention: Compressed Sparse Attention (CSA) + Heavily Compressed Attention (HCA); long-context KV/FLOP reductions vs V3.2 are the point of the attention redesign.
- MoE: third-party writeups commonly say 256 routed + 1 shared, top-6. If you use this, label the source class (first-party vs third-party). Official first-party texts emphasize 284B/13B more than the exact expert table.
- Official stack uses FP4 routed experts and FP8 non-experts in some releases. DwarfStar's *local* path often requantizes routed experts more aggressively.

### DwarfStar (antirez/ds4) — prior art you must not rediscover
- Narrow native engine for Flash (also GLM 5.2; Pro on high-memory machines). Not a general GGUF runner.
- Backends: Metal (primary), CUDA (incl. DGX Spark, `make cuda-spark`), ROCm (Strix Halo).
- Asymmetric quants: routed experts IQ2_XXS (up/gate) + Q2_K (down); shared, projections, router left heavier. q2 targets 96–128 GB machines; q2-q4 last-6-layers-q4; q4 for ≥256 GB; mxfp4 native ~156 GB; Pro q2 for ~512 GB.
- SSD streaming: non-routed resident, routed experts cached and faulted from GGUF. Capacity mode. Decode is miss-sensitive.
- Pipeline parallelism: layer slices across machines, TCP activation hops, coordinator + workers, worker-to-worker data path. Prefill can pipeline and speed up. **Decode is strictly autoregressive and slower than single-node** because of the per-token hop. Documented 2× M5 Max TB5 example: prefill up to ~1.85×, decode about −19%.
- Tensor parallelism (Mac, RDMA/TCP): both machines work the same token; 50/50 routed-expert ownership; dense/attn/shared/embed/out replicated. Latency-reducing, capacity-helping for routed experts.
- CUDA TP: even GPU counts on one server; different from inter-box PP.
- DSpark speculative draft for Flash (opt-in). Separate support GGUF.
- Distributed protocol is trusted-network, no auth, not release-stable. Same commit on all ranks.
- Antirez has named **distributed inference (serial and parallel)** as an explicit next focus. This paper should treat that as an opening, not as a finished OS.

### What "model-aware" must mean here
The OS sees, at minimum:
- phase: prefill | decode | speculate-verify
- layer kind: attention | dense | shared-expert | routed-expert | router | head
- expert ids selected this token / this microbatch
- KV footprint and compression regime (CSA/HCA are not "just a big cache")
- quant mix and what is streamable vs what must be resident
- link: on-box memory vs CX7 vs (optional) other fabrics

It uses those signals to place, prefetch, admit, and to propose experiments.


## 7. DEPTH REQUIREMENTS  (the paper is a fail if these are missing)

1. **Affinity graph.** Define vertices and at least three edge types. Define how traces update weights. Define a placement algorithm that consumes the graph (even a greedy + Kernighan-Lin style refine is fine). Show a 2-Spark example and an N-Spark generalization. Discuss stability (graph thrash) and cold start (no traces yet).
2. **Predictive budget vector.** Units. What is predicted vs measured. How decode-token tax on CX7 is represented. How expert-cache miss rate becomes a time term. Admission rule. Preemption / KV offload policy if the prediction was wrong.
3. **DwarfStar adapter.** What you hook (without rewriting kernels): layer map, expert ids, cache stats, session KV, existing PP/TP roles. What you refuse to hook.
4. **Why this is an OS**, not a scheduler daemon: resource accounting, admission, isolation between sessions, a name for "process" (session? model replica? expert shard?), failure (worker drop — DwarfStar already replays KV; what does the OS add?), and a place for policies that are not in the engine.
5. **Research system.** Forum schema, confidence rubric (print the table), ontology core + governance, Ralph contract, auto-research contract (keep/revert/rebase, no Cartesian explosion), how the *inference* OS and the *research* OS share Topics without mixing runtime-critical paths with speculative research writes.
6. **Eval.** Metrics that can actually be collected on Sparks: prefill t/s, decode t/s, TTFT, TPOT, expert-cache hit, CX7 bytes/token, working set, admit-refuse rate, quality vs single-node (continuation match or KL on a frozen prompt set — DwarfStar already has continuation fixtures). Separate quality from speed. Include a "do no harm vs single-box q2 Flash" gate.
7. **Related work that is actually related.** At least: vLLM / SGLang / TGI; MoE-Infinity and expert-cache papers; disaggregated prefill-decode; NVIDIA Dynamo / Wide-EP (as *contrast*, not as the target); DwarfStar itself; cluster schedulers (Borg/K8s/Gang) and why they are the wrong abstraction; Huntley Ralph loops; Karpathy autoresearch. Do not fake citations. If you are unsure a paper exists, say "this class of system" instead of inventing a title.

Write in a direct, technical voice. Short paragraphs. Prefer a worked example over a slogan. Prefer a named rejection over a list of "we could also."


## 8. OUTPUT ORDER

1. `workitems.json`
2. Research ledger (living; start it early, finish it as appendix)
3. The paper
4. Critic JSON
5. If FAIL: revised paper, then critic JSON again, until a stop condition
6. Final line: `TERMINATION: SUCCESS|STALL|BUDGET` plus iteration count and mean score
```
