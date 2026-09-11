# ADR-0017: Data model

**Status:** Accepted for Phase 1 (teams with an admin). What Phase 2 adds is Open.

**PRD:** §15 #4, §8.4.

## Context
The PRD listed these core entities (§8.4): `User`, `Org` (by SSO domain), `Team`, `App`,
`Deployment`, `Runtime/Machine`, `DataStore`, `Secret`, `Permission`, `Membership`. ADR-0010
decided that a user signs in with a Google or Microsoft account and creates a group to which
members are added by email.

## Decision
The model is simplified:
1. **The group is called a team,** not an org.
2. **A team has an admin.** The admin can add members, remove members, and create and delete
   apps. The person who creates a team is its admin.
3. **Giving other members access comes in a later phase.** The admin will be able to do it; it is
   not part of Phase 1.

The entities Phase 1 needs are `User`, `Team`, `Membership`, `App` and `Version`. Each deploy adds
a version with its image digest, spec hash and status, as
[01-components.md](../../01-components.md) describes for the metadata database.

## Why
- **One role is the least to design.** With an admin who can do everything, Phase 1 needs no
  permission rules and no checks beyond "is this person the team's admin".
- **Teams still keep people apart,** which is what Phase 1 has to prove (PRD §12).
- **One word everywhere.** The URL already says `<team>` (ADR-0016) and the PRD's audience is
  small teams (§4), so "team" replaces "org".
- **Member access needs roles and scopes,** and those are Phase 2's work (ADR-0030).

## Consequences
- In Phase 1 only a team's admin can deploy, update or delete its apps. Members are recorded but
  cannot do anything yet.
- ADR-0010 said "orgs"; they are teams now.
- The PRD's longer entity list and its "org by email domain" are reference only (ADR-0018). A
  team is what its admin creates.
- "Version" is the one name for what §8.4 calls `Deployment`.

## Still open
- How the admin gives members access, and what members can then do (Phase 2, ADR-0030).
- Which entities Phase 2 adds.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #4](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [PRD §8.4, Data model](../../../PRD.md) | One line that lists the proposed entities. It gives no fields and no relationships. |
| [01-components.md](../../01-components.md) | The component diagram and a description of each part. Its control-plane section describes the version and metadata database: apps, versions (image digest, spec hash, status) and host inventory. |
| [PRD §7.3.1, Updating a deployed app](../../../PRD.md) | The proposed update flow. It says every deploy creates a new numbered "version" (rootfs plus config) that is never edited in place. |
| [ADR-0030: Permission scopes and roles](../phase-2/0030-permission-scopes-and-roles.md) | The proposed scopes (private, specific people, anyone in my org, public link) and roles (Viewer/User, Editor, Owner), with their open points. |
| [ADR-0010: CLI sign-in and accounts](0010-cli-sign-in-and-accounts.md) | The accepted decisions: sign-in with a Google or Microsoft account, and accounts in which a user creates a team and adds members by email. |
| [ADR-0016: URL scheme](0016-url-scheme.md) | The accepted URL shape, `<app>.<team>.<domain>`. |
| [ADR-0018: Phase plan](0018-phase-plan.md) | The accepted phase plan, and the rule that decision records come before the PRD. |
