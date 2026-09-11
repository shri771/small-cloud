# Nook architecture

Detailed architecture for Nook, expanding PRD §8. The decision records in
[decisions/](decisions/README.md) come first: where they and the PRD disagree, the record is
right, and the PRD is a reference guide (ADR-0018).

| Doc | What it covers |
|---|---|
| [01-components.md](01-components.md) | Every component of the system and how they talk to each other |
| [02-spec-schema.md](02-spec-schema.md) | The YAML app spec (replaces `smallapp.json`): every field, with examples |
| [03-build-pipeline.md](03-build-pipeline.md) | Spec → rootfs (`app.img`) → store → boot, with worked examples |
| [04-detection-and-ambiguity.md](04-detection-and-ambiguity.md) | How a spec is generated from a folder, and what happens when detection can't decide |
| [05-runtime-hosts.md](05-runtime-hosts.md) | Self-run Firecracker hosts: boot, networking, snapshots, scheduling |
| [decisions/](decisions/README.md) | Decision records (ADRs), filed under the phase that needs them |

## Status legend

- **Accepted**: decided by the project owner.
- **Proposed**: a recommended default that the owner has not confirmed. Do not build on it yet.
- **Default**: a small decision where the simplest option was taken. The owner has not reviewed
  it and can change it at any time. It does not hold up the work.
- **Open**: needs a decision; no default chosen.

## The core idea in one paragraph

Both deploy paths produce the same artifact: an **ext4 root filesystem image (`app.img`)**. Source Deploy builds
it from source using a YAML spec and Nook-owned base images; Container Deploy flattens a user's container
image into it. The image is stored in object storage with its version tracked in a database. To run
an app, a Nook-operated Firecracker host attaches the image as the VM's disk, boots Nook's kernel,
and starts `nook-init`, which launches the app's processes and an in-VM reverse proxy.
