# ADR-0009: Product name

**Status:** Accepted for v1 (the name stays "Nook"). The final name is Open and is decided in
Phase 4.

**Needed:** before Phase 4 starts. **PRD:** §15 #15, §16 #1.

## Context
The working name is "Nook". The owner is reconsidering it and wants a name whose meaning matches
what the platform does: deploy a small tool and get it to colleagues. The name sets the CLI
command (`nook`), the spec file name (draft `nook.yaml`), the app-binding file (`.nook`), the init
binary (`nook-init`) and the domain in every app URL.

## Candidates so far
None is chosen. Each new name was free as an npm package name when checked on 2026-12-03, and none
had a GitHub repo of the same name with more than a few stars.

| Name | Meaning |
|---|---|
| Tainat | Hindi and Urdu for "deployed" |
| Vitaran | Hindi and Marathi for "distribution" |
| Pathav | Marathi for "send it" |
| Vatap | Marathi for sharing out among a group |
| Sanjha | Hindi for "shared" |
| Nook | The current name: a small, sheltered place |

## Decision
1. v1 is built under the name "Nook": the CLI is `nook`, and the files keep the names `nook.yaml`,
   `.nook` and `nook-init`.
2. The final name is decided in the final phase, Phase 4, before launch.

## Why
- **The name blocks no work.** Nothing in Phases 1 to 3 depends on what the product is called.
- **Choosing well needs checks that are not done.** Only npm and GitHub were checked for the
  candidates, not domains or trademarks.
- **The name is not public until launch.** Before Phase 4 the product is used by us and, from
  Phase 2, by a few colleagues.
- **A later choice is a better-informed one.** By Phase 4 it is clear what the product became.

## Consequences
- **A rename in Phase 4 touches a lot:** the CLI command, the spec file name, the binding file,
  the init binary, package names, the domain and the docs. Keeping the name in one place in the
  code makes it one change.
- **Old file names outlive a rename.** Projects will already hold a `nook.yaml` and a `.nook`
  file, so after a rename the CLI still has to read them.
- The spec file name no longer waits on this decision (ADR-0011).
- App URLs need a domain from Phase 1, before the final name exists (ADR-0016).

## Still open
- The final name, decided in Phase 4.
- Domain and trademark availability for the shortlisted names.
- After the choice: rename `nook`, `nook.yaml`, `.nook` and `nook-init` across the code and docs.
