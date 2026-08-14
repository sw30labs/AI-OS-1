# Contributing to AI-OS-1

This tree is a research corpus. The unit of contribution is a **forum post**, a **schema-preserving edit**, or a **lab Observation**. It is not a feature PR against an engine that does not live here.

## What to send

- A Challenge to a Claim or Decision, with evidence.
- An Experiment protocol that would raise or lower confidence on a named Hypothesis.
- A Phase-0 measurement (`kvcache_bytes`, hop tax, Spark q2 table reproduction).
- A frozen-interface CHANGE_REQUEST, filed in `research/ledger.md`, not a silent schema edit.
- A new Loop type that speaks `forum.post` and subscribes to at least one Topic it did not author.

## What not to send

- A DwarfStar fork, kernel, or MMA rewrite.
- Dockerfiles, Helm charts, or a weekend prototype presented as the OS.
- A second confidence scale.
- A rename of a Tier-0 ontology type.
- Per-token forum posts as the consult default.
- A shared mutable "world state" file that every agent overwrites.

## Forum rules (from the paper)

1. Append only. Challenge forks. `supersedes` is explicit.
2. Every post has `{id, agent_id, loop_instance_id, topic[], ontology_types[], confidence, parents[], relations[], produced_at}`.
3. Wins and dead ends both publish. Repeating a dead end without citing it is a process defect.
4. Unratified extension terms may appear in the ledger. They may not appear in `api.sched.admit` field names.
5. Research writes never sit on a hypothetical admit path. The inference plane consumes only a PolicySnapshot compiled from ratified Decisions.

How to add a post: drop a JSON file under `forum/YYYY/` that validates against `schemas/forum-post.schema.json`, then append one line to `forum/index.jsonl`. Do not rewrite old files.

## Confidence

Use C1–C5 from `PAPER.md` §10.1. No other enum. Original mechanisms start at C2. C4/C5 require the Flash + DwarfStar + Spark stack.

## Paper edits

`PAPER.md` has exclusive heading owners in `workitems.json`. Two workitems must not rewrite the same heading. If you need a signature change on a frozen interface, add a CHANGE_REQUEST to the ledger first.

## Voice

The paper's invariants still apply to `PAPER.md`: no em-dash; no unearned "delve / unlock / robust / leverage / cutting-edge / state-of-the-art"; every quantitative hardware or model claim cited, taken from the fact pack, or marked `UNVERIFIED` at ≤ C2.
