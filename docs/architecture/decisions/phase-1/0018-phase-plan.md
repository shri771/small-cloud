# ADR-0018: Phase plan

**Status:** Proposed (not confirmed by the owner). Phase 0, the outline of Phase 1 and the merge
of the CLI and Source Deploy work into one phase came from the owner.

**Needed:** before Phase 1 starts. **PRD:** §12.

## Proposal in the PRD

| Phase | Builds |
|---|---|
| 0 — Docs | The PRD and architecture docs |
| 1 — CLI and Source Deploy | Cloud host, M0 spike, CLI, separate users, full Source Deploy |
| 2 — Sharing | SSO on app URLs, permissions, dashboard, scale-to-zero |
| 3 — Container Deploy and hardening | Container Deploy, scan gate, isolated builds, egress policy, patching |
| 4 — Launch | Plans and billing, abuse controls, MCP tool, open-source release, beta |

## Open points
- The content and order of Phases 2 to 4.
- "Users kept apart" in Phase 1 is written as separate accounts (ADR-0010). The owner has not
  confirmed that reading.
- App URLs have no sign-in until Phase 2, so Phase 1 is limited to our own testing.
- The MCP deploy tool is in Phase 4, although the PRD calls agent-native deploy the primary input
  (§7.3).
