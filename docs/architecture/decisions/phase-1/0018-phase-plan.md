# ADR-0018: Phase plan

**Status:** Accepted.

**PRD:** §12.

## Context
The project and its decisions were split into phases (PRD §12). Phase 0, the outline of Phase 1
and the merge of the CLI and Source Deploy work into one phase came from the owner; the rest was a
proposal.

| Phase | Builds |
|---|---|
| 0 — Docs | The PRD and architecture docs |
| 1 — CLI and Source Deploy | Cloud host, M0 spike, CLI, accounts with teams, builds in a microVM, full Source Deploy |
| 2 — Sharing | SSO on app URLs, member access and permissions, dashboard, scale-to-zero, a controlled network path for builds |
| 3 — Container Deploy and hardening | Container Deploy, scan gate, egress policy, patching |
| 4 — Launch | Plans and billing, abuse controls, MCP tool, open-source release, beta |

## Decision
1. The project follows this phase plan.
2. What was decided in discussion and written in the decision records comes first. The PRD is a
   reference guide, and the project does not rely on it alone.

## Why
- **The plan gives the work an order** and says which decisions each phase waits for.
- **The decision records are newer than the PRD.** The PRD was written first, and later decisions
  changed parts of it: the host, the build model and the team model.
- **One place has to win.** When two documents disagree, saying in advance which one is right
  ends the question.

## Consequences
- Where the PRD and a decision record disagree, the record is right. The PRD may lag behind.
- A `[LOCKED]` tag in the PRD does not outrank a decision record.
- Points that were open only because a decision differed from the PRD are closed in favour of the
  decision, such as how a team is defined (ADR-0017).
- App URLs have no sign-in until Phase 2, so Phase 1 is limited to our own testing.
- The MCP deploy tool is in Phase 4, although the PRD calls agent-native deploy the primary input
  (§7.3).

## Still open
Nothing. A later phase can still be changed by a new decision.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §12, Phases](../../../PRD.md) | The full plan: the phase table, and for each phase what it builds and the decisions it needs, listed by question number. |
| [ADR-0010: CLI sign-in and accounts](0010-cli-sign-in-and-accounts.md) | The accepted decisions: sign-in with a Google or Microsoft account from the start, and accounts in which a user creates a team and adds members by email. |
| [PRD §7.3, Deploy input methods](../../../PRD.md) | The two deploy inputs: the agent-native CLI/MCP tool as the primary one and drag-and-drop upload as the secondary one. Git-push deploy and a browser editor are deferred. |
| [ADR-0017: Data model](0017-data-model.md) | The accepted Phase 1 model: the group is called a team, and its admin adds and removes members and creates and deletes apps. |
