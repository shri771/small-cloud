# ADR-0026: Updates, versions and rollback

**Status:** Default for Phase 1 (the flow as proposed, with the cutover from ADR-0025; not reviewed
by the owner).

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
- How many versions are kept for rollback is decided: ADR-0012 keeps the last five images of each
  app, so a rollback reaches four versions back at most.
- How a folder is bound to an app: a local `.nook` file or a field in the app spec (ADR-0011).
- The health-check definition (ADR-0011).
- Whether schema migrations get any platform support after v1.
- How the cutover works with app data is decided: each app has one data disk, so the old version
  stops before the new one starts (ADR-0025).

## Default (the simplest option; the owner can change it)
- The update flow is built as proposed in PRD §7.3.1, with one change from ADR-0025: the old
  version stops before the new one starts, so the app is offline for a few seconds. If the new
  version fails its health check, the old one starts again.
- A folder is bound to its app by a `.nook` file.
- The last five images are kept (decided, ADR-0012), and the health check is the one in ADR-0011.
- Schema migrations get no platform support.

Why: this is the flow the PRD already describes, and each open detail takes its simplest form.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #10](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [PRD §7.3.1, Updating a deployed app](../../../PRD.md) | The full proposal that this record summarises, point by point: app identity, the pipeline, immutable versions, safe cutover, rollback, data and schema, running instances, permissions and config-only changes. |
| [PRD §10.4, Builder updates a deployed tool](../../../PRD.md) | The same flow as a five-step user story, from the builder asking for a redeploy to `nook rollback`. |
| [ADR-0012: Artifact store details](0012-artifact-store-details.md) | The accepted decisions for Phase 1: one object-storage service with separate buckets, and the last five images of each app kept. It notes that clean-up must skip the version that is serving. |
| [ADR-0011: Spec file name and schema details](0011-spec-file-name-and-schema.md) | The open points of the spec, including where the app binding lives and three options for the health check. |
| [ADR-0025: Where app data lives](0025-app-data-location.md) | The accepted decision to give each app its own data disk, separate from the image. It says an update stops the old version before the new one starts, because only one VM can hold the disk. |
