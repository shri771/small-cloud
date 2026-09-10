# ADR-0001: A YAML app spec replaces `smallapp.json`

**Status:** Accepted

## Context
`smallapp.json` had a handful of top-level fields. It could not describe several components
(frontend + backend, mixed languages), a static output directory, or per-component build and
start commands.

## Decision
Replace it with a richer **YAML** spec (see [02-spec-schema.md](../../02-spec-schema.md)) that
lists components and routes. Nook builds a rootfs from the spec. The spec is optional for simple
apps (detection generates it) and required when detection is ambiguous. YAML was chosen over
JSON for comments and readability of nested structures.

## Consequences
- One config file instead of two overlapping ones.
- Spec schema becomes a public, versioned contract (`version: 1`).
- PRD §7.1 and the decision log reference the new spec; `smallapp.json` is retired.
- Final file name is still open (draft: `nook.yaml`).
