# ADR-0002: Build Source Deploy rootfs from Nook-owned base images plus per-component layers

**Status:** Accepted

## Context
The spec must be turned into a rootfs. Options considered: (1) Nook base images plus
per-component layers, (2) generate a Dockerfile and reuse the Container Deploy builder, (3) Cloud Native
Buildpacks.

## Decision
Option 1. Nook's CI builds `base-node` and `base-python` (OS userland + runtime). For each
component the builder starts from the matching base, runs the component's build, stages only
runtime files, and packs them with `nook-init` into an ext4 image
([03-build-pipeline.md](../../03-build-pipeline.md)).

## Consequences
- Fast and cacheable; Nook controls exactly what is in the VM and how `nook-init` and the proxy
  are wired. No Dockerfile needed.
- Nook must build and maintain a build engine and keep bases patched (cadence **Open**).
- Source Deploy and Container Deploy have different build paths but converge on the same ext4 artifact.
