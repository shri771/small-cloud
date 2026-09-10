# ADR-0026: Updates, versions and rollback

**Status:** Proposed (not confirmed by the owner). The details under "Open points" are Open.

**Needed:** during Phase 1, before updates are built. **PRD:** §15 #10, §7.3.1, §10.4.

## Proposal in the PRD
- Deploying again from the same project updates the same app. The URL, permissions, secrets and
  data are kept.
- Every deploy creates a new immutable, numbered version.
- Nook boots the new version and runs a health check before the router switches traffic. If the
  build or the check fails, the old version keeps serving.
- `nook rollback` returns to an earlier version. Data is not rolled back.
- Changing secrets or env vars restarts the app on the same version without a rebuild.

## Open points
- How many versions are kept for rollback.
- How a folder is bound to an app: a local `.nook` file or a field in the app spec (ADR-0011).
- The health-check definition (ADR-0011).
- Whether schema migrations get any platform support after v1.
- How the cutover works with app data, since two versions run at the same time (ADR-0025).
