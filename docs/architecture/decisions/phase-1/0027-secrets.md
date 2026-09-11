# ADR-0027: Secrets and environment

**Status:** Default for Phase 1 (the simplest option was taken; not reviewed by the owner).

**Needed:** during Phase 1, before secrets are built. **PRD:** §15 #5, §7.7.

## Proposal in the PRD
A simple per-app secrets UI and a CLI command (`nook secrets set KEY=...`). Secrets are injected
as environment variables at runtime. A change restarts the app on the same version (§7.3.1).

## Open points
- Whether secrets are in v1 at all. §15 #5 asks for confirmation.
- Phase 1 has no dashboard, so only the CLI part can be built there. The UI would follow in
  Phase 2.
- Where secrets are stored and how they are encrypted.
- Secrets needed at build time, for example a token for a private package registry, are not
  covered.
- A secret change has to invalidate the app's snapshot (ADR-0032).

## Default (the simplest option; the owner can change it)
Secrets are in Phase 1, set from the CLI with `nook secrets set KEY=...` and injected as
environment variables. A change restarts the app. There are no build-time secrets in Phase 1, and
the UI follows with the dashboard in Phase 2.

Why: most tools call an outside API and need a key, and the CLI is the only surface Phase 1 has.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #5](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [PRD §7.7, Secrets and environment](../../../PRD.md) | One line: per-app secrets set from a UI or with `nook secrets set KEY=...`, injected as environment variables at runtime. |
| [PRD §7.3.1, Updating a deployed app](../../../PRD.md) | The proposed update flow. Its last point says a change to secrets or env vars restarts the app on the same version without a rebuild. |
| [ADR-0032: Snapshots and scale-to-zero](../phase-2/0032-snapshots-and-scale-to-zero.md) | The scale-to-zero sketch and its open points: where snapshots are stored, what makes one invalid, and whether the first version skips snapshots and cold-boots. |
