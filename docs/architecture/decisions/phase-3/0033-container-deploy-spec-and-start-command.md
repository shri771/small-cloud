# ADR-0033: Container Deploy spec and start command

**Status:** Open (no default chosen)

**Needed:** before Phase 3 starts. **PRD:** §15 #24, §7.2.

## Context
Four things about Container Deploy do not fit the rest of the design.

1. **No spec shape.** The app spec has only `static` and `server` components, but PRD §7.2 reads a
   container's port from the spec.
2. **Lost start command.** Flattening an image to ext4 keeps its files and drops its config:
   Entrypoint, Cmd, Env and WorkingDir. §7.2 says the init reads that config, and no doc says
   where it is kept.
3. **Two descriptions of the init.** §7.2 says a minimal init runs exactly one process. The
   architecture README says every VM runs `nook-init` with a proxy.
4. **Port rule.** §7.2 takes the port from the spec's `port`, then the image's `EXPOSE`, then
   `PORT` (default `8080`). It is tagged LOCKED but was only a proposal.

## Options for the spec
- A third component type for containers, with `dockerfile` or `image`, and `port`.
- A separate top-level block for container apps.

## Options for the start command
- Write the image config into the root filesystem as a file when flattening, and have `nook-init`
  read it.
- Keep the config in the version record and pass it to the VM at boot.

## Options for the init
- The same `nook-init` in a single-process mode with no proxy.
- The same `nook-init` with the proxy forwarding everything to the app's port.
