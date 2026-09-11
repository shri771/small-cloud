# Phase 1 decisions: CLI and Source Deploy

Phase 1 builds the cloud host, the CLI, accounts with teams and the whole Source Deploy path
(PRD §12, [PRD.md](../../../PRD.md)). A number in the first column is a question in PRD §15; a
section number is the PRD section that covers the decision.

## Still needed from the owner

Nothing. Every Phase 1 decision that needed the owner is made.

## Decided by the owner

| PRD | Decision | Status | Record |
|---|---|---|---|
| §7.1 | A YAML app spec replaces `smallapp.json` | Accepted | [ADR-0001](0001-yaml-app-spec.md) |
| §8.2 | Source Deploy images are built from Nook base images | Accepted | [ADR-0002](0002-base-images-and-layers.md) |
| §8.2 | A raw ext4 `app.img` is stored in object storage, with versions in a database | Accepted | [ADR-0003](0003-raw-ext4-in-object-storage.md) |
| §8.2 | Nook runs its own Firecracker hosts | Accepted | [ADR-0004](0004-self-run-firecracker-hosts.md) |
| §8.2 | Internal and user artifacts are kept in separate stores | Accepted | [ADR-0005](0005-internal-and-user-artifact-stores.md) |
| #12 | Every build runs in a throwaway microVM, with limits, and with open internet access in Phase 1 | Accepted | [ADR-0006](0006-builder-isolation.md) |
| #9 | Nook asks once about the layout and saves the answers in the spec; no cap on server components | Accepted | [ADR-0007](0007-layout-ambiguity-components.md) |
| #11 | The host is an AWS VM with nested virtualization | Accepted | [ADR-0008](0008-host-location.md) |
| #15 | The name stays Nook for v1; the final name is a Phase 4 decision | Accepted | [ADR-0009](../phase-4/0009-product-name.md) |
| #16 | Sign-in with a Google or Microsoft account | Accepted | [ADR-0010](0010-cli-sign-in-and-accounts.md) |
| #13 | One object-storage service with separate buckets; the last five images of each app are kept | Accepted | [ADR-0012](0012-artifact-store-details.md) |
| #19 | A combined base for two runtimes, a minimal base for static-only apps, `nook-init` baked into every image | Accepted | [ADR-0013](0013-base-images-and-nook-init-delivery.md) |
| #27 | Each component is built inside a root that mirrors the image | Accepted | [ADR-0014](0014-build-paths.md) |
| #17 | One fixed VM size for every app | Accepted | [ADR-0015](0015-vm-size-and-limits.md) |
| #2 | App URLs are `<app>.<team>.<domain>`, on a domain the owner is buying | Accepted | [ADR-0016](0016-url-scheme.md) |
| #18 | Each app's data lives on its own data disk; an update stops the old version first | Accepted | [ADR-0025](0025-app-data-location.md) |
| #4 | Teams with an admin; member access comes in a later phase | Accepted | [ADR-0017](0017-data-model.md) |
| §12 | The phase plan; decision records come before the PRD | Accepted | [ADR-0018](0018-phase-plan.md) |

Several of these records also hold a default for a small detail, such as the build limits, the
VM size values, the AWS instance type and the size of the data disk.

## Defaults

Small decisions where the simplest option was taken. The owner has not reviewed them and can
change any of them; they do not hold up the work.

| PRD | Default | Status | Record |
|---|---|---|---|
| #14 | The spec file is `nook.yaml`; the health check is a connection on the app's port | Default | [ADR-0011](0011-spec-file-name-and-schema.md) |
| #32 | A folder name counts as a detection signal only with its own manifest | Default | [ADR-0019](0019-detection-signals.md) |
| §7.1 | The in-VM reverse proxy, built as the PRD proposes | Default | [ADR-0020](0020-in-vm-reverse-proxy.md) |
| #29 | Paths are passed on unchanged; a static site serves `index.html` for unknown paths | Default | [ADR-0021](0021-routing-rules.md) |
| #30 | Nook sets `$PORT`; static components get `install`, `runtime_version` and build-time env | Default | [ADR-0022](0022-spec-fields-ports-and-static-builds.md) |
| #31 | npm and pip only | Default | [ADR-0023](0023-package-managers.md) |
| #33 | No background work in v1 | Default | [ADR-0024](0024-background-work.md) |
| #10 | The update flow as proposed, with a `.nook` file binding a folder to its app | Default | [ADR-0026](0026-updates-versions-and-rollback.md) |
| #5 | Secrets from the CLI, as environment variables | Default | [ADR-0027](0027-secrets.md) |
| #20 | `nook logs` streams from the host | Default | [ADR-0028](0028-logs.md) |
| #21 | Deleting an app removes everything at once | Default | [ADR-0029](0029-app-deletion-and-data-retention.md) |

Some questions come back in a later phase: #2 (custom domains), #3 and #4 (member access) in
Phase 2, #12 and #13 in Phase 3, and #15 and #17 in Phase 4. The Phase 1 decision on open internet
access for builds leads to question #34 in Phase 2.
