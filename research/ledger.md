# Research ledger

W11 owns this file. Other workitems append named entries. CHANGE_REQUESTs live here. They do not silently edit frozen interfaces.

The paper appendix (§15) is the narrative form of this ledger. Keep them aligned.

## CHANGE_REQUEST log

| Id | Wants | Instead of silent edit |
|---|---|---|
| CR-1 | DwarfStar export of per-token expert ids and per-layer kind on CUDA-Spark | Adapter will not invent a kernel probe |
| CR-2 | Replace `kv_bytes` prior after Phase-0 | Budget field stays; the constant 3.5/256k is a prior, not a schema change |
| CR-3 | Spark TP transport, if the engine grows it | Assembly kind `tp_rdma` already exists as a hole |
| CR-4 | `ForumPost.relations[]` plus `EvidenceBody.verb` after critic D-005 | `forum.post.v0` grows to `v0.1` |

## Inner-loop keepers

See `research/inner-loops/results.json` and `PAPER.md` §15.3.

| Id | Keeper | Target grade |
|---|---|---|
| L1 | Phase-split hybrid placement (Decision D2) | C3 |
| L2 | Last-window affinity (Decision D3) | C3 |
| L3 | Phase-split budget + p50 floor + p95 cap (Decision D4) | C3 |
| L4 | Forum grain = Decision + Experiment (Decision D5) | C3 |

## Dead ends (do not rerun)

- Treating PP as a decode accelerator because prefill scales.
- Designing for GB200 NVL72 Wide-EP and then scaling down.
- A shared mutable world state for agents.
- Cartesian sweep of window × α × pin-GB × cut-λ.
- Assuming inter-box NVLink.
- Budgeting FLOPs on a memory-bandwidth-bound decode.
- Calling CUDA TP a Spark cluster feature.

## Public-repo note (2026-08-14)

Project name is **AI-OS-1**. Drafting name was Keel. The paper was rebranded in place. No technical Decision changed.
