# ADR-0017: Data model

**Status:** Proposed (not confirmed by the owner)

**Needed:** before Phase 1 starts (minimum model) and before Phase 2 starts (full model).
**PRD:** §15 #4, §8.4.

## Proposal in the PRD
Core entities: `User`, `Org` (by SSO domain), `Team`, `App`, `Deployment`, `Runtime/Machine`,
`DataStore`, `Secret`, `Permission`, `Membership`.

## Minimum for Phase 1
`User`, `App` and `Version`. A user owns apps, and each deploy adds a version with its image
digest, spec hash and status, as [01-components.md](../../01-components.md) describes for the
metadata database.

## Open points
- `Deployment` in §8.4 and "version" in §7.3.1 appear to be the same thing. One name is needed.
- Whether `Org` and `Team` are both needed, and how they relate.
- Which entities Phase 2 adds for sharing: `Org`, `Membership`, `Permission` (ADR-0030).
