# Porter five forces: AI-OS-1

**Date.** 2026-08-14
**Object.** The industry cell that AI-OS-1 actually enters, not "AI" and not "LLM serving."
**Method.** Porter (1979): threat of entry, supplier power, buyer power, substitutes, rivalry. Complements added as a sixth force (Brandenburger and Nalebuff). Intensities are Low / Moderate / High / Very high. Quantitative hardware and engine numbers follow `PAPER.md` (C4 where cited there). Market color from public 2026 reporting is marked.

This is a strategy note. It is not a product plan and not a claim that AI-OS-1 is a business.

---

## 0. Arena

**Industry cell.** Software that *schedules, admits, and places* sparse-MoE inference across a small coherent cluster (N ≥ 2) of memory-bandwidth-bound personal supercomputers, while remaining model-aware (phase, layer kind, expert ids, KV typed by attention).

**First lab.** DeepSeek V4 Flash on NVIDIA DGX Spark, engine = DwarfStar.

**What this is not.**

| Common mis-arena | Why it is the wrong unit |
|---|---|
| Cloud token APIs | Different buyer, different SLO, different cost base |
| GB200 NVL72 / Dynamo / Wide-EP | Different fabric (NVLink domain vs CX7), different first-order constraint |
| "Local LLM apps" (Ollama, LM Studio) | Interface layer. AI-OS-1 is not a chat wrapper |
| Single-box engines | Complements and substitutes, not the same job |

**Four-layer stack that buyers already use** (model / hardware / engine / interface). AI-OS-1 sits *between* engine and interface, and only on N-box jobs. If the job fits one box, the OS is optional. That fact dominates every force below.

**Installed-base tax.** A two-Spark lab is about $9.4k at 2026 street prices after a memory-shortage surcharge (Spark listed near $4,699 vs $3,999 launch). The buyer has already paid NVIDIA before they meet this software.

---

## Summary

| Force | Intensity | One-line |
|---|---|---|
| 1. Threat of new entrants | **Moderate** (High for wrappers, Low for a real OS) | A Helm chart is a weekend. A model-aware admit path is not. |
| 2. Supplier power | **Very high** | NVIDIA, DRAM, DeepSeek, and DwarfStar can each zero the lab. |
| 3. Buyer power | **High** | The buyer can stay on single-box q2 and be right. |
| 4. Substitutes | **Very high** | Single-box DwarfStar and cloud Flash are good enough for most sessions. |
| 5. Rivalry | **Moderate** | Empty in the exact cell. Crowded in attention and in engines. |
| 6. Complements (extra) | **High leverage, fragile** | Flash + DwarfStar + Spark. Lose any one and the cell collapses. |

**Industry attractiveness for a standalone software business: poor.** Attractiveness as a *research and control-plane* position on top of a scarce hardware complement: defensible if, and only if, the OS stays strictly model-aware and refuses to become a generic orchestrator.

---

## 1. Threat of new entrants — Moderate

### What "entry" means here

Two different products can claim the same GitHub tag.

- **Wrapper entry:** start coordinator + worker, set `--layers`, call it a cluster. DwarfStar already documents this. Kubernetes can gang-schedule it.
- **OS entry:** predictive budget, affinity graph, phase-home, refuse, do-not-PP-decode. That is AI-OS-1's cell.

Wrapper entry is easy. OS entry is not. Porter's force is the average of both, weighted by what buyers will accept. Most Spark owners will accept a wrapper.

### Drivers that raise the threat

- **Agentic coding lowered the skill barrier.** DwarfStar itself was built with heavy model assistance. A competent operator can ask an agent for a two-box script tonight.
- **No scale economy.** N = 2–8. There is no 10,000-GPU learning curve that a newcomer cannot buy.
- **No regulation, no patents in play, Apache-2.0 corpus.** Anyone can read the paper and implement the adapter.
- **Distribution is GitHub.** Zero slotting fees.
- **NVIDIA and community recipes occupy the "how do I run this" search.** Forum threads already point at Ollama, vLLM, llama-swap, LiteLLM, and sparkrun-class launchers. A new name is one more README.

### Drivers that lower the threat

