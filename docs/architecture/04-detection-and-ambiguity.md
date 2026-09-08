# 04 — Detection and ambiguity policy

Status: **Proposed** (ADR-0007). Not yet confirmed by the project owner; do not build on it.

## Goal
A user (or their agent) should be able to deploy a folder without writing a spec. Detection
produces a spec; if it cannot do so reliably, Nook must fail clearly rather than guess.

## Inputs detection looks at
| Signal | Means |
|---|---|
| `package.json` (deps, scripts) | Node component |
| `requirements.txt` / `pyproject.toml` | Python component |
| Root `index.html`, no build | Static site |
| Framework hints (`next`, `vite`, `fastapi`, `express`, …) | Component type and default `build`/`start` |
| Conventional folders `frontend/ client/ web/` vs `backend/ server/ api/` | Frontend vs backend split |

## Proposed algorithm
1. If a spec file exists, **use it**, validate it, stop. Detection never overrides an explicit spec.
2. Scan the project root. If exactly one runtime manifest is found and no conventional
   subfolders exist, generate a one-component spec.
3. Otherwise scan one level of subfolders. If the conventional names map cleanly to one
   frontend and one backend, generate a two-component spec with `/api` → backend and
   `/` → frontend.
4. Anything else (both a root `package.json` and a root `requirements.txt`; several candidate
   folders; unknown layout) is **ambiguous**.

## Ambiguity policy (Proposed)
Fail the deploy with a **structured error** that includes a **draft spec**, so a human or agent
can save it and redeploy. Nook does not silently guess a layout.

```json
{
  "error": "ambiguous_project",
  "message": "Found a Node app in ./frontend and a Python app in ./backend, but no nook.yaml.",
  "found": [
    { "dir": "frontend", "runtime": "node",   "signals": ["package.json", "vite"] },
    { "dir": "backend",  "runtime": "python", "signals": ["requirements.txt", "fastapi"] }
  ],
  "suggested_spec": "version: 1\nname: my-app\ncomponents:\n  - name: web\n    type: static\n    dir: frontend\n    ...",
  "next": "Save suggested_spec as nook.yaml (edit if needed) and run the deploy again."
}
```

For interactive humans the CLI/dashboard may render this as a prompt ("single app, or separate
frontend/backend folders?") and write the answer into the spec. Agents (CLI/MCP) get the
structured error.

## Layout policy (Proposed)
Components are located by explicit `dir:` in the spec; conventional folder names are only
*defaults* used by detection. There is no required fixed layout.

## Open questions
- Does detection scan deeper than one subfolder level (monorepos with `apps/*`, `packages/*`)?
- How are monorepo workspaces (npm/pnpm workspaces) handled?
- Whether the CLI prompt for humans ships in v1 or only the structured error.
- Fallback to Container Deploy when no supported runtime is detected.
