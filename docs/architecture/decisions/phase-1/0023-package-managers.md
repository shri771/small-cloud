# ADR-0023: Supported package managers

**Status:** Default for Phase 1 (the simplest option was taken; not reviewed by the owner).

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

## Default (the simplest option; the owner can change it)
npm and pip only (option 1). Another tool works only if the user writes the `install` command and
the tool is in the base image.

Why: these two cover the two supported runtimes, and every extra tool is one more thing to put in
the base images and test.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #31](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [ADR-0013: Base images and `nook-init` delivery](0013-base-images-and-nook-init-delivery.md) | The accepted decisions on base images: a combined Node + Python base for apps with two runtimes, a minimal base for static-only apps, and `nook-init` baked into every image. It leaves open which package managers the bases carry. |