- **Model-awareness is a knowledge barrier, not a capital barrier.** CSA/HCA KV is not PagedAttention. Expert-id export is not a kube metric. Most wrapper authors will not build this.
- **Do-no-harm gate is a reputation trap.** If a newcomer PP-decodes a fitting q2 and is slower than single-box, the Spark forum will notice. That is a real filter.
- **Engine coupling.** You must hook DwarfStar (or rebuild the engine). That is a narrow, moving API.

### Strategic reading

Treat wrapper entry as inevitable and ignore it. Do not compete on "starts two processes." Compete on *refusing the wrong Assembly*. The paper's `DoNotPPDecode` is a barrier only if it is measured on Spark at C4. Until then, a newcomer with a pretty dashboard looks equivalent.

**Implication.** Publish Phase-0 numbers before features. The moat is a measured hop tax and a measured miss-time model, not a repo layout.

---

## 2. Supplier power — Very high

Four suppliers can independently end the cell. None of them need AI-OS-1.

### 2.1 NVIDIA (hardware + CUDA + cluster story)

- Spark is a single-source appliance: GB10, 128 GB LPDDR5x, CX7, DGX OS, `sm_121`.
- Street price moved from $3,999 to about $4,699 on a memory-shortage surcharge. NVIDIA sets the installed-base size.
- NVIDIA already sells the *pairing* story (two Sparks, models up to 405B) and the *datacenter* orchestration story (Dynamo). If they ship a Spark-native cluster recipe that is "good enough," the OS cell is absorbed as a feature of DGX OS or NIM.
- Inter-box TP on Spark is not a DwarfStar CUDA path today. That hole is NVIDIA's interconnect + engine work, not an OS flag.

Power: **Very high.** Switching the lab off NVIDIA means leaving the first substrate.

### 2.2 DRAM / LPDDR5x

- 2026 shortage is first-order: Apple withdrew high-memory Mac Studio SKUs; Spark and other 128 GB boxes repriced.
- AI-OS-1's buyer is defined by *having two 128 GB unified-memory boxes*. DRAM supply sets how many such buyers exist.
- Shortage also *helps* the thesis: when RAM is scarce, placement, admit, and refuse matter more. That is a complement, not a reason to celebrate supplier power.

Power: **High**, and cyclical.

### 2.3 DeepSeek (weights + architecture)

- Flash is MIT-licensed, 284B/13B, CSA/HCA, official FP4/FP8 mix. The OS is specialized to this family.
- A new attention or expert table (or a stop to Flash-class open weights) forces a redesign of KV typing and affinity.
- Official APIs are a substitute (see §4). DeepSeek can make local less necessary by cutting API price or raising quality of the hosted path.

Power: **High.**

### 2.4 DwarfStar (engine)

- AI-OS-1's stated non-goal is "do not replace kernels." The adapter *reads* layer maps, hop telemetry, KV bytes, and (C2) expert ids.
- Expert-id export is CHANGE_REQUEST CR-1. Until it lands, affinity is hash-layers + hotlist. The engine author holds that gate.
- Distributed protocol is trusted-network, not release-stable, same-commit. The OS inherits that trust model.
- If antirez pivots, stalls, or becomes a general GGUF runner, the specialization that makes Flash-on-Spark work may move.

Power: **Very high.** This is the single most concentrated software supplier.

### Combined

Supplier power is the worst force in the map. A healthy response is *modularity at the adapter* (one engine interface) without pretending the first lab is engine-agnostic. Multi-engine dreams (vLLM + SGLang + ds4) are a different product and a concession to NVIDIA's Dynamo layer.

---

## 3. Buyer power — High

### Who buys

Not a CIO. A person or a three-person lab that already owns Sparks or is about to. They read READMEs. They benchmark `ds4-bench`. They will compare against the single-box table in DwarfStar (825.76 / 18.05 t/s at 2k, 13.84 t/s gen at 64k).

### Why they are strong

- **A viable outside option is the engine itself.** Flash q2 is 80.8 GiB. It fits one 128 GB box. The paper's own do-no-harm gate says a two-box OS must not lose to that baseline. The buyer can say no by doing nothing.
- **Price sensitivity is on hardware, not software.** Software is free (Apache-2.0). Buyers "pay" in decode t/s, TTFT, and operational complexity. They will drop anything that adds hop tax.
- **No lock-in by design.** Sessions, Slices, and forum files are portable. That is correct research ethics and a terrible SaaS moat.
- **Sophistication.** These buyers will detect a PP-decode that is 19% slower. DwarfStar already published that analog on Mac TB5.
- **Concentration.** The global set of dual-Spark Flash operators is small. Each one is a reference account. One public "this made me slower" thread is a market event.

