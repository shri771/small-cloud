# Phase 2 decisions: Sharing

Phase 2 builds SSO in front of every app URL, permissions, the dashboard with drag-and-drop
upload, and scale-to-zero (PRD §12, [PRD.md](../../../PRD.md)). Question numbers refer to PRD §15.
All of these must be made before Phase 2 starts.

| PRD | Decision | Status | Record |
|---|---|---|---|
| #3 | Roles and permission scopes | Proposed | [ADR-0030](0030-permission-scopes-and-roles.md) |
| #2 | The final URL scheme and custom domains | Proposed | [ADR-0016](../phase-1/0016-url-scheme.md) |
| #22 | Browser-side isolation between apps, and passing the user's identity to the app | Open | [ADR-0031](0031-browser-isolation-and-user-identity.md) |
| #4 | The full data model | Proposed | [ADR-0017](../phase-1/0017-data-model.md) |
| #23 | Snapshots: storage, what invalidates one, and whether to start with stop-and-cold-boot | Open | [ADR-0032](0032-snapshots-and-scale-to-zero.md) |

#2 and #4 are first needed in Phase 1, where their minimum form is decided, so their records are
in [phase-1](../phase-1/README.md).
