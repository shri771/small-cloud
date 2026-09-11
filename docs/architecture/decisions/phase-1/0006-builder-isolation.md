# ADR-0006: Builder isolation

**Status:** Accepted. The limit values are a Default. Network access for builds after Phase 1 is
Open (ADR-0044).

**PRD:** §15 #12.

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

## Decision
1. Every build runs in its own throwaway Firecracker microVM (option 1).
2. In Phase 1 a build can reach the internet without restriction to download packages. Phase 2
   moves to another model, which is a Phase 2 decision
   ([ADR-0044](../phase-2/0044-network-access-for-builds.md)).
3. Every build has a time limit and resource limits.

## Why
- **A microVM is the strongest wall available.** `install` and `build` run code Nook has never
  seen. A microVM has its own kernel, so a build that escapes its process still has to escape the
  VM. A rootless container (option 2) shares the host's kernel, so one kernel bug would expose
  every app on that host.
- **The host already runs it.** The host boots Firecracker microVMs for apps (ADR-0004), so the
  builder adds no second sandbox technology to learn, secure and operate.
- **Build and run stay apart.** Building inside the run VM (option 3) would leave compilers and
  build caches in the VM that serves traffic, and its disk would still have to be saved as the
  image afterwards.
- **Open internet access is acceptable in Phase 1** because Phase 1 runs only our own code
  (PRD §12). It also avoids building a package cache or proxy before the first deploy works.
- **Limits protect the host.** In Phase 1 builds and apps share one host (ADR-0008). A build that
  hangs or uses all the memory would otherwise take running apps down with it.

## Consequences
- Each build pays for one VM boot, about a second or two, and for the VM's CPU and memory while
  it runs. The host is itself a cloud VM (ADR-0008), so builds run under nested virtualization and
  are slower than on bare metal.
- Nook has to build and maintain a builder image, and the hand-off of drives described in
  [03-build-pipeline.md](../../03-build-pipeline.md).
- Inside its own VM a build can enter a root directory without any extra rights on the host. That
  keeps option 1 of ADR-0014 available.
- With open internet access a build script can send data anywhere and download anything. That has
  to change before Nook builds code from people outside the project, which is why the replacement
  is a Phase 2 decision.
- This record reads "the internet" as the public internet. A builder must not reach the host,
  other VMs or the cloud provider's instance-metadata address in any phase (ADR-0035).

## Limit values (Default; the owner can change them)
The decision is that limits exist. These are starting values, to be measured and adjusted during
the M0 spike:

| Limit | Starting value |
|---|---|
| Time per build | 10 minutes |
| CPU | 2 vCPUs |
| Memory | 4 GB |
| Working disk | 8 GB |
| Builds running at once on the host | 1 |

They depend on the size of the host VM (ADR-0008, ADR-0015).

## Still open
- Which model replaces open internet access in Phase 2 (ADR-0044).
- Container Deploy (Phase 3): whether a Dockerfile build runs in the same builder VM, and with
  which tool (ADR-0033).