### Why they are not all-powerful

- They cannot change 273 GB/s or 200 Gbps. If they want q4 resident (153.3 GiB) or Pro, they *need* a placement story. Buyer power falls as soon as the working set does not fit.
- Long-context think sessions (1M, DSpark) push the box into the OS's admit problem. Capacity pain is the only time the buyer needs this software.

### Strategic reading

Sell (in the rhetorical sense) to the **q4 / long-context / multi-session** buyer, not to the happy-path q2 decoder. The happy-path buyer should be told to stay single-box. That honesty is also a force reducer: it stops the OS from being evaluated on a job it should refuse.

---

## 4. Threat of substitutes — Very high

Substitutes do the *job* (get Flash-class tokens on a desk) without an inference OS.

| Substitute | Job it covers | When it wins |
|---|---|---|
| Single-box DwarfStar q2 | Default decode | Always, if the working set fits |
| DwarfStar PP as documented | Capacity, long prefill | Model does not fit; buyer accepts decode tax |
| DwarfStar Mac TP | Latency + capacity on TB5/RDMA | Buyer owns Macs, not Sparks |
| vLLM / SGLang / TensorRT-LLM on Spark | General serving, concurrency | Multi-user, prefix-heavy, not Flash-q2-specialized |
| Ollama / LM Studio | Ease | Exploration, small models |
| llama.cpp | Broad GGUF | Model families AI-OS-1 will not take |
| NVIDIA NIM / containers | Official path | Buyers who want NVIDIA support |
| Cloud Flash / Pro APIs | Quality without hardware | No air-gap, price acceptable |
| Smaller dense or smaller MoE on a 5090 | Speed | Buyer does not need 284B/13B |
| EXO-style hybrid (Spark prefill, Mac decode) | Bandwidth mix | Heterogeneous desk |
| "Don't cluster" | Operational simplicity | Almost always, until OOM |

The **primary substitute is single-box DwarfStar.** It is not a distant cousin. It is the control in the paper. Any OS that cannot beat it on a fitting model is a substitute for itself.

Cloud is the other structural substitute. Local only wins on privacy, air-gap, marginal token cost at high volume, or latency to a nearby box. Those are real, and they are a minority of token demand.

**Implication.** AI-OS-1 should not try to substitute for Ollama. It should make the *residual* jobs (q4, 1M, two concurrent thinks, measured PP-prefill + gather) strictly better than the table above. Everything else is a no-bid.

---

## 5. Rivalry — Moderate

### Direct rivals (same cell)

Almost none. There is no second "model-aware OS for Spark-class MoE" with a published affinity graph and a predictive budget vector. That emptiness is not a moat. It is a missing market.

### Adjacent rivals (steal the meeting)

These fight for the same operator's next weekend:

- **Engine war:** Ollama vs vLLM vs DwarfStar vs SGLang vs TensorRT-LLM, already benchmarked on Spark. Exxact and NVIDIA-forum writeups treat DS4 as the 284B specialist and the others as generalists.
- **Orchestrator war:** Dynamo (disagg, Wide-EP, k8s), llm-d (Gateway API + vLLM), llama-swap / LiteLLM / sparkrun-class launchers. Dynamo is explicit: if you run one model on one GPU, you do not need it. AI-OS-1 should be equally explicit in the other direction.
- **NVIDIA's pairing narrative.** "Connect two Sparks, run 405B" is a substitute *story* that does not mention decode tax. It will keep being the default slide.

Rivalry *inside* the engine layer is intense. Rivalry *inside* the OS cell is quiet. Attention rivalry is high: every Spark owner is already installing something.

### Exit barriers

Near zero for AI-OS-1 (research repo). High for NVIDIA (they must keep Spark software looking complete). So NVIDIA can afford to overserve the cell with a mediocre recipe. A research project cannot afford a feature race.

### Strategic reading

