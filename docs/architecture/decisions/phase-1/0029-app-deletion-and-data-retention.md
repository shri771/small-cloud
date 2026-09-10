# ADR-0029: App deletion and data retention

**Status:** Open (no default chosen)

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
