# ADR-0012: Artifact store layout, retention and clean-up

**Status:** Open. The logical split into internal and user stores is Accepted (ADR-0005).

**Needed:** before Phase 1 starts (where images are stored) and before Phase 3 starts (retention,
clean-up, patch cadence). **PRD:** §15 #13.

## Context
ADR-0005 keeps Nook's own artifacts and tenants' artifacts in separate stores with separate
credentials. It leaves three things open.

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
