# Phase 2 decisions: Sharing

Phase 2 builds SSO in front of every app URL, permissions, the dashboard with drag-and-drop
upload, scale-to-zero, and a controlled network path for builds (PRD §12,
[PRD.md](../../../PRD.md)). Question numbers refer to PRD §15. All of these must be made before
Phase 2 starts.

| PRD | Decision | Status | Record |
|---|---|---|---|
| #3 | Roles and permission scopes, and how a team's admin gives members access | Proposed | [ADR-0030](0030-permission-scopes-and-roles.md) |
| #2 | Custom domains | Open | [ADR-0016](../phase-1/0016-url-scheme.md) |
| #22 | Browser-side isolation between apps, and passing the user's identity to the app | Open | [ADR-0031](0031-browser-isolation-and-user-identity.md) |
| #4 | What Phase 2 adds to the data model | Open | [ADR-0017](../phase-1/0017-data-model.md) |
| #23 | Snapshots: storage, what invalidates one, and whether to start with stop-and-cold-boot | Open | [ADR-0032](0032-snapshots-and-scale-to-zero.md) |
| #34 | Network access for builds, which replaces the open internet access of Phase 1 | Open | [ADR-0044](0044-network-access-for-builds.md) |

#2 and #4 were first needed in Phase 1, which decided the URL shape and the team model, so their
records are in [phase-1](../phase-1/README.md).
