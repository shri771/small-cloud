# ADR-0011: Spec file name and schema details

**Status:** Open. The YAML format is Accepted (ADR-0001); the field names are a Proposed draft.

**Needed:** before Phase 1 starts (file name, minimum schema) and during Phase 1 (health check,
component cap). **PRD:** §15 #14.

## Context
ADR-0001 accepted a YAML spec that lists components and routes. The draft schema is in
[02-spec-schema.md](../../02-spec-schema.md). These points are still open:

- **File name.** The draft is `nook.yaml`. It follows the product name (ADR-0009).
- **App binding.** Whether the app name or ID that marks a folder as an existing app lives in the
  spec or in a separate `.nook` file (ADR-0026).
- **Minimum schema for the first deploy.** Phase 1 starts with one `server` component, so it needs
  only `version`, `name` and one component with `runtime`, `install`, `start` and `port`.
- **Health check.** The update flow switches traffic only after a health check (PRD §7.3.1), and
  nothing defines it.
- **Component cap.** The schema allows several server components. Whether v1 caps the number is
  open (ADR-0007).

## Options for the health check
1. The process accepts a connection on its port. This is what PRD §7.3.1 describes.
2. An HTTP path declared in the spec must return a success status.
3. The port check by default, with an optional HTTP path.

## Related
Field-level gaps have their own records: routing rules (ADR-0021), ports and static builds
(ADR-0022), package managers (ADR-0023) and background work (ADR-0024).
