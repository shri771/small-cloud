# ADR-0025: Where app data lives

**Status:** Open (no default chosen)

**Needed:** during Phase 1, before stored data is built. **PRD:** §15 #18, §7.4, §7.3.1.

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

## Needed to decide
- Which option, and the cutover rule that goes with it (ADR-0026).
- Backups, which §7.4 promises.
- What happens to the data when an app moves to another host or is deleted (ADR-0029).
