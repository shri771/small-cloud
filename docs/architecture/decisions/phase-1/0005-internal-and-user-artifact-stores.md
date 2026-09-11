# ADR-0005: Separate internal and user artifact stores (logical split)

**Status:** Accepted (logical split). The physical split is decided for Phase 1 in ADR-0012: one
object-storage service with separate buckets and credentials.

## Context
Two kinds of artifacts exist: Nook's own (base images, builder image, kernel, `nook-init`) and
tenants' (`app.img` per version, snapshots).

## Decision
Keep them in separate stores with separate credentials:
- **Internal:** written only by Nook CI; read-only to builders and hosts.
- **User:** written only by the control plane; one namespace per team/app; tenants cannot read
  each other's namespaces.

Builders never receive write credentials to either store. The build coordinator pushes
finished, scanned images.

## Consequences
- A compromised build cannot overwrite another tenant's image or a base image.
- Whether this is one object-storage service with separate buckets/credentials or two physically
  separate services was left open here. ADR-0012 decided it for Phase 1: one service, with
  separate buckets and credentials.