Do not enter a throughput bake-off against vLLM on ShareGPT. Publish the one comparison that the cell owns: **fitting q2, PP-decode vs single vs phase-home gather**, plus q4 TP-if-it-exists. Lose or win on that axis only.

---

## 6. Complements (sixth force)

The cell exists only as a *bundle*:

```text
Flash (or equal sparse MoE)
    × DwarfStar (or equal asymmetric-quant engine)
    × 128 GB-class unified-memory boxes
    × a link that can move 16 KB cheaply or KV occasionally
    × a reason not to use the API
```

Complements are strong and **fragile**.

- Flash quality rising (0731-class post-training) *increases* demand for local Flash, which increases demand for a Spark OS.
- DSpark (5.6 GiB draft) increases decode speed and tightens memory, which increases admit value.
- DRAM shortage increases the value of placement and refuse, and shrinks the buyer set.
- CX7 RDMA becoming a first-class DwarfStar Spark path would raise the value of TP Assemblies and lower the value of "just PP."

**Hold-up risk.** Any complementor can internalize the OS. NVIDIA can. Antirez can (he named distributed inference as a next focus). DeepSeek can publish a serving reference that ignores Spark.

The stable posture is to remain the *thin, model-aware control plane* that those complementors would rather not maintain. If DwarfStar grows Spark TP, AI-OS-1 should consume it, not reinvent it. That is already Decision D1.

---

## 7. Profit and "who captures value"

There is little software profit in this cell. Value accrues to:

1. **NVIDIA** (box + interconnect + CUDA tax)
2. **DRAM vendors** (the 128 GB that makes Flash local possible)
3. **DeepSeek** (model rents, if any, sit in the API; weights are MIT)
4. **The operator** (tokens not bought from a cloud, privacy)
5. **Engine authors** (status, not cash)

AI-OS-1, as designed, captures **none of that as revenue.** It can capture **control of the Assembly decision** and **research credit**. That is a consistent objective for a public corpus. It is a bad objective if someone later tries to bolt on billing (already a non-goal).

If a commercial fork appears, the only price the cell can bear is support and measured lab time, not a license on the scheduler. Buyer power and substitutes cap willingness to pay at roughly "a consulting day."

---

## 8. What would flip a force

| Event | Force that moves | Direction |
|---|---|---|
| Phase-0 measures Spark PP hop at ≪ 8 ms and PP-decode *wins* | Substitutes, thesis | Cell may be unnecessary |
| DwarfStar exports expert ids and Spark TP/RDMA | Supplier (engine), complements | OS becomes more valuable |
| NVIDIA ships a Spark Dynamo-lite that PP-decodes by default | Entry, rivalry | Race to publish the counter-benchmark |
| Flash successor does not fit q2 in 128 GB | Buyer, substitutes | OS demand jumps |
| DRAM shortage eases and 256–512 GB desks return | Buyer, substitutes | Single-box wins more jobs |
| Official Flash API becomes "too cheap to meter" | Substitutes | Local cluster is air-gap only |
| Antirez implements the OS ideas inside ds4 | Supplier, rivalry | Fork or merge; do not race the engine |

---

## 9. Position that survives this map

Porter's advice in an ugly industry is not "do not play." It is "play a structurally different game."

AI-OS-1's survivable game:

1. **Narrow the job.** q4, long context, multi-session isolation, measured prefill-then-gather. No-bid the rest.
2. **Stay above the engine.** Adapter, not kernels. If DwarfStar absorbs a feature, delete it from the OS.
3. **Publish meters, not dashboards.** Hop tax, miss-time, admit-refuse reasons. Those are the switching costs the cell can honestly create.
4. **Do not become kube-for-Sparks.** That cell has NVIDIA, Ray, and a thousand wrappers. It has no margin and no thesis.
5. **Treat suppliers as complementors to be documented**, not as partners to be waited on. CR-1 (expert ids) and Spark TP are options, not blockers for q2 single-box policy.

---

## 10. Verdict

The cell is **unattractive as a software market** and **coherent as a research control plane** on a hardware complement that is scarce, bandwidth-bound, and poorly served by datacenter recipes.

The five-forces picture in one sentence: *suppliers and substitutes are so strong that the only durable move is to be the thin policy that tells a two-box lab when not to use the second box.*

That is already the thesis of `PAPER.md`. This note says the same thing in industrial-organization language.
