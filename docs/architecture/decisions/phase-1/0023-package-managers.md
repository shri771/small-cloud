# ADR-0023: Supported package managers

**Status:** Open (no default chosen)

**Needed:** during Phase 1, before auto-detection is built. **PRD:** §15 #31.

## Context
The docs define install commands only for npm (`npm ci`) and for pip with `requirements.txt`.
Detection also accepts `pyproject.toml` as a Python signal, but no install command exists for it.
Projects that use pnpm, yarn, uv or Poetry have no path.

## Options
1. v1 supports npm and pip only. Another tool works only if the user writes `install` in the spec
   and the tool is present in the base image.
2. Detect the tool from its lockfile (`pnpm-lock.yaml`, `yarn.lock`, `uv.lock`, `poetry.lock`)
   and ship those tools in the base images.

## Needed to decide
Which tools the base images carry (ADR-0013), and what detection does when it meets a lockfile it
does not support.
