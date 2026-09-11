# ADR-0012: Artifact store layout, retention and clean-up

**Status:** Accepted for Phase 1 (one service with separate buckets; keep the last five images).
The base-image patch cadence is deferred to a later phase.

**PRD:** §15 #13.

## Context
ADR-0005 keeps Nook's own artifacts and tenants' artifacts in separate stores with separate
credentials. It left three things open.

## Physical layout
1. One object-storage service with separate buckets and credentials. ADR-0005 suggests starting
   here.
2. Two physically separate services.

For Phase 1 the natural choice is the object storage of the cloud provider that hosts the VM
(ADR-0008).

## Retention and clean-up
How long old `app.img` versions and snapshots are kept, and what deletes them. This depends on how
many versions are kept for rollback (ADR-0026) and on what deleting an app removes (ADR-0029).

## Base-image patch cadence
How often `base-node` and `base-python` are rebuilt with security fixes. How those fixes reach apps
that are already deployed is a separate decision (ADR-0036).

## Decision
1. **Physical layout.** For Phase 1, one object-storage service holds both stores, in separate
   buckets with separate credentials.
2. **Retention.** Nook keeps the last five images of each app and deletes the older ones.
3. **Patch cadence.** How often `base-node` and `base-python` are rebuilt is not decided now. It
   moves to a later phase.

## Why
- **One service is the least to run:** one account, one API and one bill. The separate
  credentials keep the protection ADR-0005 wants, because a leaked user-store credential still
  cannot overwrite a base image.
- **Two separate services would add work for no gain yet.** In Phase 1 the separate credentials
  already cover the risk.
- **Five images bounds the storage.** Every version is a full image with no shared layers
  (ADR-0003), so storage grows with each deploy. Five keeps room to roll back without growing
  forever.
- **Patching can wait.** Phase 1 runs only our own apps (PRD §12). A cadence is also of little
  use before deciding how a patched base reaches an app that is already deployed (ADR-0036).

## Consequences
- **Rollback reaches four versions back at most.** This answers how many versions are kept
  (ADR-0026, PRD §7.3.1).
- **Clean-up must skip the version that is serving.** After a rollback the serving version can be
  older than the newest five.
- **The service is Amazon S3,** because the host runs on AWS (ADR-0008).
- **Base images are not patched on a schedule in Phases 1 and 2.** From Phase 2 colleagues use
  apps built on those unpatched bases. PRD §12 places patching in Phase 3.

## Still open
- Whether a version's database record is kept after its image is deleted.
- Retention of snapshots, decided with snapshots in Phase 2 (ADR-0032).
- The patch cadence (Phase 3).

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #13](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [ADR-0005: Internal and user artifact stores](0005-internal-and-user-artifact-stores.md) | The accepted split into two stores with separate credentials. The internal store holds Nook's own artifacts (base images, builder image, kernel, `nook-init`) and only Nook's CI writes to it. The user store holds each app's `app.img` versions and snapshots and only the control plane writes to it. It suggests starting with separate buckets. |
| [ADR-0003: Raw ext4 in object storage](0003-raw-ext4-in-object-storage.md) | The accepted decision to store each version as a raw ext4 `app.img` in object storage, with a database row per version. It notes that versions share no layers, so each one is a full image. |
| [ADR-0008: Host location](0008-host-location.md) | The accepted decision to run the Phase 1 host on an AWS VM with nested virtualization, with a comparison of AWS, Google Cloud and Azure. The instance type and region are still open. |
| [ADR-0032: Snapshots and scale-to-zero](../phase-2/0032-snapshots-and-scale-to-zero.md) | The scale-to-zero sketch and its open points: where snapshots are stored, what makes one invalid, and whether the first version skips snapshots. |
| [PRD §12, Phases](../../../PRD.md) | The phase plan. It says Phase 1 is for our own testing, and it places base-image patching in Phase 3. |
| [PRD §7.3.1, Updating a deployed app](../../../PRD.md) | The proposed update flow, including rollback to an earlier version. |
| [ADR-0026: Updates, versions and rollback](0026-updates-versions-and-rollback.md) | The proposed update flow and its open details. One of them is how many versions are kept for rollback. |
| [ADR-0029: App deletion and data retention](0029-app-deletion-and-data-retention.md) | What deleting an app removes, with two options: delete everything at once, or keep the app recoverable for a set period first. |
| [ADR-0036: Security patches for deployed apps](../phase-3/0036-security-patches-for-deployed-apps.md) | Four options for getting security fixes to an app that is never redeployed, from an automatic rebuild to doing nothing in v1. |
