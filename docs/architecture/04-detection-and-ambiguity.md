# 04 — Detection and ambiguity policy

Status: the layout question and the absence of a cap on server components are **Accepted**
(ADR-0007). The detection algorithm and its signals are a **Default** (ADR-0019).

## Goal
A user (or their agent) should be able to deploy a folder without writing a spec. Detection
produces a spec; if it cannot do so reliably, Nook asks the user rather than guess.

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

## Layout question (Accepted)
Nook asks the user about the layout. It does not fail and it does not guess (ADR-0007).

1. Is this project a single folder, or does it have subfolders?
2. If it has subfolders: which component lives in which folder?

The answers are saved in the app spec as each component's `dir:`, so a project is asked once.
Detection can suggest the answers, so that the user only confirms them.

By default Nook asks only when the algorithm above ends in "ambiguous", so a simple app deploys
without any question.

### When nobody can answer (Default)
A prompt needs a person at a terminal. An agent that runs the CLI or calls the MCP tool cannot
answer one. By default the deploy then returns the same questions as a **structured error** that
includes a **draft spec**, which the agent saves before it deploys again.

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

## Layout policy (Accepted)
Components are located by explicit `dir:` in the spec; conventional folder names are only
*suggestions* used by detection. There is no required fixed layout, and v1 does not cap the number
of server components (ADR-0007).

## Open questions
- Does detection scan deeper than one subfolder level (monorepos with `apps/*`, `packages/*`)?
  This matters less now, because the user can name a folder at any depth.
- How are monorepo workspaces (npm/pnpm workspaces) handled?
- Fallback to Container Deploy when no supported runtime is detected.
