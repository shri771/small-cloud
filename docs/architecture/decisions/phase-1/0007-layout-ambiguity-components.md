# ADR-0007: Project layout, ambiguity policy and component model

**Status:** Proposed (not confirmed by the owner)

## Context
PRD gaps: mixed-language apps (e.g. React + FastAPI), no policy when detection can't decide, and a
too-small spec schema.

## Proposed decisions
1. **Layout:** components are located by explicit `dir:` in the spec. Conventional folder names
   (`frontend/ client/ web/`, `backend/ server/ api/`) are only defaults for detection.
2. **Ambiguity:** with no spec and an ambiguous project, deploy fails with a structured error that
   includes a draft spec the agent can save and re-run. Nook does not guess.
3. **Components:** the spec describes many components (static and server) behind one public entry;
   the in-VM proxy routes by path.

Details in [04-detection-and-ambiguity.md](../../04-detection-and-ambiguity.md) and
[02-spec-schema.md](../../02-spec-schema.md).

## Alternatives
- Ask-once prompt ("single folder or subfolders?") written into the spec.
- Fixed required layout.
- Best-guess deploy.
- Cap v1 at one static + one server component, or one component only.

## Open
Whether v1 caps the number of server components; monorepo depth and workspace handling.
