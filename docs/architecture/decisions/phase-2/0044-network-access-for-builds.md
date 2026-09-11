# ADR-0044: Network access for builds

**Status:** Open (no default chosen)

**Needed:** before Phase 2 starts. **PRD:** §15 #34.

## Context
In Phase 1 a build can reach the internet without restriction to download its packages (ADR-0006).
That is acceptable while Nook builds only our own code. The owner decided that Phase 2 moves to
another model and that choosing it is a Phase 2 decision.

A build runs code Nook has never seen, such as npm postinstall scripts. With open access that code
can send the project's source anywhere, download anything, and use the host's network address to
reach other systems.

## Options
1. **Package cache only.** A build can reach only a cache run by Nook that mirrors npm and PyPI.
   This is the tightest model, and repeated builds get faster. Nook has to run the cache, and
   anything that is not a registry package fails: git dependencies, and tools that download
   binaries during install.
2. **Allowlist of registries.** A build can reach a fixed list of hosts, such as the npm and PyPI
   registries. Nook runs no cache. The list needs upkeep, and builds that download from other
   hosts fail until the list grows.
3. **Open internet with limits.** Keep public access but block private address ranges and cap
   traffic. It is the least work and breaks no builds, and it leaves the outbound risk in place.

## Needed to decide
- How a build reaches a private registry, which needs a token at build time (ADR-0027).
- What happens to git dependencies and to packages that download binaries while installing.
- Whether one model serves both Source Deploy and Dockerfile builds (ADR-0033).

Whatever the choice, a builder must not reach the host, other VMs or the cloud provider's
instance-metadata address (ADR-0035).
