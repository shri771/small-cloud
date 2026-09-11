# ADR-0029: App deletion and data retention

**Status:** Default for Phase 1 (the simplest option was taken; not reviewed by the owner).

**Needed:** during Phase 1, before stored data is built. **PRD:** §15 #21.

## Context
The Phase 1 CLI can delete an app, but nothing says what deletion removes: the versions and their
images, the app's data, its secrets, its snapshots, and its name in the URL.

## Options
1. Delete everything at once.
2. Mark the app deleted, keep it recoverable for a set period, then remove everything.

## Needed to decide
- How long backups of the data are kept. PRD §7.4 promises backups.
- Whether a deleted app's name can be reused, and by whom.
- Who may delete an app (PRD §7.6 roles).

## Default (the simplest option; the owner can change it)
Deleting an app removes its versions, images, data and secrets at once (option 1). Only the
team's admin can delete an app (ADR-0017), and its name can be used again afterwards.

Why: Phase 1 holds only our own test apps. A recovery period can come when real users arrive.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #21](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [PRD §7.4, Data store](../../../PRD.md) | One SQLite database per app with no setup: created on first deploy, injected as an environment binding, isolated per app and backed up by the platform. It gives no retention period for the backups. |
| [PRD §7.6, Auth and permissions](../../../PRD.md) | Sign-in through Google/Microsoft SSO, the proposed permission scopes, and the proposed roles: Viewer/User (can use the app), Editor (can redeploy) and Owner. It does not say which role can delete an app. |
