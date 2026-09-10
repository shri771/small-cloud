# ADR-0032: Snapshots and scale-to-zero

**Status:** Open. [05-runtime-hosts.md](../../05-runtime-hosts.md) has a Proposed sketch.

**Needed:** before Phase 2 starts. **PRD:** §15 #23, §7.5.

## Sketch in the docs
After an idle timeout the host pauses the VM and writes a snapshot of its memory and device state.
The next request restores it. A snapshot belongs to one image version, and a new deploy discards
it.

## Open points
- **Where snapshots are stored.** Local disk restores fastest but ties the app to one host. The
  object store lets any host restore it.
- **What makes a snapshot invalid.** A redeploy does. A secret or env change must too, because the
  old values are in the snapshot's memory, and no doc says so. A host upgrade (kernel, Firecracker
  or `nook-init`) may as well; this needs checking against Firecracker's snapshot documentation.
- **Whether the first version skips snapshots.** Stopping an idle VM and cold-booting it on the
  next request is simpler and avoids the invalidation rules. The first request after an idle
  period is slower.
- **Restore time target.** 05 says sub-second.
