# ADR-0027: Secrets and environment

**Status:** Proposed (not confirmed by the owner)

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
