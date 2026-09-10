# ADR-0009: Product name

**Status:** Open (no default chosen)

**Needed:** before Phase 1 starts. **PRD:** §15 #15, §16 #1.

## Context
The working name is "Nook". The owner is reconsidering it and wants a name whose meaning matches
what the platform does: deploy a small tool and get it to colleagues. The name sets the CLI
command (`nook`), the spec file name (draft `nook.yaml`), the app-binding file (`.nook`), the init
binary (`nook-init`) and the domain in every app URL, so it has to be fixed before the first code.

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

## Needed to decide
- Domain and trademark availability for the shortlisted names. Only npm and GitHub were checked.
- After the choice: rename `nook`, `nook.yaml`, `.nook` and `nook-init` across the docs.
