# ADR-0011: Spec file name and schema details

**Status:** Default for Phase 1 (the simplest option was taken; not reviewed by the owner).

**Needed:** before Phase 1 starts (file name, minimum schema) and during Phase 1 (health check).
**PRD:** §15 #14.

## Context
ADR-0001 accepted a YAML spec that lists components and routes. The draft schema is in
[02-spec-schema.md](../../02-spec-schema.md). These points are still open:

- **File name.** The draft is `nook.yaml`. It follows the product name, and ADR-0009 keeps the
  name "Nook" for v1, so the draft no longer waits on the name.
- **App binding.** Whether the app name or ID that marks a folder as an existing app lives in the
  spec or in a separate `.nook` file (ADR-0026).
- **Minimum schema for the first deploy.** Phase 1 starts with one `server` component, so it needs
  only `version`, `name` and one component with `runtime`, `install`, `start` and `port`.
- **Health check.** The update flow switches traffic only after a health check (PRD §7.3.1), and
  nothing defines it.
- **Component cap.** No longer open: the schema allows several server components, and ADR-0007
  decided that v1 does not cap them.

## Options for the health check
1. The process accepts a connection on its port. This is what PRD §7.3.1 describes.
2. An HTTP path declared in the spec must return a success status.
3. The port check by default, with an optional HTTP path.

## Related
Field-level gaps have their own records: routing rules (ADR-0021), ports and static builds
(ADR-0022), package managers (ADR-0023) and background work (ADR-0024).

## Default (the simplest option; the owner can change it)
- **File name:** `nook.yaml`. The product name stays "Nook" for v1 (ADR-0009).
- **App binding:** a separate `.nook` file, written by the CLI on the first deploy (ADR-0026).
- **Minimum schema:** `version`, `name`, and one `server` component with `runtime`, `install`,
  `start` and `port`.
- **Health check:** the app accepts a connection on its port.

Why: each of these is the option the docs already draft, so nothing new has to be designed.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #14](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [ADR-0001: YAML app spec](0001-yaml-app-spec.md) | The accepted decision to replace `smallapp.json` with a YAML spec that lists components and routes, and why YAML was chosen over JSON. It leaves the file name open. |
| [02-spec-schema.md](../../02-spec-schema.md) | The draft schema: three example specs, a table of every field, six validation rules and its own list of open points. |
| [ADR-0009: Product name](../phase-4/0009-product-name.md) | The accepted decision to keep the name "Nook" for v1 and choose the final name in Phase 4. It lists the candidate names and what the name sets: the CLI command, the spec file name, the `.nook` file, `nook-init` and the domain in app URLs. |
| [ADR-0026: Updates, versions and rollback](0026-updates-versions-and-rollback.md) | The proposed update flow and its open details. One of them is whether a folder is bound to its app by a `.nook` file or by a field in the spec. |
| [PRD §7.3.1, Updating a deployed app](../../../PRD.md) | The proposed update flow. It says traffic switches only after a health check, described only as "the app answers on its port". |
| [ADR-0007: Layout, ambiguity and components](0007-layout-ambiguity-components.md) | The accepted decisions: Nook asks the user once about the layout and saves the answers in the spec as `dir:`, and v1 does not cap server components. How the question reaches an agent is still open. |
| [ADR-0021: Routing rules](0021-routing-rules.md) | Two proxy behaviours that are not defined, with options for each: whether the route prefix is stripped, and whether a static component serves `index.html` for unknown paths. |
| [ADR-0022: Spec fields for ports and static builds](0022-spec-fields-ports-and-static-builds.md) | Two gaps in the schema, with options for each: the port is written twice, and static components have no `install`, `runtime_version` or build-time env. |
| [ADR-0023: Package managers](0023-package-managers.md) | Whether v1 supports only npm and pip, or also detects pnpm, yarn, uv and Poetry from their lockfiles. |
| [ADR-0024: Background work](0024-background-work.md) | Four options for workers and scheduled jobs, from leaving them out of v1 to a `worker` component type. |
