# ADR-0010: CLI sign-in and accounts

**Status:** Open (no default chosen)

**Needed:** before Phase 1 starts. **PRD:** §15 #16.

## Context
Phase 1 has a CLI and no dashboard, and it must keep users apart: every app has an owner, and a
user can list and change only their own apps (PRD §12). The CLI therefore needs a way to sign in.
The PRD locks Google/Microsoft SSO as the product's identity (§7.6), but SSO in front of app URLs
is built in Phase 2.

## Options
1. **Google/Microsoft sign-in from the start.** The CLI opens a browser, the user signs in, and
   the CLI stores a token. Phase 1 accounts are the same identities Phase 2 uses, so nothing has
   to be migrated. It is the most work in Phase 1.
2. **API tokens created by an admin command.** The simplest to build, with no browser flow.
   Accounts have to be linked to SSO identities in Phase 2.
3. **Email with a one-time code.** No dependence on Google or Microsoft in Phase 1, but it is a
   second identity system to build and later retire.

## Needed to decide
- Whether anyone outside the project signs in during Phase 1. PRD §12 says Phase 1 is for our own
  testing.
- The minimum account model: a user who owns apps. Orgs and teams arrive with the data model
  (ADR-0017).
- Whether "users kept apart" in Phase 1 means separate accounts, as written here. The owner has
  not confirmed that reading (ADR-0018).
