# ADR-0010: CLI sign-in and accounts

**Status:** Accepted. Google sign-in comes first, as a Default.

**PRD:** §15 #16.

## Context
Phase 1 has a CLI and no dashboard, and it must keep users apart (PRD §12). The CLI therefore
needs a way to sign in. The PRD locks Google/Microsoft SSO as the product's identity (§7.6), but
SSO in front of app URLs is built in Phase 2.

## Options
1. **Google/Microsoft sign-in from the start.** The CLI opens a browser, the user signs in, and
   the CLI stores a token. Phase 1 accounts are the same identities Phase 2 uses, so nothing has
   to be migrated. It is the most work in Phase 1.
2. **API tokens created by an admin command.** The simplest to build, with no browser flow.
   Accounts have to be linked to SSO identities in Phase 2.
3. **Email with a one-time code.** No dependence on Google or Microsoft in Phase 1, but it is a
   second identity system to build and later retire.

## Decision
1. **Sign-in uses Google or Microsoft accounts from the start** (option 1). The CLI opens a
   browser, the user signs in, and the CLI stores a token.
2. **Account model.** A user creates an account. In that account the user can create teams and
   add members to a team by email address. ADR-0017 later named the group a team (the note said
   "org") and set out what its admin can do.

## Why
- **The same identities carry into Phase 2.** Phase 2 puts Google/Microsoft SSO in front of app
  URLs (§7.6). Signing in the same way now means no accounts to link or migrate later.
- **Nothing to store or send.** There are no passwords and no one-time codes to keep, deliver or
  secure. Google and Microsoft do that work.
- **Adding a member by email is safe** because sign-in proves the person owns that address.
- **Apps belong to a team from the first day.** The PRD's audience is small teams (§4). If apps
  belonged to one person in Phase 1, they would have to be moved into teams later.
- **Options 2 and 3 are less work now but build something to throw away:** tokens that later need
  linking, or a second identity system to retire.

## Consequences
- **Phase 1 carries the most sign-in work:** registering Nook with Google and Microsoft, a browser
  flow started from the CLI, and storing and refreshing the token.
- **Phase 1 depends on Google's and Microsoft's sign-in services.**
- **The minimum data model grows** from user, app and version to user, team, membership, app and
  version (ADR-0017).
- **"Users kept apart" now means teams kept apart.** People outside a team cannot see or change
  its apps (PRD §12).
- **In Phase 1 only a team's admin can deploy and delete apps.** Giving members access comes in
  a later phase (ADR-0017).
- **The PRD's "org by email domain" is reference only.** A team is what its admin creates
  (ADR-0017, ADR-0018).

## Default (the owner can change it)
Phase 1 starts with Google sign-in, and Microsoft sign-in is added after it. Option 1 names both,
and the owner's example mentions a Google email address; one provider is the least to set up.

## Still open
- How members get access to a team's apps (Phase 2, ADR-0030).
