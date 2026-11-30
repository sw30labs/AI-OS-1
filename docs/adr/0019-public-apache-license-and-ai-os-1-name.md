# ADR 0019: The project is public under Apache-2.0 and named AI-OS-1 (drafting name Keel)

## Status

Accepted, retrospective, inferred 2026-11-30.

## Context

The paper was drafted as Keel. The first public commit (2026-08-14) is Apache-2.0 with NOTICE and CITATION.cff. The Porter note concludes there is little software profit in the cell and treats AI-OS-1 as a research control plane.

## Decision

Publish the corpus as AI-OS-1 under Apache-2.0 (copyright sw30labs), keep `keel-model-aware-inference-os.md` as a redirect stub, and rebrand in place with no technical Decision changed (ledger note dated 2026-08-14). The vendored diagram skill stays MIT (Cathryn Lavery). Billing and multi-tenant SaaS are non-goals.

## Consequences

### Positive

- Anyone can read, cite (CITATION.cff) and implement the adapter.
- Matches the Porter note's value-capture reading (research credit and Assembly-decision control, not revenue).

### Negative

- No moat by design (no lock-in, Apache-2.0); Porter note says this is correct research ethics and a poor SaaS moat.
- Old critic artifacts still say Keel.

## Alternatives considered

- Keep the Keel name.
- A commercial license or billing layer: non-goal.

## Evidence

- LICENSE, NOTICE, CITATION.cff, README.md (Status, License)
- keel-model-aware-inference-os.md
- research/ledger.md (Public-repo note)
- research/porter-five-forces.md (sections 7, 10)
- THIRD_PARTY_LICENSES.md
- commit e63d0c7, e8e54df
