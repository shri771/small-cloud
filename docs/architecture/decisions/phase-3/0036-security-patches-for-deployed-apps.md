# ADR-0036: Security patches for deployed apps

**Status:** Open (no default chosen)

**Needed:** before Phase 3 starts. **PRD:** §15 #25.

## Context
Every `app.img` carries its own copy of the OS files, the language runtime and `nook-init`, which
is baked into every image (ADR-0013). [03-build-pipeline.md](../../03-build-pipeline.md) says an app
picks up a patched base on its next deploy. Small internal tools are rarely redeployed, so they
would keep running unpatched files. The kernel is different: the host supplies it, so a new kernel
reaches an app the next time its VM boots.

## Options
1. **Rebuild automatically.** When a base image changes, Nook rebuilds each app from its stored
   source and releases it through the normal health check. The source has to be kept, and a
   rebuild can fail or change behaviour.
2. **Share the base as a read-only disk.** The base is one disk used by many VMs, and the app's
   own files sit on a second disk. Patching the base once reaches every app. This changes the
   image layout in ADR-0002 and ADR-0003, and a new base can break an app's compiled dependencies.
3. **Notify the owner** and set a deadline to redeploy.
4. **Nothing in v1.**

## Needed to decide
The patch cadence for base images (ADR-0012), and whether uploaded source is stored after a build.
