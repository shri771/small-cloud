# ADR-0005: Separate internal and user artifact stores (logical split)

**Status:** Accepted (logical split). Physical split: **Open**.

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
  separate services is still open; start with separate buckets and credentials.
