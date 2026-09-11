# ADR-0013: Base images and `nook-init` delivery

**Status:** Accepted. The runtime versions are a Default.

**PRD:** §15 #19.

## Context
ADR-0002 builds each Source Deploy image from one Nook base image per runtime: `base-node` or
`base-python`. Three cases did not fit.

1. **Two runtimes in one app.** PRD §7.1 describes a VM that runs a Python API and a Node frontend
   server. Two OS base images cannot be merged into one root filesystem.
2. **Static-only apps.** A plain HTML site needs no runtime, so no base image matches it.
3. **`nook-init`.** [03-build-pipeline.md](../../03-build-pipeline.md) bakes `nook-init` into
   every `app.img`. [01-components.md](../../01-components.md) says hosts read it from the internal
   store. Only one can be true.

## Options for two runtimes
- A combined base image that carries both Node and Python.
- One minimal OS base, with each runtime added as its own directory at build time.
- Not allowed in v1: an app may have static components and server components of one runtime only.

## Options for static-only apps
- A minimal base that holds only `nook-init` and the proxy.
- Reuse one of the runtime bases and accept the unused runtime.

## Options for `nook-init` delivery
- **Baked into every `app.img`.** Booting is simple, but a fix to `nook-init` reaches an app only
  when its image is rebuilt (ADR-0036).
- **Supplied by the host at boot**, for example on a second read-only drive or in an initramfs.
  One update reaches every app, but the boot path is more work. The boot arguments in
  [05-runtime-hosts.md](../../05-runtime-hosts.md) (`init=/sbin/nook-init`) currently assume it is
  in the image.

## Decision
1. **Two runtimes in one app:** a combined base image that carries both Node and Python.
2. **Static-only apps:** a minimal base image that holds only `nook-init` and the proxy.
3. **`nook-init` is baked into every `app.img`.**

## Why
- **A combined base keeps the build model simple.** Each app still starts from one base image
  (ADR-0002), so the builder never merges two OS trees. It supports the PRD's own example of a
  Python API beside a Node server (§7.1) and the decision not to cap server components
  (ADR-0007). Adding each runtime as a directory would need runtime builds that work at any path,
  which Nook would have to produce and test. Forbidding two runtimes would send a common kind of
  app to Container Deploy.
- **A minimal base suits a static site.** It carries no unused runtime, so the image is the
  smallest to store and fetch and has the least to patch.
- **A baked-in `nook-init` keeps each image complete.** Booting needs one disk, and the boot
  arguments already assume it. Every version runs with the `nook-init` it was built and
  health-checked with, so a rollback restores exactly the old behaviour, and a host and an image
  can never disagree about its version.

## Consequences
- **Nook's CI builds four base images:** `base-node`, `base-python`, the combined base and the
  minimal base. That is more to build and, later, to patch.
- **Apps on the combined base have larger images,** and five of them are kept per app (ADR-0012).
- **A fix to `nook-init` reaches an app only when its image is rebuilt** (ADR-0036). Patching is
  deferred to a later phase (ADR-0012).
- **A static component still needs Node while it builds.** The builder uses a runtime base for
  the build and the minimal base only for the final image.
- **Hosts take only the kernel from the internal store.** `nook-init` arrives inside the image
  ([01-components.md](../../01-components.md)).

## Default (the owner can change it)
In Phase 1 each base image carries one version of its runtime, and the combined base carries one
Node version and one Python version. `runtime_version` in the spec
([02-spec-schema.md](../../02-spec-schema.md)) is accepted only when it matches. One image cannot
hold every pair of versions, and one version each is the least to build.

## Still open
- The names of the two new base images.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #19](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [ADR-0002: Base images](0002-base-images-and-layers.md) | The accepted build model: Nook's CI builds `base-node` and `base-python`, and the builder starts each component from the matching base, stages only runtime files and packs them with `nook-init` into an ext4 image. |
| [PRD §7.1, Source Deploy](../../../PRD.md) | Source Deploy and the in-VM reverse proxy. Step 3 of its request flow gives the example of a Python API on `:8001` beside a Node frontend server on `:3000` in one VM. |
| [03-build-pipeline.md](../../03-build-pipeline.md) | The build stages from upload to boot, with two worked examples. Both staging layouts place `sbin/nook-init` inside the image. |
| [01-components.md](../../01-components.md) | The component diagram and a description of each part. It lists the `nook-init` binary in the internal store as an input for building base images, and says hosts read only the kernel from that store. |
| [ADR-0007: Layout, ambiguity and components](0007-layout-ambiguity-components.md) | The accepted decisions to ask the user once about the layout and not to cap server components in v1. |
| [ADR-0012: Artifact store details](0012-artifact-store-details.md) | The accepted decisions for Phase 1: one object-storage service with separate buckets, and the last five images kept per app. It defers the base-image patch cadence. |
| [ADR-0023: Package managers](0023-package-managers.md) | Whether v1 supports only npm and pip, or also detects pnpm, yarn, uv and Poetry from their lockfiles. |
| [02-spec-schema.md](../../02-spec-schema.md) | The draft schema. Its `runtime_version` field pins a runtime version for one server component. |
| [ADR-0036: Security patches for deployed apps](../phase-3/0036-security-patches-for-deployed-apps.md) | Four options for getting security fixes to an app that is never redeployed. It notes that a baked-in `nook-init` has the same problem as the OS files. |
| [05-runtime-hosts.md](../../05-runtime-hosts.md) | What Nook owns by running its own hosts, and the proposed boot sequence. Its boot arguments are `root=/dev/vda rw init=/sbin/nook-init`. |
