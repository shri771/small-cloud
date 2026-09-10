# Phase 1 decisions: CLI and Source Deploy

Phase 1 builds the cloud host, the CLI, separate users and the whole Source Deploy path (PRD §12,
[PRD.md](../../../PRD.md)). A number in the first column is a question in PRD §15; a section
number is a proposal made in that section of the PRD.

## Already decided

| Record | Decision | Status |
|---|---|---|
| [ADR-0001](0001-yaml-app-spec.md) | A YAML app spec replaces `smallapp.json` | Accepted |
| [ADR-0002](0002-base-images-and-layers.md) | Source Deploy images are built from Nook base images | Accepted |
| [ADR-0003](0003-raw-ext4-in-object-storage.md) | A raw ext4 `app.img` is stored in object storage, with versions in a database | Accepted |
| [ADR-0004](0004-self-run-firecracker-hosts.md) | Nook runs its own Firecracker hosts | Accepted |
| [ADR-0005](0005-internal-and-user-artifact-stores.md) | Internal and user artifacts are kept in separate stores | Accepted (logical split) |

## Needed to start

These block the first code, so making them is the remaining work of Phase 0.

| PRD | Decision | Status | Record |
|---|---|---|---|
| #11 | Which cloud provider and VM type the host runs on | Open | [ADR-0008](0008-host-location.md) |
| #15 | Product name, which sets the CLI command and the spec file name | Open | [ADR-0009](0009-product-name.md) |
| #16 | How a user signs in from the CLI | Open | [ADR-0010](0010-cli-sign-in-and-accounts.md) |
| #14 | Spec file name and the minimum schema | Open | [ADR-0011](0011-spec-file-name-and-schema.md) |
| #12 | What builds run in during Phase 1 | Proposed | [ADR-0006](0006-builder-isolation.md) |
| #13 | Where `app.img` files are stored | Open | [ADR-0012](0012-artifact-store-details.md) |
| #19 | How `nook-init` gets into the VM | Open | [ADR-0013](0013-base-images-and-nook-init-delivery.md) |
| #27 | Building each component at the path it runs from | Open | [ADR-0014](0014-build-paths.md) |
| #17 | Default VM size | Open | [ADR-0015](0015-vm-size-and-limits.md) |
| #2 | The minimum URL form | Proposed | [ADR-0016](0016-url-scheme.md) |
| #4 | The minimum data model: user, app, version | Proposed | [ADR-0017](0017-data-model.md) |
| §12 | The phase plan itself | Proposed | [ADR-0018](0018-phase-plan.md) |

## Needed during the phase

Each one is decided before the feature it blocks.

| PRD | Decision | Status | Record |
|---|---|---|---|
| #9 | Layout, ambiguity and component rules | Proposed | [ADR-0007](0007-layout-ambiguity-components.md) |
| #32 | Which signals detection trusts | Open | [ADR-0019](0019-detection-signals.md) |
| §7.1 | The in-VM reverse proxy | Proposed | [ADR-0020](0020-in-vm-reverse-proxy.md) |
| #14 | The remaining schema details, including the health check | Open | [ADR-0011](0011-spec-file-name-and-schema.md) |
| #29 | Routing rules in the in-VM proxy | Open | [ADR-0021](0021-routing-rules.md) |
| #30 | Spec fields for ports and static builds | Open | [ADR-0022](0022-spec-fields-ports-and-static-builds.md) |
| #31 | Supported package managers | Open | [ADR-0023](0023-package-managers.md) |
| #33 | Background work: workers and scheduled jobs | Open | [ADR-0024](0024-background-work.md) |
| #19 | Base images for static-only and mixed-runtime apps | Open | [ADR-0013](0013-base-images-and-nook-init-delivery.md) |
| #18 | Where app data lives | Open | [ADR-0025](0025-app-data-location.md) |
| #10 | Update details: versions kept, folder binding, health check | Proposed (details Open) | [ADR-0026](0026-updates-versions-and-rollback.md) |
| #5 | Secrets | Proposed | [ADR-0027](0027-secrets.md) |
| #20 | Logs | Open | [ADR-0028](0028-logs.md) |
| #21 | App deletion and data retention | Open | [ADR-0029](0029-app-deletion-and-data-retention.md) |

Five of these come back in a later phase: #2 and #4 in Phase 2, #12 and #13 in Phase 3, and #17
in Phase 4.
