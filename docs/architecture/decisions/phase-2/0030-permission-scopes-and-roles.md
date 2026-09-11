# ADR-0030: Permission scopes and roles

**Status:** Proposed (not confirmed by the owner)

**Needed:** before Phase 2 starts. **PRD:** §15 #3, §7.6.

## Proposal in the PRD
Scopes per app:
- **Private:** only the builder.
- **Specific people:** named users or emails.
- **Anyone in my org:** any verified member of the builder's email domain.
- **Public link:** anyone with the URL. Off by default.

Roles: Viewer/User (can use the app), Editor (can redeploy) and Owner.

## Open points
- The exact set of scopes and roles in v1.
- Which role can change an app's scope or delete it.
- What "my org" means for a person who signs in with a personal account that has no company
  domain.
- How a team's admin gives members access, and what members can then do. ADR-0017 decided that
  a team is created by its admin, who alone can manage apps in Phase 1, and left member access to
  this phase. The PRD's "anyone in my org" by email domain is reference only (ADR-0018).
- SAML, SCIM and audit logs are deferred to an Enterprise plan (§7.6).
