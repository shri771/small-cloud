# ADR-0024: Background work

**Status:** Default for Phase 1 (the simplest option was taken; not reviewed by the owner).

**Needed:** during Phase 1, before the component model is final. **PRD:** §15 #33.

## Context
Every `server` component must declare a port, so the spec cannot describe a worker that only
processes a queue, or a job that runs on a schedule. Scale-to-zero also pauses an idle VM, which
stops any background process until the next request.

## Options
1. Not in v1. Document it as a limit.
2. A `worker` component type: a process with no port that runs while the VM is awake.
3. Scheduled jobs: the platform wakes the VM on a schedule and calls an HTTP path in the app.
4. Always-on VMs as a paid option (PRD §14), which lets workers and in-app schedulers behave
   normally.

## Default (the simplest option; the owner can change it)
No background work in v1 (option 1). It is documented as a limit.

Why: scale-to-zero would stop a worker anyway, and nothing in Phase 1 depends on one.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #33](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [PRD §14, Future / out of scope](../../../PRD.md) | Ideas kept out of v1. One is always-on or long-warm VMs as an optional paid setting, listed with CDN serving. |
