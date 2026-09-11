# ADR-0020: In-VM reverse proxy

**Status:** Default for Phase 1 (the simplest option was taken; not reviewed by the owner).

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

## Default (the simplest option; the owner can change it)
The proxy is built as proposed in PRD §7.1: `nook-init` starts the app's processes and routes by
path inside the VM.

Why: the owner asked for it, and the decisions on components and base images already rely on it
(ADR-0007, ADR-0013).

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §7.1, Source Deploy](../../../PRD.md) | The proposal in full: `nook-init` with a built-in reverse proxy, and the five-step request flow from the visitor's browser to the app's processes and back. |
| [PRD §7.2, Container Deploy](../../../PRD.md) | Container Deploy and its limits: Nook's init starts exactly one process and all traffic goes to one port. It includes a guide to putting a frontend and a backend behind one process. |
| [ADR-0021: Routing rules](0021-routing-rules.md) | Two proxy behaviours that are not defined, with options for each: whether the route prefix is stripped, and whether a static component serves `index.html` for unknown paths. |
| [ADR-0033: Container Deploy spec and start command](../phase-3/0033-container-deploy-spec-and-start-command.md) | Four gaps in Container Deploy. One is that the PRD describes an init that runs one process, while the architecture README says every VM runs `nook-init` with a proxy. |
