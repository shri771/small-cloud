# ADR-0041: Advanced-user guide as a deliverable

**Status:** Proposed (not confirmed by the owner)

**Needed:** before Phase 4 starts. **PRD:** §7.2.

## Proposal in the PRD
The Container Deploy guidance for multi-process apps ships as a published docs page, "Bring your
own container: multi-process apps", and not only as PRD text.

- **Content:** copy-paste examples for an nginx + backend `Dockerfile`, a Caddy variant, and a
  multi-stage build where the backend serves the frontend.
- **Discoverability:** linked from the dashboard's "advanced" toggle and from the CLI's
  `--container` help.
- **Contextual errors:** a deploy that fails because a child process died, or because nothing
  listens on `$PORT`, links to the guide.
- **Agent-readable:** also exposed through the MCP deploy tool.

## Open points
- Where the docs are published.
- It depends on Container Deploy (Phase 3) and the MCP tool (Phase 4).
