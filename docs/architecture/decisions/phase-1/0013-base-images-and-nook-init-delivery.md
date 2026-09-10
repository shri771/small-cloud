# ADR-0013: Base images and `nook-init` delivery

**Status:** Open (no default chosen)

**Needed:** before Phase 1 starts (`nook-init` delivery) and during Phase 1, before multi-component
apps are built (base images). **PRD:** §15 #19.

## Context
ADR-0002 builds each Source Deploy image from one Nook base image per runtime: `base-node` or
`base-python`. Three cases do not fit.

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
