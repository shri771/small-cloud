# ADR-0019: Detection signals

**Status:** Open (no default chosen)

**Needed:** during Phase 1, before auto-detection is built. **PRD:** §15 #32.

## Context
[04-detection-and-ambiguity.md](../../04-detection-and-ambiguity.md) treats the folder names
`frontend/ client/ web/` and `backend/ server/ api/` as a signal by themselves. Its step 2
generates a one-component spec only when "no conventional subfolders exist". An ordinary Express
app that keeps code in `server/` or `api/` therefore becomes "ambiguous" and fails to deploy
without a spec.

## Options
1. A folder name counts only when the folder holds its own manifest (`package.json`,
   `requirements.txt` or `pyproject.toml`).
2. Folder names never count. Only manifests and framework hints do.
3. Keep the current rule.

## Related open points in 04
- Whether humans get a CLI prompt in v1, or only the structured error.
- Whether a project with no supported runtime falls back to Container Deploy.
- Monorepo depth and workspaces are tracked in ADR-0007.
