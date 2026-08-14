# AI-OS-1: A Model-Aware Distributed Inference OS for Bandwidth-Bound MoE Clusters

**Project AI-OS-1.** A research systems design for DeepSeek V4 Flash on N ≥ 2 NVIDIA DGX Spark boxes, with DwarfStar as the native engine.

**Document status.** Design and evaluation plan. Not an implementation. Not a GB200-NVL72 serving paper. Not a training system.

**Thesis.** Decode on CX7-connected Sparks is dominated by sequential activation hops if the control plane pipeline-splits a model that already fits, and by cold-expert traffic if it oversubscribes unified memory. An OS that sees routing, layer kind, and phase can admit, place, and prefetch so that decode does not pay pipeline-parallelism's tax and memory bandwidth remains the remaining bound.

**Confidence.** Every Hypothesis, Claim, Decision, and Open Question in this document uses the closed rubric in §10.1. Original mechanisms start at C2 and rise to C3 only with a cited analog, a back-of-envelope, or a named simulation. They cannot be C4 or C5 without a lab.

---

## 1. Abstract

Personal supercomputers in the DGX Spark class couple a Blackwell GPU to 128 GB of coherent LPDDR5x at 273 GB/s and a ConnectX-7 link at 200 Gbps. That is enough memory to hold a 2-bit DeepSeek V4 Flash resident, and not enough bandwidth for the FLOPs on the box to matter. DwarfStar already runs this stack: asymmetric routed-expert quants, SSD expert streaming, layer-sliced pipeline parallelism (PP) over TCP, and 50/50 routed-expert tensor parallelism (TP) on Mac RDMA and on even CUDA GPU counts. Its own measurements say PP is a capacity and long-prefill tool that slows decode. Inter-box CUDA TP is not a Spark path. The remaining systems problem is not "invent PP" or "invent 50/50 expert TP." It is to treat router decisions, KV typed by attention kind, expert-cache working sets, and the CX7 hop as scheduled resources, and to refuse work that would make decode pay the PP tax.

This paper specifies **AI-OS-1**, a model-aware inference OS that sits above DwarfStar and, where necessary, inside it through a narrow adapter. AI-OS-1 names three process-like objects: a **Session** (isolation and KV), a **Slice** (placement), and an **Assembly** (a set of slices that can complete a forward pass). An **affinity graph** over experts, layers, token classes, and links drives placement and prefetch. A **resource intelligence layer** publishes typed observations. A **predictive scheduler** computes a budget vector before admit and is allowed to say no. A separate **research fabric** (append-only forum, two-tier ontology, one confidence rubric) hosts Ralph-style outer coherence loops and Karpathy-style inner permutation search. The two planes share Topics. They do not share a mutable world state, and research writes never sit on the admit path.

Four inner loops, pruned rather than Cartesian, produced keepers that the rest of the design assumes:

