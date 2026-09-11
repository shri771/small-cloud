# ADR-0004: Nook runs its own Firecracker hosts (supersedes Fly Machines as the v1 host)

**Status:** Accepted. Supersedes the PRD's earlier host decision (decision log #8: Fly Machines).

## Context
The PRD named Fly Machines as the runtime substrate ("Fly Machines *is* image → microVM") while
also saying Nook flattens images to ext4 and boots them with Nook's own kernel and `nook-init`.
These conflict: to our understanding, Fly Machines boot container images on a platform-supplied
kernel and do not accept a raw ext4 disk or a custom kernel. (This understanding should be
re-verified against Fly's current documentation.) ADR-0003 chose raw ext4 images.

## Decision
Nook runs its own Firecracker hosts. Nook supplies the guest kernel and `nook-init`, attaches
`app.img` as the VM disk, and operates snapshots, networking and scheduling
([05-runtime-hosts.md](../../05-runtime-hosts.md)).

## Consequences
- **Gained:** control of kernel/init/boot, direct disk attach, snapshot control, cost control at
  scale, no vendor lock-in.
- **Taken on:** host fleet and patching, scheduler, per-VM networking, snapshot storage, image
  cache, capacity planning. v1 takes longer.
- **Changes in the PRD:** §8.1 diagram, §8.2 substrate, §8.3 step 4, §11 runtime line, M0 spike,
  §14 notes, and decision log #8.
- Where the hosts run is decided in ADR-0008: an AWS VM with nested virtualization for Phase 1.
