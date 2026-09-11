# ADR-0019: Detection signals

**Status:** Default for Phase 1 (the simplest option was taken; not reviewed by the owner).

**Needed:** during Phase 1, before auto-detection is built. **PRD:** §15 #32.

## Context
[04-detection-and-ambiguity.md](../../04-detection-and-ambiguity.md) treats the folder names
`frontend/ client/ web/` and `backend/ server/ api/` as a signal by themselves. Its step 2
generates a one-component spec only when "no conventional subfolders exist". An ordinary Express
app that keeps code in `server/` or `api/` therefore becomes "ambiguous".

ADR-0007 has since decided that Nook asks the user about the layout instead of failing. A wrong
signal now costs an unnecessary question, not a failed deploy, and the signals only suggest the
answers.

## Options
1. A folder name counts only when the folder holds its own manifest (`package.json`,
   `requirements.txt` or `pyproject.toml`).
2. Folder names never count. Only manifests and framework hints do.
3. Keep the current rule.

## Related open points in 04
- How the layout question reaches an agent. People get the prompt (ADR-0007).
- Whether a project with no supported runtime falls back to Container Deploy.
- Monorepo depth and workspaces are tracked in ADR-0007.



## Default (the simplest option; the owner can change it)
A folder name counts only when the folder holds its own manifest (option 1).

Why: an ordinary single app that keeps code in `server/` is then detected as one app, and the
layout question (ADR-0007) covers whatever detection cannot tell.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #32](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [04-detection-and-ambiguity.md](../../04-detection-and-ambiguity.md) | The signals detection reads, the proposed four-step algorithm, the accepted layout question, the `ambiguous_project` error as the candidate for agents, and four open questions. |
| [ADR-0007: Layout, ambiguity and components](0007-layout-ambiguity-components.md) | The accepted decisions to ask the user once about the layout and not to cap server components. It leaves open how the question reaches an agent and how workspaces are handled. |