1. **Placement family.** For Flash q2, which fits in 128 GB, decode stays on one box. PP is legal for prefill and for models that do not fit. After a PP prefill, AI-OS-1 gathers KV to a decode-home if the predicted gather cost is less than the predicted remaining PP-decode tax. For Flash q4, which does not fit, a TP pair is required. N-box clusters are replica groups (q2) or TP-pairs (q4), not an N-wide expert-parallel fabric. **C3** (bandwidth model plus DwarfStar's published PP-decode loss).
2. **Affinity update.** Last-window coactivation counts beat a slow EMA on a synthetic Zipf + top-6 router when the token class switches. Fast EMA ties. **C3** (simulation). Default is last-window. Token-class-conditioned graphs are an extension term, not a v1 API.
3. **Admit.** A scalar peak budget over-refuses. A current-KV-only phase budget OOMs under growth. Keeper: a phase-split vector plus a decode-home reservation at predicted p50 KV and a hard cap at predicted p95. **C3** (toy mix).
4. **Forum grain.** Per-event posts drown "do not PP-decode on CX7." Decisions and Experiments are the consult grain. Runtime observations roll up. **C3** (recoverability model).

The first lab is N = 2 Sparks running Flash on DwarfStar. The architecture is for N. The do-no-harm gate is: a two-box AI-OS-1 configuration must not lose continuation match against single-box q2 Flash, and must not lose decode tokens/s against that same single-box baseline on a prompt that already fits.

---

## 2. Problem statement

**Claim P1 (C4 for the engine numbers, C3 for the systems formulation).** On a DGX Spark, Flash q2 decode is memory-bandwidth bound. DwarfStar reports 825.76 t/s prefill and 18.05 t/s generation at 2048 context, falling to 13.84 t/s at 65536 context, CUDA, 128 GB, q2. Those figures are an *engine* baseline, not an OS baseline. 273 GB/s / 18.05 t/s implies about 15.1 GB of apparent traffic per generated token if the box were at 100% of rated bandwidth. A first-principles weight walk (43 layers, top-6, IQ2_XXS/Q2_K routed experts, Q8-class non-experts) gives about 8.3 GB of *weight* traffic per token. Observed utilization is then about 55% at 2k context. The unused half is not a free lunch: unified memory is shared with the OS, KV, CPU-side agents, and CUDA graphs, and the kernels are not a perfect streaming load. Adding a second Spark does not add 273 GB/s to the *same* token unless both boxes work that token (TP) with a hop cheap enough to hide. PP does the opposite: it sequences the same work across boxes and adds an activation hop per token.

**Claim P2 (C4 analog, C2 on Spark).** DwarfStar documents PP as a capacity and long-prefill tool. On two M5 Max boxes over Thunderbolt 5, Q4 Flash, long prefill reaches 1.85× versus a (faster, Q2) single-process reference. Decode on a 12k-context control run falls from 30.59 t/s to 24.67 t/s, a 19.4% loss. The protocol is TCP, trusted-network, no auth. The same code path is what a Spark pair would speak unless AI-OS-1 selects the separate Mac-style TP transport, which DwarfStar has not published as a Spark-to-Spark CUDA feature. CUDA TP is intra-server, even GPU counts. "DGX Spark is a single-GPU target and must not be started with `--cuda-tensor-parallel`."

**Claim P3 (C4).** Flash q2 GGUF is 80.8 GiB. Flash q4 is 153.3 GiB. A 128 GB box can hold q2 plus OS plus a long KV. It cannot hold q4 resident. NVIDIA documents pairing two Sparks to reach models "up to 405 billion parameters." That pairing is a capacity story, not a decode-speed story.

**The systems problem, falsifiable.** *An OS that can see phase, layer kind, and expert ids can keep Flash q2 decode on one Spark (or on a TP pair whose per-layer exchange is hidden), use PP only when the working set does not fit or when prefill pipeline speedup exceeds the later gather cost, and refuse a Session whose predicted expert-cache miss rate or CX7 hop tax would put decode below the single-box q2 baseline. A counter-experiment is: force PP-decode on a q2 model that fits, and show that AI-OS-1 still prefers it. If that configuration wins on decode t/s after hop accounting, Claim P1's scheduling implication is false.*

A second counter-experiment: pin a 32 GB hot-set and stream the tail on q2. The miss model in §7 says a 5% miss already drops 18 t/s to about 12 t/s if missed experts are read from NVMe at 3.5 GB/s (`UNVERIFIED`, C2). If the lab measures that streaming q2 beats resident q2, the "fit means resident" rule is false.

### 2.1 What is not the problem

- Making Spark's 273 GB/s into HBM. The OS cannot.
- Matching Dynamo / Wide-EP on GB200 NVL72. That fabric is an NVLink domain of 72 GPUs. CX7 is not that fabric.
- Writing a general GGUF runner. The first lab is Flash-on-DwarfStar-on-Spark.
- Replacing DwarfStar kernels or MMA. Placement, prefetch hints, and admit are in scope. Kernel bodies are not.
- Training, RL post-training, multi-tenant SaaS, billing.
- Inventing layer-sliced PP or 50/50 expert TP. Both exist in DwarfStar. AI-OS-1 consumes them as devices.
- A shared mutable blackboard of "what we currently believe." The forum is append-only.

### 2.2 Substrate fact table

Numbers without a mark are taken from the cited source or from the prompt's fact pack (treated as C4 for the *exact* quantity). Extrapolations are marked.

| Item | Value | Source / grade |
|---|---|---|
| Per-box CPU | 20-core Arm, 10× Cortex-X925 + 10× Cortex-A725, aarch64 | NVIDIA DGX Spark spec. C4 |
| Memory | 128 GB LPDDR5x, coherent unified CPU+GPU, 256-bit | NVIDIA spec. C4 |
| Memory bandwidth | 273 GB/s | NVIDIA spec. C4 |
| Peak advertised | up to 1 PFLOP FP4, with sparsity | NVIDIA spec. C4 as advertised, not as delivered |
| Inter-box NIC | ConnectX-7, 200 Gbps class | NVIDIA spec. C4 |
| On-die link | NVLink-C2C, **not** the inter-box link | NVIDIA / GB10. C4 |
| Pairing claim | two Sparks, models up to 405B | NVIDIA product page. C4 as marketing bound |
| Flash total / active | 284B / 13B | DeepSeek-V4, arXiv:2606.19348. C4 |
| Flash layers / hidden | 43 / 4096 | same paper §4.2.1. C4 |
| Flash MoE | 1 shared + 256 routed, intermediate 2048, top-6; first 3 layers hash-routed | same. C4 |
| Flash attention | layers 0–1 SWA; then CSA/HCA interleaved; CSA m=4, HCA m'=128; CSA top-k 512 | same. C4 |
| Flash long-ctx vs V3.2 | 10% single-token FLOPs, 7% KV at 1M | same. C4 as relative |
| Official weight stack | FP4 routed experts, FP8 non-experts (some releases) | DeepSeek-V4 + prompt. C4 |
| Pro (stretch) | 1.6T / 49B, 61 layers, d=7168, 384 routed, intermediate 3072, top-6 | DeepSeek-V4. C4 |
| DwarfStar q2 recipe | routed up/gate IQ2_XXS, down Q2_K; shared/attn/router left heavier | DwarfStar README. C4 |
| GGUF sizes | q2 80.8 GiB; q4 153.3 GiB; mxfp4 ~156 GB; DSpark 0731 ~5.6 GiB | antirez HF + README. C4 |
| q2-q4 (last 6 expert layers q4) | ~92 GB resident (C3: +~11 GB vs q2 if those 6×256 experts move from ~2.2 bpw to ~4.5 bpw). Fits 128 GB with less slop than q2 | derived, this paper. C3. Not a first-party file size |
| q2 target machines | 96–128 GB | README. C4 |
| Engine Spark q2 | 825.76 / 18.05 t/s at 2k; 822.98 / 13.84 t/s at 64k | DwarfStar README speed table. C4 |
| PP prefill (Mac TB5) | up to 1.85× at 64k-class prompts | README. C4 analog (not Spark) |
| PP decode (Mac TB5) | 30.59 → 24.67 t/s (−19.4%) | README. C4 analog |
| Mac TP | 50/50 routed-expert ownership; dense/attn/shared/embed/out replicated; 16–24 KB partial sums per sync gate | README. C4 analog |
| CUDA TP | even GPU counts, one server; Spark forbidden | README. C4 |
| PP protocol | trusted TCP, no auth, same commit, coordinator+workers, worker-to-worker data, KV replay on hash mismatch | README. C4 |
| KV @ 256k | ~3.5 GB on V4 architecture | third-party local-AI report. **C2**, `UNVERIFIED` as first-party |
| Derived expert q2 | ~7.00 MB / expert; ~77.1 GB all routed | this paper, §7. C3 |
| Derived active traffic | ~8.31 GB weights / decode token | this paper. C3 |
| Roofline | 273 / 8.31 ≈ 32.8 t/s if 100% of 273 GB/s is weight traffic | this paper. C3 |
| CX7 bytes/s | 25.0 GB/s theoretical | 200 Gbps / 8. C4 arithmetic |
| Activation payload | 16 KB (Flash gate vector) per TP message | DwarfStar README. C4 analog |

**Working-set walk (one Session, one box, headroom 16 GB = 12 OS + 4 scratch).** KV uses the C2 prior 3.5 GB / 256k until Phase 0 replaces it. q2-q4 is a derived C3, not a GGUF listing.

| Quant | Resident | +2k KV | +64k KV | +256k KV | +1M KV | +DSpark +64k | Fits 128? |
|---|---:|---:|---:|---:|---:|---:|---|
| q2 80.8 | 80.8 | 96.8 | 97.7 | 100.3 | 110.5 | 103.3 | yes, including 1M |
| q2-q4 ~92 | 92 | 108.0 | 108.9 | 111.5 | 121.7 | 114.5 | one Session yes, including 1M. Two 256k Sessions on *one replica* (shared weights, two KVs): 92+16+3.5+3.5 = 115 GB, fits. Two 1M Sessions on one replica: 92+16+13.7+13.7 = 135 GB, no |
| q4 153.3 | 153.3 | 169.3 | 170.2 | 172.8 | 183.0 | 175.8 | no. Needs TP-pair or stream |
| mxfp4 ~156 | 156 | 172 | 173 | 175 | 186 | 179 | no |

CSA/HCA/SWA mean the KV column is an *aggregate*. First-party: 2 SWA layers (window 128), then interleaved CSA (compress 4, attend top-512) and HCA (compress 128). Bytes/token are not 43 equal pages. The budget vector types KV by layer kind once the adapter exports `kvcache_bytes` per kind. Until then the prior is a scalar with a known lie (`UNVERIFIED` split, C2).

Unified memory is a first-order constraint. Model weights, KV, OS, CUDA scratch, DSpark, and any CPU-side AI-OS-1 agent contend for the same 128 GB and the same 273 GB/s. There is no HBM side car. A Ralph worker that wires 8 GB of activations next to a 110 GB 1M Session is an isolation bug, not a "background task."

### 2.3 Threat model

AI-OS-1 assumes DwarfStar's own trust model for the data path: a trusted network, no auth, identical commits. That is a lab invariant, not a product claim.

Threats AI-OS-1 *does* own:

- **Resource isolation between Sessions.** One 1M-context think Session must not silently evict another Session's hot experts or OOM the box.
- **Wrong-phase placement.** A prefill PP route left in place for decode.
- **Mispredicted working set.** Admit based on 8k that grows to 256k.
- **Graph thrash.** Placement that chases last-token routing.
- **Research-plane interference.** A loop writing a speculative placement into the live Assembly.
- **Quality drift.** TP reduction order and DSpark verification grouping are not byte-identical to single-box decode. DwarfStar already documents this. AI-OS-1 must not call that "the same model" in the do-no-harm gate.

Threats AI-OS-1 does *not* own: multi-tenant hostile users, CX7 compromise, weight exfiltration, prompt injection as a security boundary.

---

## 3. Related work

### 3.1 Inference engines that are not this OS

**vLLM** (Kwon et al., SOSP 2023, arXiv:2309.06180) made KV a paged virtual-memory problem. PagedAttention is the right idea for *dense* KV fragmentation on HBM-class devices. DeepSeek-V4's own paper states that hybrid CSA/HCA/SWA "violates fundamental assumptions behind PagedAttention and its variants": compression ratios differ by layer, indexer KV has a different embedding size, and leftover tokens live in a compression buffer. AI-OS-1 therefore types KV by layer kind. It does not pretend a single page size is a policy.

**SGLang** (Zheng et al., arXiv:2312.07104) adds RadixAttention: a radix tree over prefixes so multi-call programs reuse KV. That is a *prefix* reuse system. AI-OS-1's Sessions will use DwarfStar's on-disk KV store for resume. Radix-style prefix sharing across Sessions is a later extension, not v1, because Flash's compressed KV is not a uniform token grid.

**TGI** (Hugging Face Text Generation Inference) is a production server for a broad model catalog: continuous batching, tensor parallel, a regular HTTP surface. It is the class of system AI-OS-1 refuses to become. The first lab is one model family, one engine, one box class.

None of these three treat *routed expert ids* and *CX7 hop tax* as first-class scheduled resources on a 273 GB/s unified-memory box. They can be taught to. They are not the substrate.

### 3.2 MoE serving and expert caches

**MoE-Infinity** (Xue, Fu, Lu, Mai, Marina, arXiv:2401.14361) is the closest published cousin: personal machines, limited GPU memory, sparsity-aware expert cache, activation-aware offload. It shows that sequence-level expert traces predict the next fetch better than a naive LRU. AI-OS-1's affinity graph is the same instinct, lifted from "cache the hot experts on one GPU" to "place and pin across N bandwidth-bound boxes, and refuse if the predicted miss rate destroys decode."

Other systems in this class (ExpertFlow-style predictors, DAOP-style gate prediction, Mixtral offload runners) share the fetch-the-tail idea. DwarfStar already ships SSD streaming with an automatic cache budget, a 32 GB example flag, overlapped two-layer prefill headroom, and a compiled hotlist. AI-OS-1 does not re-implement the pager. It *budgets* it and *colors* it per Session.

### 3.3 Disaggregated prefill and decode

**DistServe** (Zhong et al., OSDI 2024, arXiv:2401.09670) and **Splitwise** (Patel et al., ISCA 2024, arXiv:2311.18677) split prefill and decode onto different GPU pools because the two phases have different batching, parallelism, and SLO shapes. DistServe in particular searches a parallelism configuration *before* deploy. That is predictive placement for datacenter goodput.

AI-OS-1 agrees that prefill and decode are different devices. It disagrees that the right Spark move is a standing PD cluster. On N = 2, a standing prefill box and a standing decode box means one box is idle during the other phase, and KV must move across 25 GB/s theoretical. At the C2 KV scale of 0.90 GB per 64k Session, a 16 GB/s payload (0.64 of line rate, `UNVERIFIED`, C2) is about 56 ms. That is cheap compared with minutes of decode. At 1M (C2: ~13.7 GB) it is about 0.86 s. The win is not "always disagg." The win is **phase-home**: PP or dual-box prefill when it pays, then a decode-home that does not hop.

### 3.4 NVIDIA Dynamo and Wide-EP, as contrast

**Dynamo** is a datacenter inference framework: disagg serving, KV routing, a planner, Kubernetes scale-out. **Wide-EP** on GB200/GB300 NVL72 spreads experts across an NVLink domain so each GPU holds few experts and arithmetic intensity rises. NVIDIA quotes up to 1.8× per-GPU decode from that effect, on that fabric.

AI-OS-1 is the opposite geometry. Two to eight Sparks, 200 Gbps between boxes, 273 GB/s inside a box. Wide-EP *increases* cross-node expert traffic. On CX7 that is the scarce resource for anything larger than a 16 KB vector. Antirez's own distributed-inference note is explicit: full tensor splits of large matrices are a bad bet on Mac and Spark links; the viable moves send little data. AI-OS-1 takes that as prior art, not as a slogan to invert.

### 3.5 DwarfStar as prior art, not as the OS

DwarfStar (antirez/ds4) is a narrow native engine for Flash (also GLM 5.2; Pro on high-memory machines). It already has:

- Asymmetric quants and imatrix recipes.
- SSD streaming with a routed-expert cache measured in GB or in expert slots.
- PP: `--role coordinator|worker`, `--layers A:B`, TCP WORK frames, worker-to-worker, KV prefix-hash replay, `--debug` hop telemetry, `--dist-prefill-chunk` / `--dist-prefill-window`.
- Mac-to-Mac TP: `--tensor-parallel`, 50/50 expert ownership, replicated dense/attn/shared, RDMA or TCP, 16 KB Flash messages.
- CUDA TP: `--cuda-tensor-parallel` on even intra-node GPU counts. Not Spark.
- DSpark speculative draft, opt-in, ~5.6 GiB, not byte-identical.
- `ds4-bench` frontiers, `kvcache_bytes`, continuation fixtures, `ds4-eval`.

Salvatore Sanfilippo has named "distributed inference (both serial and parallel)" as an explicit next focus. AI-OS-1 is an OS-shaped answer to that opening. It is not a rewrite of `ds4.c`.

### 3.6 Cluster schedulers, and why they are the wrong abstraction

**Borg** (Verma et al., EuroSys 2015), **Omega** (Schwarzkopf et al., EuroSys 2013), and **Kubernetes** (Burns, Grant, Oppenheimer, et al.) schedule containers against CPU, RAM, and disk. Gang scheduling and StatefulSets can start N ranks together. None of them see a router decision, a CSA versus HCA page, or a per-token CX7 tax. A Helm chart that launches coordinator and worker is a runbook. It will happily leave a PP route in place for a 200-token agent decode.

AI-OS-1 can *run on* Linux and can *be started by* a supervisor. Its scheduler is not kube-scheduler. The unit of accounting is the Session and the Slice, not the Pod.

### 3.7 Research loops

**Ralph** (Geoffrey Huntley) is an outer loop: the same objective, a fresh context, progress in files and git, not in the model's residual stream. Huntley's form is `while :; do cat PROMPT.md | agent; done`. The property AI-OS-1 wants is coherence-under-reset: the thesis lives in the forum, not in a 200k-token chat.

**Karpathy autoresearch** (`karpathy/autoresearch`) is an inner loop: edit one file, run a short experiment, keep or revert, repeat. The documented shape is a single metric, a keep/discard decision, and a lab notebook. Karpathy reported on the order of hundreds of nanochat experiments and a stacked 11% training-time win. The property AI-OS-1 wants is *pruned permutation search* with an explicit metric and a rebase onto a keeper.

Neither loop is the fabric. They are Loop types. A third type (for example a human lab notebook, or a Bayesian optimizer) must be addable by speaking the forum schema.

---

## 4. Threats to the obvious design

### 4.1 "Split the layers in half"

This is DwarfStar PP. It is correct when the model does not fit (Pro Q4 on two 512 GB Mac Studios is the documented case) and when long prefill can fill the pipeline. It is incorrect as a default for Flash q2 decode on Spark:

- q2 plus a 64k KV (C2: ~0.90 GB) plus 12 GB OS headroom plus 4 GB scratch is about 98 GB. It fits. PP then adds a hop and forbids single-box kernel locality for no capacity gain.
- Decode cannot pipeline micro-batches of the *same* Session. Token N+1 cannot start until token N has logits. DwarfStar states this without hedging.
- The Mac TB5 analog is −19.4% decode. Spark CX7 TCP may be better or worse (`UNVERIFIED`, C2). AI-OS-1 treats any PP-decode on a fitting model as a policy violation unless an Experiment on the target stack supersedes it at C4.

A subtler failure: splitting 0:21 / 22:output "because 43 is odd" ignores that layers 0–1 are SWA, layers 0–2 are hash-routed, and CSA/HCA alternate. A cut that puts all HCA on one side and all CSA on the other imbalances KV and attention time. PP cuts must be *timed* with `--debug` hop telemetry, not halved by layer index.

### 4.2 "TP the experts 50/50"

This is DwarfStar Mac TP and CUDA TP. It is correct when routed experts do not fit on one device and both ranks can work the same token. It is incomplete on Spark for three reasons.

1. **Spark has one GPU.** `--cuda-tensor-parallel` is forbidden. Inter-box TP would be a new Assembly kind that AI-OS-1 may *request* (Mac-style `--tensor-parallel` over CX7 RDMA or TCP). It is not a flag that already exists for `make cuda-spark`.
2. **Static 50/50 ignores the affinity graph.** Top-6 routing is not a random 6-subset. Coactivation is clustered. A cut that bisects a hot cluster sends 16 KB the wrong way on every layer those experts fire. Affinity-aware ownership can keep a coactivation clique on one rank and still balance bytes.
3. **q2 does not need it for capacity.** TP on q2 is a *latency* bet: half the expert bytes per box, replicated attention, plus 43 sync gates. The inner-loop model says this wins only if per-layer hop is hidden (RDMA-class, tens of microseconds). Single-box 18.05 t/s is 55.4 ms/token. At 0.45 ms per layer, 43 layers add 19.4 ms: 74.8 ms, about 13.4 t/s, and TP *loses* if none of that hop is hidden. At 1.0 ms per layer the add is 43 ms: 98.4 ms, about 10.2 t/s. **C3** model, hop values `UNVERIFIED` on Spark. The implication: do not TP q2 over TCP "because we have two boxes." Use the second box as a replica decode-home or as a prefill helper.

### 4.3 "Stream everything, RAM is a cache"

DwarfStar streaming is real and useful on 64 GB Macs and for Pro inspection. On a 128 GB Spark running q2, streaming a model that fits replaces 273 GB/s hits with NVMe hits. The miss model is brutal because *every decode token* re-routes. A 5% miss on 1.81 GB of active expert weights is 90 MB. At 3.5 GB/s NVMe (`UNVERIFIED`, C2) that is 26 ms, on a token that was 55 ms. Decode falls off a cliff. Streaming is a capacity mode and a cold-start mode, not a decode default for a fitting q2.

### 4.4 "Just run Kubernetes and gang-schedule two ranks"

A gang of two `ds4` processes with `--layers` is a runbook. It cannot refuse a 1M Session that would fit the ranks' RAM at admit and then starve the expert cache. It cannot move a Session from a PP Assembly to a single-box Assembly after prefill. It cannot publish router entropy into a forum. It is not model-aware.

---

## 5. Architecture

AI-OS-1 has two planes that share a schema and do not share a fate.

- **Inference plane.** Hard latency path. Sessions, Slices, Assemblies, admit, place, prefetch, meters.
- **Research plane.** Soft path. Forum, loops, ontology governance, auto-research workers.

A Loop that only reads its own traces is non-compliant. The scheduler, the placement engine, and every research LoopInstance subscribe to Topics and publish through the same `ForumPost` schema. Research publications are *not* runtime writes. The inference plane *consumes* ratified Decisions as policy snapshots.

### 5.1 System context

```mermaid
flowchart LR
  subgraph humans [Humans]
    Op[Operator]
    Lab[Lab notebook]
  end

  subgraph aios [AI-OS-1]
    API[Admit and Session API]
    Sched[Predictive scheduler]
    Place[Placement engine]
    RIL[Resource intelligence]
    Gov[Ontology governance]
    Forum[Forum store plus bus]
  end

  subgraph engine [DwarfStar assemblies]
    DS1[Spark A ds4]
    DS2[Spark B ds4]
    DSN[Spark N ds4]
  end

  subgraph loops [Loop instances]
    Ralph[Ralph outer]
    Auto[Auto-research inner]
    Future[Future loop type]
  end

  Op --> API
  Lab --> Forum
  API --> Sched
  Sched --> Place
  Sched --> DS1
  Sched --> DS2
  Sched --> DSN
  RIL --> DS1
  RIL --> DS2
  RIL --> DSN
  RIL -->|Observations| Forum
  Place -->|Plans plus Hypotheses| Forum
  Sched -->|Decisions consumed| Forum
  Ralph --> Forum
  Auto --> Forum
  Future --> Forum
  Gov --> Forum
  DS1 <--cx7--> DS2
  DS2 <--cx7--> DSN
```

On-die NVLink-C2C lives *inside* each GB10. It does not appear as an inter-box edge. The only inter-box AI-OS-1 link in v1 is CX7 (plus the 10 GbE management port, not used for activations).

### 5.2 Control and data planes

```mermaid
flowchart TB
  subgraph control [Control plane - AI-OS-1]
    Adm[Admit]
    Bud[Budget vector]
    Pol[Policy snapshot]
    Hom[Phase-home table]
    Col[Cache color table]
  end

  subgraph data [Data plane - DwarfStar]
    Tok[Tokenizer and sampler on coordinator]
    Pref[Prefill chunks]
    Dec[Decode tokens]
    KV[Per-slice KV]
    Exp[Expert cache]
    Hop[TCP WORK or TP partial sums]
  end

  subgraph fabric [CX7]
    Lnk[200 Gbps]
  end

  Adm --> Bud
  Bud --> Pol
  Pol --> Hom
  Hom -->|layer map expert ownership prefetch| Pref
  Hom --> Dec
  Pref --> Hop
  Dec --> Hop
  Hop --> Lnk
  Pref --> KV
  Dec --> KV
  Pref --> Exp
  Dec --> Exp
  Col --> Exp
```

Control-plane messages are small: admit, rehome, pin-set, deny, preempt. Data-plane messages are DwarfStar's existing frames. AI-OS-1 does not introduce a second activation protocol.

### 5.3 Research fabric

```mermaid
flowchart LR
  subgraph forum [Forum]
    KG[Append-only knowledge graph]
    Bus[Pub/sub by Topic]
    Snap[Policy snapshots]
  end

  subgraph types [Core types]
    H[Hypothesis]
    E[Experiment]
    O[Observation]
    C[Claim]
    D[Decision]
    X[Challenge]
  end

  subgraph actors [Agents]
    R[Ralph instance]
    K[Auto-research worker]
    S[Scheduler agent]
    P[Placement agent]
    I[RIL agent]
    Hmn[Human]
  end

  R -->|proposes objective| KG
  K -->|publishes Experiment plus Evidence| KG
  S -->|subscribes_to sched.*| Bus
  P -->|subscribes_to placement.*| Bus
  I -->|publishes_to resource.obs.*| Bus
  Hmn -->|challenges| X
  KG --> types
  Snap -->|ratified Decisions only| S
```

### 5.4 Why this is an OS

A scheduler daemon places jobs. An OS accounts, isolates, admits, and recovers.

| OS job | AI-OS-1 object | What DwarfStar already does | What AI-OS-1 adds |
|---|---|---|---|
| Process | **Session** | CLI/agent conversation, on-disk KV under `~/.ds4/kvcache` | Quota, color, phase-home, budget, preempt |
| Address space | **Slice** | `--layers`, expert half, streaming cache | Affinity-driven contents, pin set |
| Runnable image | **Assembly** | coordinator+workers or TP pair | Phase-specific Assembly; rehome across kinds |
| Accounting | Budget vector | `kvcache_bytes`, `--debug` bytes | Predicted + measured, CX7, miss rate |
| Isolation | Cache color + KV quota | One process, one cache | Multi-Session coloring so one 1M think cannot flush another |
| Admit | `api.sched.admit` | OOM or swap | Predictive refuse |
| Failure | Worker drop | Route invalidation, prefix-hash replay | Slice rematerialize, Session rehome, Observation, policy degrade |
| Policy | Policy snapshot | Flags | DoNotPPDecode, GatherAfterPrefill, PinHotSet, RefuseIfPredictedMiss |

**Session.** The unit of isolation. One conversation or agent trajectory. Owns a KV quota, a color, a predicted remaining token count, and a quality class (`byte_identical` | `tp_numeric` | `dspark_ok`).

**Slice.** The unit of placement. `{node_id, layer_range, expert_set, role, resident_bytes}`.

**Assembly.** The unit of execution. A typed set of slices plus a transport (`pp_tcp` | `tp_rdma` | `tp_tcp` | `single`). An Assembly can complete one forward pass of one phase.

A Session may use Assembly A for prefill and Assembly B for decode. That rehome is an OS operation. DwarfStar supplies the KV snapshot/load messages. AI-OS-1 decides *when*.

---

## 6. Runtime design

### 6.1 Control plane

AI-OS-1 runs one **controller** on a nominated Spark (can be Spark A). Workers are sidecar processes next to each `ds4` rank. In the lab they may be files and a small RPC. The schema does not care.

```
type NodeId = "spark-0" | "spark-1" | string
type Phase = "prefill" | "decode" | "speculate_verify"
type LayerKind = "swa" | "csa" | "hca" | "dense" | "shared_expert"
               | "routed_expert" | "router" | "head" | "embed"
type Transport = "single" | "pp_tcp" | "tp_rdma" | "tp_tcp"

type SessionId = string
type SliceId = string
type AssemblyId = string
type Color = uint16   // expert-cache partition

type Session = {
  id: SessionId
  quality: "byte_identical" | "tp_numeric" | "dspark_ok"
  phase: Phase
  ctx_now: uint32
  ctx_limit: uint32
  predicted_gen_p50: uint32
  predicted_gen_p95: uint32
  kv_bytes_now: uint64
  color: Color
  assembly_id: AssemblyId
  decode_home: NodeId
  admitted_budget: BudgetVector
}

type Slice = {
  id: SliceId
  node: NodeId
  layers: {lo: uint16, hi: uint16} | "output"
  experts: {layer: uint16, id: uint16}[] | "all" | "none"
  role: "coordinator" | "worker" | "tp_rank0" | "tp_rank1" | "single"
  resident_bytes: uint64
}

type Assembly = {
  id: AssemblyId
  kind: Transport
  slices: SliceId[]
  model: "flash-q2" | "flash-q2q4" | "flash-q4" | "flash-mxfp4" | "pro-q2"
  dspark: bool
}
```

Control RPCs:

```
Admit(req) -> {ok: true, session: Session} | {ok: false, reason: DenyReason}
Rehome(session, to: AssemblyId) -> Result
Preempt(session, mode: "kv_offload" | "strip" | "kill") -> Result
Pin(session | color, experts: ExpertId[]) -> Result
PublishPolicy(snapshot_id) -> Result   // inference plane pulls; research cannot push live
```

`DenyReason` is closed: `no_decode_home`, `p95_kv_exceeds`, `predicted_tps_below_slo`, `pp_decode_forbidden`, `dspark_plus_ctx_exceeds`, `quality_unsatisfied`.

### 6.2 Data plane

The data plane is DwarfStar. AI-OS-1 does not frame activations.

**Prefill.** Legal Assemblies: `single`; `pp_tcp` with a timed layer cut; on a future Spark-TP port, `tp_rdma`. Chunk size starts at DwarfStar's default 4096 (`--dist-prefill-chunk`). AI-OS-1 may change the chunk only as an Experiment.

**Decode.** Legal default for Flash q2: `single` on `decode_home`. Legal for Flash q4: `tp_rdma` if the lab stands up a CX7 verbs path, else `tp_tcp` with the hop model applied before admit, else `pp_tcp` as a *capacity* fallback that the SLO gate is expected to fail.

**Speculate-verify.** DSpark is a Session flag. It adds 5.6 GiB to every decode-home and a verification batch. It is incompatible with `quality=byte_identical` unless `--dspark-strict` / ordinary decode is used. AI-OS-1 will refuse DSpark at 1M context on q2 if the p95 working set exceeds the box (see §9).

**CX7 use.** Two shapes only:

1. PP WORK frames: hidden states, ~16 KB × batch × chunk. Bandwidth-light, latency-heavy on decode.
2. KV gather / snapshot: large, rare, at phase change. Bandwidth-heavy, once.

TP partial sums (16–24 KB × layers × tokens) appear only if a Spark-to-Spark TP Assembly exists. Until that Experiment lands at C4, AI-OS-1 does not assume it.

### 6.3 DwarfStar adapter

The adapter is the only engine-facing surface. It is allowed to parse logs, set flags, write placement files, and call the existing distributed RPCs. It is not allowed to patch MMA.

**Reads (hook).**

| Signal | Where | Used for |
|---|---|---|
| Layer map, tensor names, quant mix | GGUF + startup log | Slice construction |
| `--layers` coverage | coordinator route | Assembly completeness |
| Expert ids per token / microbatch | router output; adapter requires a side channel DwarfStar does not yet export as a stable API | affinity updates, miss prediction. **C2 risk**: if the engine will not export ids, AI-OS-1 falls back to the compiled hotlist and hash layers only |
| SSD cache hits, dynamic slot count, preload | streaming startup + runtime counters | RIL |
| `kvcache_bytes` | `ds4-bench` / session | meters |
| Hop telemetry | `--debug`: local eval ms, downstream wait, send ms, in/out bytes | PP cut timing |
| Role and transport | flags | Assembly kind |
| DSpark accept length, threshold | DSpark counters | speculate budget |
| Worker hash mismatch | protocol | recovery |
| Continuation fixture result | `tests/test-vectors` | quality gate |

**Writes (hint).**

| Hint | Engine flag / action | Refuses to do |
|---|---|---|
| Layer cut | `--layers`, coordinator/worker roles | Invent a new PP protocol |
| Expert pin set | streaming preload / cache-experts budget / future ownership map | Rewrite the pager |
| TP ownership | only if Mac-style TP is ported; else no-op | `--cuda-tensor-parallel` on Spark |
| Prefill window/chunk | `--dist-prefill-window`, `--dist-prefill-chunk` | Change default without Experiment |
| KV snapshot/load | existing coordinator snapshot messages | Second KV format |
| Power | not used for scheduling | Thermal policy theater |
| Activation bits | `--dist-activation-bits` | Treat 8-bit as quality-neutral. README: 16-bit did not help much |

**Refuses to hook.** Kernel bodies, quant recipes at runtime, sampler math, tokenizer, the unauthenticated protocol (no "we added TLS" in v1), GLM-specific paths except as a later model-family extension.

**CHANGE_REQUEST (ledger).** Export of per-token expert ids and per-layer kind on the CUDA-Spark path is the one engine patch AI-OS-1 needs and does not have. Until it lands, affinity updates use (a) hash routing on layers 0–2, which is a function of token id, and (b) whatever counters the streaming hotlist already exposes. This is a C2 dependency, listed as a risk on Decision D6.

### 6.4 Failure and recovery

DwarfStar: a worker disconnect drops the route; in-flight requests fail; later calls see an incomplete route; the coordinator keeps the token history and replays the prefix to rebuild worker KV; a 64-bit prefix hash stops a restarted worker at position 0 from accepting work for position N.

AI-OS-1 adds:

1. **Slice health.** A sidecar heartbeat. On drop, mark the Assembly unhealthy, publish `Observation(node.down)`.
2. **Rehome.** If the Session is q2 and another decode-home is alive, gather-or-replay onto `single` there. If not, degrade to streaming on the survivor (capacity mode) or deny further tokens.
3. **Replay budget.** Replay is prefill-priced. AI-OS-1 charges it to the Session and will strip (text kept, KV dropped) rather than replay a 1M prefix on a box that is already at p95.
4. **Policy degrade.** `DoNotPPDecode` stays in force. A surviving pair does not "temporarily PP-decode to keep going" unless the operator sets `quality` aside. The default is to refuse rather than silently change the numeric path.
5. **Forum.** Every fail/rehome is an Observation. Repeating a dead-end rematerialize without citing the last one is a process defect.

---

## 7. Expert placement engine

Placement is a graph problem. For q2-on-128 GB it often has a boring answer (replicate everything on each decode-home). The graph still matters: it drives pin sets, cache colors, q4 ownership, and N-box cuts.

### 7.1 Affinity graph

**Vertices.**

```
type VExpert = {kind: "expert", layer: uint16, id: uint16}     // 43 × 256
type VLayer  = {kind: "layer",  index: uint16, attn: "swa"|"csa"|"hca"}
type VClass  = {kind: "token_class", id: string}               // extension, after ratify
type VNode   = {kind: "node", id: NodeId, mem_bytes: uint64, bw_gbs: 273}
type VLink   = {kind: "link", a: NodeId, b: NodeId, gbs: 25.0, lat_model: "tcp"|"rdma"}
```

**Edge types (v1 requires the first three; the fourth is topology).**

1. **Coactivation** `expert --coact--> expert`. Same token, same layer or adjacent layer (`|l_i - l_j| ≤ 1`). Weight is a count in the last window. This is the cut-cost edge.
2. **Membership** `expert --in--> layer`. Weight is predicted bytes if that expert fires (q2: 7.00 MB).
3. **Traffic** `layer --hop--> link` and `expert --remote--> link`. Weight is expected activation bytes if the expert is not on the token's current node.
4. **Class** `token_class --routes--> expert`. Extension. Not a v1 API field.

**Frozen object.**

```
type AffinityGraph = {
  version: uint64
  window_tokens: uint32          // last-window length, default 2048
  vertices: Vertex[]
  edges: {src, dst, type: "coact"|"in"|"hop"|"class", weight: float64}[]
  hot_set: {layer: uint16, id: uint16, count: uint32}[]
  updated_at: time
}
```

### 7.2 Update rule and cold start

**Keeper I2 (C3, synthetic).** Last-window counts.

On the synthetic in Appendix L2 (20 windows × 2000 tokens, top-6, 70/30 Zipf-40 + class noise, three regimes: code-like, prose-like, uniform), next-window hit rate at hot-set 48:

| Rule | Mean | Code | Prose (after switch) | Uniform | Min |
|---|---|---|---|---|---|
| Last window | 0.688 | 0.941 | 0.881 | 0.243 | 0.239 |
| Last two windows | 0.685 | 0.941 | 0.864 | 0.250 | 0.248 |
| EMA α = 0.3 | 0.689 | 0.941 | 0.875 | 0.250 | 0.247 |
| EMA α = 0.7 | 0.672 | 0.941 | 0.823 | 0.252 | 0.249 |
| Class-conditioned | 0.636 | 0.914 | 0.792 | 0.203 | 0.058 |

Slow EMA loses the switch. Class-conditioning helps only if the class label is right; on this draw it lost. **Default: last window of 2048 tokens.** Fast EMA is a legal Experiment. `TokenClass` stays unratified.

**Cold start.** No traces.

1. Layers 0–2: hash routing is a function of token id (first-party). AI-OS-1 can prefetch those experts from the prompt token ids before the first forward. This is a real prefetch, not a guess.
2. Other layers: uniform prior, or DwarfStar's compiled streaming hotlist if present.
3. q2 that fits: skip sharding. Load resident. The graph still fills, for the next model or the next color.

**Decay.** Leaving the window is the decay. No second time-constant in v1.

### 7.3 Placement algorithm

Name: **GreedyCut-KL**. Complexity: O(E + P·S) with E edges in the window graph, P refine passes (default 8), S pair-candidates per pass. Full expert count is 43×256 = 11008. v1 only offers the last-window hot 2048 experts for swaps, so S ≤ 2048 and a pass is O(S²/n) pair trials with an early exit. This is a lab algorithm, not a datacenter partitioner.

```
PLACE(graph G, nodes N[1..n], model M, phase):
  if M fits on one node and phase == decode:
      return {each decode-home: Slice(experts=all, layers=all, kind=single)}
         // do not shard. Affinity used only for colors / future streaming.

  if phase == prefill and speedup_pp_predicted > 1 and N >= 2:
      cut = TIMED_LAYER_CUT(N)   // not n_layers/n; use last --debug times
      return PP slices

  // capacity or q4 or explicit TP experiment
  seed = GREEDY:
      sort experts by coact degree desc
      assign expert e to node that minimizes
          λ * extra_cut(e, node) + (1-λ) * max(0, load(node)+size(e) - cap(node))
      λ = 0.7   # C1/C2 knob: cut vs load. Not an invariant. Phase-2 auto-research owns it.
  refine = KERNIGHAN_LIN(seed, max_pass=8):
      consider swaps of one expert from node i with one from j
      accept if cut decreases and both stay under cap
      stop if a pass improves cut by < 1%
  pin = top window experts until pin_budget (default 32 GB if streaming else all)
  return slices + pin set
```

**When not to shard.** If `resident(M) + kv_p95 + headroom <= 128 GB`, sharding experts is a latency bet, not a capacity move. The scheduler must say so. Inner loop I1: TP q2 wins only at RDMA-class hops. PP q2 decode never wins on the model.

**When to pin a hot-set.** When streaming is the only way to run (q4 on one box, Pro on 128 GB). Pin last-window experts up to the automatic DwarfStar budget. Do not pick 32 GB by taste if the engine's automatic budget is in play; the 32 GB flag is an Experiment, not a default.

**When to refuse.** Predicted miss rate on the pinned set implies `t_decode` below SLO, or PP-decode would be the only Assembly, or p95 KV plus model exceeds every node.

### 7.4 Worked examples

**N = 2, Flash q2, 64k, two Sessions.**

- Working set per decode-home: 80.8 + 0.90 + 12 + 4 = 97.7 GB. Fits twice (one replica per box).
- Placement: two `single` Assemblies. No expert *shard*. The graph still does four jobs on this happy path: (1) hash-layer prefetch from prompt token ids before the first forward; (2) last-window HotSet as a *watchdog* (if Jaccard drift exceeds 0.5, RIL publishes; the scheduler does not reshuffle a fitting resident model); (3) pick the gather target after PP prefill (node whose slices already hold more of the high-degree layers); (4) color the cache if a third Session streams a tail. "Do not shard" is a placement *output*, not an unused engine.
- If Session 1 prefills 200k tokens: PP prefill is legal. Predicted PP speedup on the Mac analog grows with prompt length (1.38× at 9k, 1.85× at 64k). After prefill, KV is striped. Using the C2 KV prior, 200k is about 2.73 GB. At a C2 payload rate of 16 GB/s (0.64 of 25 GB/s line rate, `UNVERIFIED`, same constant as §3.3), gather is 2.73/16 ≈ 171 ms. Remaining decode of 4000 tokens at the 64k-class engine point (13.84 t/s) is 4000/13.84 ≈ 289 s single-box. A 19.4% PP-decode tax (Mac analog, C2 on Spark) is 13.84 × 0.806 ≈ 11.16 t/s, or 4000/11.16 ≈ 358 s. The extra 69 s of decode tax dwarfs 171 ms of gather. Gather wins. Rehome to `single` on the node the graph marks as holding more coactivation-heavy layers.

**N = 2, Flash q4, 64k, one Session.**

- 153.3 + 0.90 + 16 > 128. Single-box resident is impossible.
- GreedyCut-KL on 43×256 experts, ~7 MB × (Q4/Q2) ≈ 14 MB each (`UNVERIFIED` scale, C2; q4 GGUF is 153.3 vs 80.8 so routed-dominant). Each node gets about 77 GB routed + ~4 GB non-routed + 0.90 GB KV ≈ 82 GB if non-routed is replicated as in Mac TP, or less if a future cut also shards attention. Fits.
- Static 50/50 by expert id is the DwarfStar default. GreedyCut-KL moves a coactivation clique (say experts 17, 18, 41, 200 on layers 30–36) onto one rank if the cut shrinks. That is the increment.
- Decode Assembly is `tp_rdma` or `tp_tcp`, not `pp_tcp`, unless TP cannot be stood up. PP-decode of q4 is the capacity fallback.

**N = 4, Flash q2.**

- Four decode-homes. Throughput scales with Sessions, not with a single Session's t/s.
- A 1M Session: KV C2 ~13.7 GB, WS ~110.5 GB. Still one box. The other three serve other Sessions or PP-prefill helpers.
- Do not build a 4-stage PP decode. Inner loop: PP-4 at 0.45 ms hop was only a tiny model-tax; the *measured* tax is per-stage imbalance plus a full extra sequential wait. Four stages make imbalance worse. Forbidden by `DoNotPPDecode` unless a C4 Spark measurement supersedes.

**N = 4, Flash q4.**

- Two TP-pairs. Pair (0,1) is Assembly α, pair (2,3) is Assembly β. Sessions pin to a pair because KV is lockstep-replicated in the Mac TP design. Moving a Session across pairs is a gather of both ranks' KV.

**Optional Mac Studio 512 GB.** Isolated capacity node for Pro. Not in the Spark CX7 admit set. A Forum Topic `fabric.hetero.mac` may exist. The scheduler's Spark policy does not read it in v1.

### 7.5 Stability

**Thrash rule.** An expert moves only if (a) it has been outside its current node's last-window top-k for 4 consecutive windows, and (b) predicted hit-rate gain ≥ 0.05, and (c) move cost (NVMe or CX7 bytes) < predicted save over the next 2048 decode tokens. Otherwise stay.

**Hysteresis.** The pin set is the union of the current top-k and the previous pin set, minus experts absent for 4 windows. This is the only extra state beyond the graph.

**Graph version.** Every PLACE output cites `AffinityGraph.version`. A stale version cannot apply.

---

## 8. Resource intelligence layer

RIL is a meter publisher, not a second scheduler. It samples, types, and publishes. It does not admit.

**Sampled signals.**

| Signal | Unit | Source | Topic |
|---|---|---|---|
| Unified memory used / pressure | bytes, 0–1 | `os`, `cuda-mem`, cgroup | `resource.obs.mem` |
| Achieved mem bandwidth | GB/s | PMU or DwarfStar accounting if present; else derived `active_gb * tps` | `resource.obs.bw` |
| CX7 bytes and util | bytes/s, 0–1 | `ethtool` / RDMA counters / `--debug` in/out | `resource.obs.cx7` |
| NVMe streaming miss | 0–1, plus slots | DwarfStar cache counters | `resource.obs.stream` |
| KV footprint by layer kind | bytes | adapter, typed CSA/HCA/SWA | `resource.obs.kv` |
| Router entropy | nats, per layer | expert-id histogram | `resource.obs.router` |
| Hot-set drift | 1 − Jaccard(window_i, window_{i-1}) | placement | `resource.obs.hotset` |
| Hop tax | ms local / ms wait / ms send | `--debug` | `resource.obs.hop` |
| DSpark accept | tokens/verify | DSpark counters | `resource.obs.dspark` |

**Observation body.**

```
type RilObservation = {
  node: NodeId
  session: SessionId | null
  signal: string
  value: float64
  unit: string
  src: "engine" | "os" | "derived"
  at: time
}
```

Published as `ForumPost` with `ontology_types=["Observation"]`, `confidence=C4` if measured on this stack, `C3` if derived, `C2` if a proxy. Grain: roll up per Experiment or per 10 s bin, not per token (Decision I4).

**Typed implications, not policies.** RIL may attach a note "hot-set Jaccard 0.41, below 0.5" . The 0.5 threshold is the same number the placement watchdog uses. RIL may not change a Slice. The scheduler consumes the note on the next admit or on a 10 s retune tick.

**CPU/GPU contention.** A AI-OS-1 controller, a Ralph worker, and `ds4` share 128 GB and 273 GB/s. RIL publishes `resource.obs.agent_tax`. The policy snapshot may cap research workers to a CPU set and a memory ceiling so a loop cannot steal decode bandwidth. This is isolation, not a fairness framework.

---

## 9. Predictive scheduler and predictive budgeting

The scheduler's job is to say yes or no *before* the first prefill chunk, and to re-check at phase change.

### 9.1 Budget vector

Frozen interface `budget.vector.v0`:

```
type BudgetVector = {
  // predicted
  mem_resident_bytes: uint64     // model slice + pins + DSpark
  kv_bytes_now: uint64
  kv_bytes_p50: uint64           // ctx_now + gen_p50, typed by layer mix
  kv_bytes_p95: uint64
  expert_ws_bytes: uint64        // predicted hot-set
  miss_rate: float64             // 0 if resident
  act_bytes_per_token: uint64    // 16 KiB * hops_per_token
  cx7_bytes_per_token: uint64    // activations + any TP sums
  t_prefill_s: float64
  t_decode_ms: float64           // see below
  t_gather_ms: float64           // 0 if no rehome
  predicted_tps: float64
  // measured, filled after start
  meas_tps: float64 | null
  meas_miss: float64 | null
  meas_cx7_Bpt: float64 | null
  // binding
  phase: Phase
  decode_home: NodeId
  assembly: AssemblyId
  hops_per_token: uint16         // 0 single, 1 PP, ~43 TP
}
```

**Units.** Bytes, seconds, milliseconds, tokens/s. No "GPU%" as a budget.

**Decode time model (C3).**

```
t_mem_ms      = 1000 / tps_engine(ctx)          // table from DwarfStar, interpolated
t_miss_ms     = miss_rate * active_expert_GB / ssd_gbs * 1000
t_hop_ms      = hops_per_token * hop_ms_model
t_decode_ms   = t_mem_ms + t_miss_ms + t_hop_ms
predicted_tps = 1000 / t_decode_ms
```

`tps_engine(ctx)` is the published Spark curve (18.05 at 2k, 15.10 at 16k, 14.43 at 32k, 13.84 at 64k), linearly interpolated in log-context, C2 outside that range. `ssd_gbs` defaults to 3.5 (`UNVERIFIED`, C2) and is replaced by an RIL meter at C4. `hop_ms_model` defaults to **8.0 ms** for a PP TCP hop, taken from the Mac TB5 extra 7.8 ms analog (C2 on Spark), and to **0.03 ms** for a claimed RDMA TP gate (C2, `UNVERIFIED` on Spark). Bandwidth of a 16 KB hop on 25 GB/s is 0.6 μs. The tax is software and sequencing, not the wire.

**CX7 decode-token tax in the vector.** `cx7_bytes_per_token = act_bytes_per_token`. For PP that is one hidden-state. For TP that is `2 * 16 KiB * n_layers` if every layer exchanges both ways (`UNVERIFIED` shape, C2). The *time* tax is `t_hop_ms`, not the byte count. Both are stored so a future Experiment can see which one binds.

**Miss rate as time.** `t_miss_ms` is the only channel by which a cache miss enters admit. A miss rate of 0.05 at 1.81 GB active experts and 3.5 GB/s is 26 ms. That is a first-class reason to refuse streaming decode on a fitting model.

### 9.2 Predictors versus meters

| Field | Predicted from | Replaced by meter |
|---|---|---|
| `kv_bytes_*` | C2 3.5 GB / 256k × tokens, typed later by CSA/HCA/SWA mix | `kvcache_bytes` |
| `miss_rate` | 1 − last-window hit on pin set | streaming counters |
| `t_prefill_s` | 800 t/s class engine table × PP speedup model | wall clock |
| `t_decode_ms` | equation above | `ds4-bench` generation column |
| `hop_ms_model` | analog | `--debug` wait+send |
| `gen_p50/p95` | request hint, else table: chat 512/2k, agent 4k/16k, think 16k/32k | actual remaining |

Predictors are C2/C3. Meters are C4. Admission uses predictors. Retune uses meters.

### 9.3 Admission rule

```
ADMIT(req, nodes, policy):
  B = PREDICT(req)                         // two vectors: B_prefill, B_decode
  homes = nodes that can host B_decode.mem_resident + B_decode.kv_bytes_p50
  if homes empty: DENY no_decode_home

  if B_decode.assembly.kind == pp_tcp and model_fits_single:
      DENY pp_decode_forbidden

  if B_decode.kv_bytes_p95 + B_decode.mem_resident + headroom > home.mem:
      DENY p95_kv_exceeds

  if B_decode.predicted_tps < policy.slo_tps:   // default: 0.95 × single-box table
      DENY predicted_tps_below_slo

  if req.dspark and B_decode.mem_resident includes 5.6 GiB
     and p95 still exceeds: DENY dspark_plus_ctx_exceeds

  if req.quality == byte_identical and B_decode.assembly is tp_* or dspark:
      DENY quality_unsatisfied

  bind decode_home = least-loaded(homes)
  reserve on decode_home: kv_p50 + resident
  if prefill Assembly is pp_tcp:
      reserve only slice RSS + striped kv_now on each rank
  return OK
```

**Inner loop I3 (C3, 1-node q2, 800 arrivals, resident Sessions, mix of chat/agent/think/long, cap 32 live).**

| Policy | Admitted | Refused | Would-fit among refused | OOM/preempt |
|---|---|---|---|---|
| Peak (reserve kv(ctx+gen)) | 384 | 416 | 288 | 0 |
| p95 only | 413 | 387 | 252 | 39 |
| Phase (current kv only) | 402 | 398 | 271 | 28 |
| Phase + p50 floor + p95 cap | 383 | 417 | 267 | 0 |

On this mix the keeper matches peak on safety and does not beat it on admit rate, because p50 of think/long is already large. The *reason* to keep the vector (not a scalar) is not this mix. It is that **prefill reservations are different**: a PP prefill may use both boxes' slice RSS for 20 s and then release one box entirely after gather. A scalar peak held on both boxes for the whole Session would strand a decode-home. The phase split is for *where* the reservation lives, not for being optimistic about KV growth. Optimism OOMed.

**Worked refuse.** q2 + DSpark (5.6 GiB) + 1M context (C2: 13.7 GB KV) + 12 + 4 = 116.1 GB. Fits, barely. Two such Sessions on one box do not. The second is denied even if prefill would have started. q2 without DSpark at 1M is 110.5 GB; a second 64k Session (0.90 GB) still fits; a second 1M does not.

### 9.4 Misprediction: preemption and KV offload

If `meas_tps < 0.85 * predicted_tps` for 64 consecutive tokens, or `kv_bytes_now > kv_bytes_p95`:

1. **Offload.** DwarfStar disk KV snapshot for the lowest-priority Session on that home (`/strip`-equivalent: text kept, KV dropped, or full snapshot). Replay cost is charged at prefill prices.
2. **Preempt.** Pause generate, keep KV if it still fits.
3. **Kill.** Last resort. Publish a dead-end Observation.

AI-OS-1 does not swap experts of a *fitting* q2 to "make room." That would invent a miss rate the admit rule just forbade. It preempts Sessions.

---

## 10. Meta-loop: research fabric

The inference OS and the research OS share Topics and the confidence rubric. They do not share writers on the hot path.

### 10.1 Shared confidence rubric

Closed. No other scale is legal. Finer grain is a note, not an enum.

| Grade | Name | What the critic would actually see | Legal uses |
|---|---|---|---|
| **C1** | Speculation | Analogy, aesthetic preference, or "models often…" with no citation and no model | Brainstorming only. Must not constrain the architecture |
| **C2** | Plausible | First-principles argument *or* a citation from a *related* system, no measurement on this stack | Design alternatives, backlog. Must not become an invariant |
| **C3** | Supported | One measurement, one simulation with stated assumptions, or a direct citation whose setup matches the claim's variables | Default maximum for this paper's new mechanisms |
| **C4** | Corroborated | Two independent evidence sources, *or* one measurement on the target stack (DwarfStar + Flash + Spark, or a faithful replay of its traces) | May become a scheduling heuristic |
| **C5** | Settled | Reproduced on the target stack, failure modes named, not overturned by a later forum Challenge | May become an invariant or a default policy |

Rules: original mechanisms start at C2; C3 requires analog, envelope, or sim; C4/C5 require a lab. Published DwarfStar / NVIDIA / DeepSeek numbers are C4 for the exact quantity, C2 if extrapolated. A Decision that rests on C1/C2 lists that claim as a risk. Confidence is revised, never silently overwritten. Auto-research declares its target grade before running (usually C3).

### 10.2 Two-tier ontology and governance

**Tier 0, core, frozen names.**

`Agent`, `Loop`, `LoopInstance`, `Topic`, `Hypothesis`, `Experiment`, `Observation`, `Evidence`, `Claim`, `Decision`, `Challenge`, `OpenQuestion`, `Artifact`, `ConfidenceAssessment`, `OntologyTerm`.

**Relations, closed verbs.** `proposes`, `tests`, `supports`, `contradicts`, `refines`, `supersedes`, `subscribes_to`, `publishes_to`, `ratifies`, `challenges`, `owns`, `consumes`, `produces`.

**Tier 1, extensions used in this paper (proposed, not all ratified for the *external* scheduler API).**

| Term | Parent | Definition | Hypothesis it helps |
|---|---|---|---|
| `HotSet` | Observation | Experts in the last window's top-k by count | H-aff-1 |
| `PrefetchHorizon` | Claim | Tokens ahead we are willing to pin for | H-place-2 |
| `RouterEntropy` | Observation | Per-layer entropy of expert-id histogram | H-aff-2 |
| `DecodeHome` | Decision | Node reserved for a Session's decode Assembly | H-place-1 |
| `CacheColor` | Claim | Partition of the expert cache owned by a Session | H-iso-1 |
| `HopTax` | Observation | Extra ms per token from inter-box sequencing | H-place-1 |
| `BudgetVector` | Claim | The frozen admit object | H-adm-1 |
| `Assembly` | Claim | Typed slice set + transport | H-os-1 |
| `PolicySnapshot` | Decision | Ratified Decisions compiled for the inference plane | H-fab-1 |

**Governance service.** Small. Inputs: a proposed `OntologyTerm(extension)` with definition, parent, one worked example, and one Hypothesis. Checks: name collision, synonym against existing definitions (string + embedding optional, C1). Outputs: `ratifies` or reject with reason. Never silently renames a core type. Unratified terms may appear in the ledger. They may not appear in `api.sched.admit` field names. `BudgetVector` and `Assembly` are core-adjacent: they are frozen interfaces in this paper and treated as ratified for the lab.

### 10.3 Forum schema and perimeter

```
type RelationVerb = "proposes"|"tests"|"supports"|"contradicts"|"refines"
                  | "supersedes"|"subscribes_to"|"publishes_to"|"ratifies"
                  | "challenges"|"owns"|"consumes"|"produces"

type ForumPost = {
  id: string                    // ULID
  agent_id: string
  loop_instance_id: string | null
  topic: string[]               // e.g. "placement.affinity", "sched.budget.decode"
  ontology_types: string[]      // core or ratified
  confidence: "C1"|"C2"|"C3"|"C4"|"C5"
  parents: string[]             // prior posts
  relations: {verb: RelationVerb, target: string}[]  // required for Evidence
  produced_at: string           // ISO-8601
  body_type: "Hypothesis"|"Experiment"|"Observation"|"Evidence"
           | "Claim"|"Decision"|"Challenge"|"OpenQuestion"|"Artifact"
  body: object
}

type EvidenceBody = {
  observation_or_cite: string
  hypothesis: string
  verb: "supports" | "contradicts" | "refines"
}
```

Lab storage: `forum/YYYY/ULID.json` plus `forum/index.jsonl`. A later service can ingest the same objects.

**Consult queries (v1 is grep-plus-index, not a magic reasoner).**

- `has_tried(text)` → Experiments whose protocol or rejected permutation matches.
- `best_claim(topic)` → Claims on that Topic ordered by confidence, then recency, with open Challenges attached. An Evidence child with `verb=contradicts` is listed next to the Claim.
- `open_challenges(claim_id)`.

**Publish.** Wins and dead ends. A dead end is first-class. Repeating one without a `parents` cite is a process defect the Ralph contract treats as a fail.

**Subscribe.** At `LoopInstance` start, the agent declares Topics. New posts are visible on the next tick. No realtime interrupt in v1.

**Challenge ≠ delete.** `supersedes` is explicit. Old confidence grades remain on the parent.

**Perimeter.** Scheduler, placement, and RIL *subscribe_to* `sched.*`, `placement.*`, `resource.obs.*`. They publish Observations and (placement) Hypotheses. They consume only `PolicySnapshot`s compiled from ratified Decisions. A research worker that writes a Slice map directly is out of contract.

**Grain (keeper I4).** Decisions and Experiments are the consult default. Observations roll up per Experiment or per 10 s bin on `resource.obs.*`. Per-event posts are a drown. A fresh agent must be able to recover `DoNotPPDecode` in one `best_claim("sched.budget.decode")`.

### 10.4 Ralph contract

```
type RalphInstance = {
  loop: "ralph"
  objective: string             // the thesis, in one paragraph
  budget: {iters: uint16, tokens: uint64}
  reads: Topic[]
  writes: ("Claim"|"Decision"|"Challenge"|"OpenQuestion")[]
  terminate: "SUCCESS"|"STALL"|"BUDGET"
}
```

Ralph owns thesis coherence. Each iter: read the paper + forum index, critique, edit artifacts, publish. Ralph may accept or Challenge an inner-loop keeper. Ralph may not silently drop a contradiction. If an Experiment contradicts the thesis, the thesis updates.

### 10.5 Karpathy-style auto-research contract

```
type AutoResearchInstance = {
  loop: "karpathy_auto"
  question: string              // one named variable set
  target_grade: "C3"            // usual
  metric: string                // one number, direction
  space: {name: string, values: any}[]
  prune: "beam"|"successive_halving"|"greedy_rebase"
  keep: any | null
  discarded: {value: any, metric: float64, reason: string}[]
}
```

Rules: no Cartesian product. Declare the space, prune first by a cheap bound (for placement: bandwidth math), run the rest, keep one, rebase. Max 3 concurrent inner topics. Report to the forum, do not edit the thesis.

This writing pass ran four inners sequentially (Appendix L1–L4). Keepers are Decisions D2–D5.

### 10.6 Adding a third loop type

A new Loop is a record `{name, contract_fields, legal_body_types}`. It must `subscribes_to` at least one Topic it did not author. That is the only join rule. No forum rewrite.

### 10.7 Plane separation

```
Inference tick:  meters -> (optional retune if meas << pred) -> next token
Research tick:   forum pull -> think -> publish
Compile tick:    human or Ralph promotes Decision -> PolicySnapshot
```

The compile tick is the only promotion path. It is not automatic in v1. A C3 keeper from this paper may be compiled by the operator. A C4 Spark measurement may be compiled by Ralph with a Challenge window.

---

## 11. Benchmarking and evaluation plan

Metrics must be collectable on Sparks with `ds4-bench`, `ds4-eval`, adapter counters, and `ethtool`. Quality is never mixed into a speed score.

### 11.1 Speed and resources

| Metric | How | Gate |
|---|---|---|
| Prefill t/s at 2k, 16k, 64k, 256k | `ds4-bench` frontiers, Promessi Sposi | report |
| Decode t/s at those frontiers | same, generation column | **do-no-harm:** ≥ 0.95 × single-box q2 table at the same frontier, for any Assembly AI-OS-1 selects on a fitting q2 |
| TTFT | wall to first decode token | report, plus gather time if rehome |
| TPOT | inter-token | report |
| Expert-cache hit | streaming counters; 1.0 if resident | ≥ 0.99 on fitting q2 (else we streamed by mistake) |
| CX7 bytes/token | `--debug` + NIC | PP decode should not appear on fitting q2 |
| Working set | RSS + `kvcache_bytes` | never swap; never > 128 − 8 GB slop |
| Admit-refuse rate | scheduler log | report; break out `pp_decode_forbidden` vs `p95_kv_exceeds` |
| Hop tax | `--debug` wait+send | PP prefill only, or TP Experiment |

### 11.2 Quality, separate

DwarfStar already has official continuation vectors and `ds4-eval` fixtures.

| Check | Method | Gate |
|---|---|---|
| Continuation match | frozen prompt set, greedy, `byte_identical` Sessions | 100% vs single-box q2 on the same commit |
| `ds4-eval` q1–q4 token-count gate | DwarfStar README "Capability Evaluation" table: q1 PASSED/2048, q2 PASSED/438, q3 PASSED/666, q4 FAILED/2048 (greedy, seed 1, temp 0) | must hold after any adapter change |
| KL on logits | optional, if adapter can dump | report, not a gate |
| TP / DSpark Sessions | *not* in the byte-identical gate | separate table; document divergence as DwarfStar does |

### 11.3 Do-no-harm versus single-box q2 Flash

A configuration **fails** the lab if any of these hold:

1. Continuation mismatch on the frozen greedy set for `quality=byte_identical`.
2. Decode t/s at 2k or 64k is < 0.95 × the engine table (18.05 / 13.84) when the model fits and AI-OS-1 was free to choose `single`.
3. AI-OS-1 selected `pp_tcp` for decode of fitting q2 without a compiled Challenge that supersedes `DoNotPPDecode`.
4. A second Session was OOM-killed rather than refused.

Speedups are allowed. Slowdowns of the happy path are not.

### 11.4 Experiments the lab runs first

See §12. Auto-research does not own the do-no-harm gate.

---

## 12. Research program and phased lab plan

### Phase 0. Measure the engine, do not yet "improve" it

Owner: human + RIL. Grade target: C4.

- Reproduce the README Spark q2 table on the lab's two boxes, same GGUF, `ds4-bench`.
- Measure `kvcache_bytes` at 2k, 16k, 64k, 256k. Replace the C2 3.5 GB/256k number.
- Measure CX7 RTT and 16 KB ping-pong over TCP. Replace the 8 ms PP hop analog if the number is different.
- Confirm `--cuda-tensor-parallel` refuses on Spark.
- Export-or-log expert ids for 10k tokens of Promessi Sposi plus 10k tokens of a code corpus. Fill the first affinity graph.

Leave to auto-research: nothing in Phase 0. This is the meter floor.

### Phase 1. OS without a new transport

- Implement Session/Slice/Assembly on top of single-box `ds4` and existing PP flags.
- Compile `DoNotPPDecode` for fitting q2.
- Admit with the budget vector, using measured KV and hop.
- Two Sessions on two boxes: replicas. Check isolation (no OOM, continuation hold).
- PP-prefill + gather + single decode on a 64k+ prompt. Compare TTFT and decode t/s to single-box and to PP-decode (the last is expected to lose).

Leave to auto-research: timed layer cuts (`--debug` balance), prefill chunk, gather threshold.

### Phase 2. Affinity and streaming as a *capacity* device

- GreedyCut-KL on the Phase-0 traces.
- Streaming only for an intentional oversubscribe (q2-q4 or a trimmed pin budget). Confirm the miss-time model.
- Cache colors if two Sessions stream.

Leave to auto-research: window length, pin budget, hysteresis of 4.

### Phase 3. Spark-to-Spark TP as an Experiment, not a default

- Port or wrap Mac-style `--tensor-parallel` over CX7 verbs if the engine grows that path. If it does not, stop and write a Challenge: "TP on Spark is not available; q4 remains PP-capacity."
- Measure hop per layer. Compile TP for q4 only if `predicted_tps` beats PP-decode and quality is accepted as `tp_numeric`.

Leave to auto-research: affinity-refined ownership versus static 50/50 (metric: decode t/s and cut bytes).

### Phase 4. N = 4 if hardware exists

- Replica groups. Pair TP if Phase 3 worked.
- Do not Wide-EP.

Leave to auto-research: pair vs replica for mixed q2/q4.

Pro on Spark clusters is a stretch case after q4 TP is real. A 512 GB Mac Studio, if present, is an isolated Pro node.

---

## 13. Key Decisions

Each Decision lists rejected alternatives and the Claims it rests on. C2 rests are risks.

**D1. AI-OS-1 is an OS above DwarfStar, not a fork and not a kube operator.** Adapter reads/hints only. **Rejects:** vLLM port; from-scratch engine; Kubernetes as the scheduler. **Rests on:** P1–P3 (C4), related-work contrast (C4). **Risk:** expert-id export is C2 (CHANGE_REQUEST).

**D2. Phase-split hybrid placement (inner I1).** q2 decode is `single` on a decode-home. PP is prefill/capacity. After PP prefill, gather if cheaper than remaining HopTax. q4 is TP if a Spark transport exists, else PP-capacity. N is replica groups or TP-pairs. **Rejects:** always PP; always 50/50 TP; N-wide EP; standing DistServe-style PD pools as the default. **Rests on:** DwarfStar PP-decode loss (C4 analog), fit math (C3), hop model (C2 on Spark). **Risk:** Spark TCP hop may be far from 8 ms.

**D3. Last-window affinity (inner I2).** Window 2048. GreedyCut-KL when sharding is required. Do not shard a fitting q2; the graph still drives prefetch, gather target, drift watchdog, and colors. **Rejects:** slow EMA as default; class-conditioned v1 API; static 50/50 as the last word. **Rests on:** synthetic (C3). **Risk:** real Flash routing may be flatter or more peaked than Zipf-40. The cut/load mix λ=0.7 is C1 and must not become an invariant.

**D4. Budget vector + p50 reserve + p95 hard cap (inner I3).** Phase-split *where* the reservation lives. No optimism about KV growth. **Rejects:** scalar peak on all ranks for the whole Session; current-KV-only admit. **Rests on:** toy mix (C3), KV scale C2. **Risk:** gen_p50 table is a guess until the lab logs real agent traces.

**D5. Forum grain is Decision + Experiment (inner I4).** Observations roll up. **Rejects:** per-token posts; a mutable world state. **Rests on:** recoverability model (C3).

**D6. Hash-layer prefetch + compiled hotlist until expert-id export exists.** **Rejects:** waiting to design until the engine changes. **Rests on:** first-party hash routing (C4). **Risk:** same as D1.

**D7. Research plane cannot write Slices.** PolicySnapshot compile is explicit. **Rejects:** "the agent edits the running cluster." **Rests on:** perimeter rule (design invariant).

**D8. Do-no-harm gate is single-box q2 Flash, quality separated from speed.** **Rejects:** a blended "intelligence per watt" score. **Rests on:** DwarfStar fixtures (C4).

**D9. Mac Studio / Pro / mxfp4 are isolated stretch cases.** **Rejects:** designing the Spark OS around a 512 GB node that the lab may not have.

**D10. Unified memory headroom is 12 GB OS + 4 GB scratch in v1 budgets.** **Rejects:** budgeting to 128.0. **Rests on:** C2 taste plus the observation that CPU agents exist. **Risk:** too tight or too loose; RIL will replace it.

---

## 14. Open Questions

**Q1. Spark-to-Spark TP transport. (C2)** Options: (a) wait for DwarfStar to grow Mac-style TP on CUDA-Spark; (b) AI-OS-1-side RDMA helper that is still not a kernel rewrite; (c) declare TP out of lab scope and run q4 as PP-capacity only. Default until answered: (c) with a live Challenge.

**Q2. True KV bytes versus the 3.5 GB/256k community number. (C2)** Options: (a) Phase-0 `kvcache_bytes` replaces it (required); (b) keep C2 as a prior. There is no real option (b) for admit.

**Q3. Expert-id side channel. (C2)** Options: (a) upstream patch in ds4; (b) parse existing debug; (c) live with hash layers + hotlist. Default: (c) then (a).

**Q4. SLO number. (C2)** Options: (a) 0.95 × engine table; (b) 1.00 × (strict); (c) absolute 12 t/s. Default: (a).

**Q5. Two QSFP ports versus 200 Gbps shared. (C2)** LMSYS describes two QSFP driven by one CX7 "up to 200 Gbps." A 4-box ring may be 100 Gbps per link. Options: (a) measure; (b) assume 25 GB/s to one peer only. Default: (b) until Phase 4.

**Q6. Session priority. (C1)** Options: (a) one priority bit (foreground/background); (b) none, refuse instead of rank. Default: (b) in v1, to avoid a fake multi-tenant policy.

**Q7. Whether fast EMA (α=0.3) should replace last-window after real traces. (C3 synthetic only)** Options: (a) keep last-window; (b) switch if Phase-0 traces prefer EMA at C4. Default: (a) until (b).

---

## 15. Appendix: research ledger, workitems, writing-process hypotheses

W11 formats. Other workitems appended named entries. CHANGE_REQUESTs live here, they do not silently edit frozen interfaces.

### 15.1 Workitems

See `workitems.json` next to this paper. Exclusive heading ownership. Frozen interfaces: `forum.post.v0`, `confidence.rubric.v0`, `affinity.graph.v0`, `budget.vector.v0`, `adapter.dwarfstar.v0`.

### 15.2 CHANGE_REQUEST log

| Id | Wants | Instead of silent edit |
|---|---|---|
| CR-1 | DwarfStar export of per-token expert ids and per-layer kind on CUDA-Spark | Adapter will not invent a kernel probe |
| CR-2 | Replace `kv_bytes` prior after Phase-0 | Budget field stays; the constant 3.5/256k is a prior, not a schema change |
| CR-3 | Spark TP transport, if engine grows it | Assembly kind `tp_rdma` already exists as a hole |
| CR-4 | `ForumPost.relations[]` plus `EvidenceBody.verb` after critic D-005 | `forum.post.v0` grows to `v0.1`; consult still uses the same Topics |

### 15.3 Inner-loop ledger

**L1 Placement family.** Space (pruned by bandwidth, not 4×N Cartesian): `single_q2`, `pp2_q2`, `tp_q2`, `hot32_stream`, `pp_prefill_then_gather`, `tp_q4`. Metric: predicted decode t/s and peak WS on 2× Spark, then N=4. Assumptions: active weights 8.31 GB/token; KV 3.5 GB/256k; NVMe 3.5 GB/s; PP hop swept; TP hop = per-layer. **Keep:** phase-split hybrid (D2). **Discard:** PP-decode of fitting q2 (never wins if hop ≥ 0 and work is not reduced); streaming as q2 default (5% miss → ~12 t/s from 18); N-wide PP-decode. **TP q2** kept only as an RDMA Experiment. Target grade C3.

**L2 Affinity update.** Space: windowed1, windowed2, EMA α∈{0.3,0.7}, class-conditioned. Synthetic: Zipf s=1.15 over 40 experts, top-6 without replacement, 15% class noise, regimes 8/6/6 windows. Metric: next-window hit at k=48. **Keep:** last-window. **Discard:** slow EMA; class-conditioned as v1 (lost on this draw, needs a ratified TokenClass). Target grade C3.

**L3 Admit.** Space: peak, p95, phase, phase+p50-floor+p95-cap. Mix: 40% chat 8k/512, 30% agent 32k/4k, 20% think 64k/16k, 10% long 256k/4k, 32 live cap, 1- and 2-node. Metric: refuse-but-would-fit vs OOM. **Keep:** phase-split vector + p50 floor + p95 cap (D4). **Discard:** current-KV-only (OOM 28–39). Note: on this mix the keeper does not admit more than peak; its value is *where* the reservation sits across phase rehome. Target grade C3.

**L4 Forum grain.** Space: post-per-event (5000), per-experiment (40), per-Decision (12). Metric: posts a fresh agent must scan to recover DoNotPPDecode. **Keep:** Decision+Experiment. **Discard:** per-event as consult default. Target grade C3.

### 15.4 Hypotheses considered while writing

| Id | Statement | Grade | Fate |
|---|---|---|---|
| H-place-1 | PP-decode of a fitting q2 is strictly slower than single-box after hop accounting | C3 | Kept; compiled as DoNotPPDecode (C2 on Spark until Phase 0) |
| H-place-2 | TP q2 over TCP loses; TP q2 over RDMA can win ~1.3× if hops hide | C3 model | Experiment, not default |
| H-place-3 | Standing PD disagg is right for N=2 | C2 | Rejected; phase-home + gather instead |
| H-place-4 | Wide-EP on CX7 is a good decode move | C2 | Rejected; wrong fabric |
| H-place-5 | 50/50 by expert id is enough | C2 | Incomplete; GreedyCut-KL when sharding |
| H-aff-1 | Last-window predicts next-window HotSet better than slow EMA under class switch | C3 | Kept |
| H-aff-2 | High RouterEntropy means "do not bother pinning" | C2 | Plausible; not a v1 policy |
| H-aff-3 | TokenClass graphs should be in the admit API | C1 | Rejected for v1; extension term |
| H-adm-1 | Optimistic current-KV admit will OOM think Sessions | C3 | Kept |
| H-adm-2 | Two 1M DSpark Sessions fit on one Spark | C3 | False under the C2 KV prior |
| H-os-1 | Session/Slice/Assembly is a sufficient process model | C2 | Kept as design, not invariant |
| H-os-2 | Kubernetes gang scheduling can be the OS | C4 analog | Rejected |
| H-fab-1 | Per-event forum posts still allow one-query recovery | C3 | False |
| H-fab-2 | Ralph and auto-research need different schemas | C1 | Rejected |
| H-eng-1 | We can infer expert ids from timings alone | C1 | Not used |
| H-eng-2 | `--dist-activation-bits 16` will save decode | C4 analog (README: did not help) | Not a policy |
| H-kv-1 | 256k KV is ~3.5 GB | C2 | Prior only; Phase 0 must replace |
| H-nvme-1 | Spark NVMe is 3.5 GB/s sequential | C2 | Prior only |
| H-hop-1 | PP software hop on Spark CX7 ≈ 8 ms | C2 | Analog; Phase 0 must replace |
| H-qual-1 | TP reduction order is byte-identical | C4 (README: it is not) | Quality classes exist |

### 15.5 Writing-process dead ends (do not rerun)

- Treating PP as a decode accelerator because prefill scales. Contradicted by DwarfStar's own table.
- Designing for GB200 NVL72 Wide-EP and then "scaling down." Wrong first-order constraint.
- A shared mutable "world state" for agents. Violates the forum invariant.
- Cartesian sweep of window × α × pin-GB × cut-λ. Pruned.
- Assuming inter-box NVLink. There is none.
- Budgeting FLOPs. The box is not FLOP-bound on decode.
- Calling CUDA TP a Spark cluster feature. The README forbids it.

### 15.6 Simulation constants (so they can be challenged)

```
HIDDEN=4096; LAYERS=43; ROUTED=256; TOPK=6; INTER=2048
PARAMS_EXPERT=3*4096*2048 = 25165824
BPW_GATEUP=2.06; BPW_DOWN=2.56          # ggml nominal, C2 as exact
BYTES_EXPERT_Q2=7.004e6
ACTIVE_EXPERT_GB=1.807
ACTIVE_NONEEXPERT_GB=6.507              # 13B-6.45B at 8-bit
ACTIVE_GB=8.314
ROOFLINE=273/8.314=32.83 t/s
UTIL_2K=18.05*8.314/273=0.55
Q2_GiB=80.8; Q4_GiB=153.3; DSPARK_GiB=5.6
HEADROOM=12+4 GB
KV_PRIOR=3.5/256000 GB/token
SSD_PRIOR=3.5 GB/s
```

If a Challenge updates a constant, revise the grade on every Decision that consumed it. Do not silently overwrite.

---

## 16. Glossary

| Term | Meaning |
|---|---|
| Assembly | Typed set of Slices plus a transport that can complete one phase |
| CacheColor | Isolation tag on expert-cache slots |
| CSA / HCA / SWA | Flash hybrid attention kinds; KV is not one page size |
| CX7 | ConnectX-7 inter-box NIC, 200 Gbps class. Not NVLink-C2C |
| DecodeHome | Node reserved for a Session's decode Assembly |
| DSpark | Official Flash draft model, opt-in, not byte-identical |
| Forum | Append-only knowledge graph + pub/sub. Not runtime state |
| GreedyCut-KL | Placement algorithm, §7.3 |
| HopTax | Extra time per token from inter-box sequencing |
| HotSet | Last-window top-k experts |
| AI-OS-1 | This OS. Drafting name was Keel |
| Loop / LoopInstance / Agent | Strategy, one run, one actor. Not synonyms |
| PolicySnapshot | Compiled ratified Decisions for the inference plane |
| PP | DwarfStar layer-sliced pipeline parallelism |
| Session | Isolation unit: one conversation, one KV quota |
| Slice | Placement unit: layers and experts on one node |
| TP | DwarfStar 50/50 routed-expert tensor parallelism |
| Unified memory | The single 128 GB LPDDR5x the CPU and GPU share |

---

*End of paper. Interfaces frozen as of this draft: `forum.post.v0`, `confidence.rubric.v0`, `affinity.graph.v0`, `budget.vector.v0`, `adapter.dwarfstar.v0`.*
