# ADR-0025: Where app data lives

**Status:** Accepted (a data disk per app). The disk's size, path and backup schedule are
Defaults.

**PRD:** §15 #18, §7.4, §7.3.1.

## Context
PRD §7.4 gives each app a SQLite database, and §7.3.1 promises the data survives a redeploy. Three
facts conflict with that today:

- `app.img` is replaced on every deploy, so the data cannot live in the image.
- The writable layer on top of the image belongs to one VM and is thrown away with it
  ([05-runtime-hosts.md](../../05-runtime-hosts.md)).
- The update flow boots the new version beside the old one before switching traffic. Two VMs
  cannot safely write one SQLite file.

## Options
1. **A separate data disk per app.** A second volume is attached to the VM and mounted at a fixed
   path. It outlives versions. Only one VM can hold it, so the cutover needs a rule: health-check
   the new version without the disk, or stop the old VM before the new one takes writes.
2. **A database service outside the VM.** The app reaches its SQLite database over the network,
   which is what the PRD's "LibSQL/Turso-style" suggests. Old and new versions can both connect
   during a cutover. It is more infrastructure, and apps use a connection URL instead of a local
   file.

## Decision
Each app gets its own data disk (option 1). It is a second disk, separate from `app.img`, attached
to the app's VM. It stays when the image is replaced.

An update stops the old version before the new one starts, because only one VM can hold the disk.

## Why
- **SQLite stays an ordinary local file.** That is what "zero-config SQLite" means to the person
  or agent writing the app: open a file, with no connection string and no network.
- **There is no extra service.** Option 2 needs a database service to build, run and secure
  before the first app can store anything.
- **Data survives updates by where it sits.** The image is replaced on every deploy; the disk is
  not part of the image, so nothing has to be copied across.
- **It is simple to back up and delete:** the data is one file on the host.

## Consequences
- **An app is offline for a few seconds on every update.** The new image is built while the old
  version still serves. Then the old VM stops, the new VM starts with the disk, and the health
  check runs. If the check fails, the old version starts again (ADR-0026).
- **An app runs as one VM.** Two copies of an app cannot share the disk.
- **The data is tied to the host that holds the disk.** With one host in Phase 1 that costs
  nothing. Moving an app to another host, from Phase 3, means moving its disk.
- **A rollback changes the image, not the data.** Schema changes have to stay compatible with the
  previous version (PRD §7.3.1).
- **Deleting an app deletes its disk** (ADR-0029).
- **A paused app keeps its disk,** and a restore needs it attached again (Phase 2, ADR-0032).

## Defaults (the simplest option; the owner can change them)
- **Size:** 1 GB for every app, to match the one fixed VM size (ADR-0015).
- **Path:** the disk is mounted at `/data`, and an environment variable gives the app the path of
  its database file.
- **Backups:** the disk is copied to object storage once a day.

## Still open
- Moving a data disk between hosts (Phase 3).

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #18](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [PRD §7.4, Data store](../../../PRD.md) | One SQLite database per app with no setup: created on first deploy, injected as an environment binding, isolated per app and backed up by the platform. It names the style as "LibSQL/Turso-style". |
| [PRD §7.3.1, Updating a deployed app](../../../PRD.md) | The proposed update flow. It says a redeploy keeps the URL, permissions, secrets and SQLite data, and that the new version boots and passes a health check before traffic switches. |
| [05-runtime-hosts.md](../../05-runtime-hosts.md) | What Nook owns by running its own hosts, and the proposed boot sequence. Step 2 gives each VM a writable copy-on-write overlay on top of the stored image, which stays unchanged. |
| [ADR-0026: Updates, versions and rollback](0026-updates-versions-and-rollback.md) | The default update flow. It records that the old version stops before the new one starts, and that the old version starts again if the new one fails its health check. |
| [ADR-0029: App deletion and data retention](0029-app-deletion-and-data-retention.md) | The default that deleting an app removes its versions, images, data and secrets at once. |
| [ADR-0015: VM size and limits](0015-vm-size-and-limits.md) | The accepted decision to give every app one fixed VM size in Phase 1, with default values for CPU, memory and disk. |
| [ADR-0032: Snapshots and scale-to-zero](../phase-2/0032-snapshots-and-scale-to-zero.md) | The scale-to-zero sketch for Phase 2 and its open points. |
