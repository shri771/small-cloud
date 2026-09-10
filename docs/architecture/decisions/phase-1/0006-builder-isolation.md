# ADR-0006: Builder isolation

**Status:** Proposed (not confirmed by the owner)

## Context
`install` and `build` steps run untrusted code (npm postinstall scripts, `setup.py`). The builder
needs a sandbox. `truncate` and `mkfs.ext4 -d` themselves need no sandbox; the isolation is for the
user's build commands.

## Options
1. **Ephemeral Firecracker microVM per build.** Strongest isolation (own kernel), same technology
   as production; adds about a second or two of boot time and compute.
2. **Rootless container builder** (e.g. rootless BuildKit). Fast and cheap; shares the host kernel,
   so a kernel escape is a cross-tenant risk.
3. **Build inside the run VM.** Simplest, weakest separation between build and run; the disk must
   still be saved afterwards.

## Recommendation
Option 1 for Source Deploy, with builders getting no store credentials and a controlled egress/package
cache path (open).

## Open
- Egress model for downloading npm/PyPI packages.
- Build timeouts and resource limits.
