# ADR-0020: In-VM reverse proxy

**Status:** Proposed (not confirmed by the owner)

**Needed:** during Phase 1, before multi-component apps are built. **PRD:** §7.1.

## Proposal in the PRD
Every Source Deploy VM runs `nook-init`, which starts the app's processes and includes a small
reverse proxy. The platform router checks auth and forwards every request to the VM's single port.
The proxy inside the VM routes by path, using the `routes` in the app spec: static files come from
disk, and other paths go to the matching process. A frontend + backend app then has one wake-up,
one URL and one auth check.

## Alternatives
- Route by path at the platform router. The router would have to know each app's internals, and
  the parts of an app could wake separately.
- Require one process that serves everything. This is the Container Deploy rule (PRD §7.2).

## Open points
- The routing rules: prefix stripping and single-page-app fallback (ADR-0021).
- Whether the proxy is written as part of `nook-init` or an existing proxy is bundled.
- Whether Container Deploy VMs run it too (ADR-0033).
