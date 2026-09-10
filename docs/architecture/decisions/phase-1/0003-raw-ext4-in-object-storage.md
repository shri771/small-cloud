# ADR-0003: Store raw ext4 `app.img` in object storage; track versions in a database

**Status:** Accepted

## Context
Built images must be stored so apps can restart, move hosts, scale to zero, run several copies and
roll back. Two formats were considered: (A) a raw ext4 `app.img` in S3-style object storage with
version records in a database; (B) an OCI image in a container registry.

## Decision
**A.** Each deploy produces an immutable `app.img`, stored in the user artifact store. A database
row per version records the image digest, spec hash, size and status. Container Deploy images are flattened
to ext4 and stored the same way.

## Reasons
- The raw ext4 file attaches directly to Firecracker as the VM disk: simplest and fastest boot
  and snapshot restore path.
- One artifact format for both deploy paths.
- Full control of kernel and init (consistent with PRD §7.2 "Option A, no CRI in the serving
  path").
- No dependence on a platform that only accepts container images.

## Consequences
- Requires Nook-run Firecracker hosts (ADR-0004).
- No layer sharing between versions, so each version is a full image (mitigations such as
  compression and host caching are implementation work).
- Nook implements its own fetch, cache and garbage-collection of images.
