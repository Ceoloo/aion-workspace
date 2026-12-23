# aion-workspace — sovereign platform integration

Status: Proposed; documentation only.

README is title-only; proposed role is workspace boundary/contract and shared experience assets, not a competing operator console. Preserve existing operator UI ownership until an ADR chooses whether this repo becomes a shell, shared package, or consolidation target. No code migration yet. All command submission and approval through authenticated BFF to Runtime; no browser DB/provider credentials. Represent offline fixture separately from live state.

Acceptance: inventory existing consumers, ratify ownership, prove navigation and identity binding, denied actions, stale status handling, no duplicate canonical state.

## Shared constraints
Proposal only, dependent on [master consolidation PR](https://github.com/Ceoloo/aion-docs/pull/116) and accepted ADR-002/003/016. Runtime is sole governed command ingress; Core owns authorization; Data owns canonical records. Server-derived tenant/actor, scoped permissions, explicit approval for governed side effects, stable correlation, reconciliation on ambiguous completion. Protected data never goes to public inference; external integrations default disabled for protected workloads. No credentials, private implementation details or customer data in public docs. No production activation authorized. Existing revenue proof remains independent. Tests below are required, not passed.
