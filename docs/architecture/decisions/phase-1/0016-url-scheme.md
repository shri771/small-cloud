# ADR-0016: URL scheme

**Status:** Accepted (`<app>.<team>.<domain>`, on a domain the owner is buying). Custom domains
are Open (Phase 2).

**PRD:** §15 #2, §7.5.

## Context
The PRD proposed `https://<app>.<team>.nook.<tld>` for each app (§7.5).

## Options for the shape
1. Two levels, `<app>.<team>.<domain>`, as proposed.
2. One level, `<app>-<team>.<domain>`, which one wildcard certificate covers.
3. A separate domain for apps, different from the dashboard's domain (ADR-0031).

## Decision
1. Each app's URL has two levels: `https://<app>.<team>.<domain>` (option 1).
2. The owner is buying a domain for app URLs.

## Why
- **It reads the way people think:** the app, then the team it belongs to.
- **Two teams can use the same app name** without clashing, because the team is its own level.
- **It matches the team model.** Every app belongs to a team from Phase 1 (ADR-0017).
- **A team's apps sit under one name,** so one certificate per team covers all of that team's
  apps.

## Consequences
- **Certificates are per team.** A wildcard certificate covers one level, so `*.<domain>` does not
  cover `<app>.<team>.<domain>`. By default each team gets its own wildcard certificate, issued
  automatically when the team is created.
- **Names become part of a URL.** A team name must be unique across Nook, an app name must be
  unique within its team, and both must be valid in a hostname.
- **A domain is needed from Phase 1,** which is why one is being bought now. The product name
  stays "Nook" for v1 (ADR-0009), so the domain may change when the final name is chosen.
- **Apps on sibling subdomains can share cookies** unless the scheme prevents it. That matters
  once app URLs have sign-in, in Phase 2 (ADR-0031).

## Default (the owner can change it)
The domain's DNS is hosted on Amazon Route 53. A wildcard certificate is issued by a DNS check, so
Nook has to be able to change the domain's DNS records automatically, and the host is already on
AWS (ADR-0008).

## Still open
- Custom domains: whether a team can bring its own, and in which plan (Phase 2).

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #2](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [PRD §7.5, URLs, networking and sharing](../../../PRD.md) | The proposed URL pattern `https://<app>.<team>.nook.<tld>`, one URL for the whole app, scale-to-zero, and sharing by a link plus a permission scope. |
| [ADR-0031: Browser-side isolation and user identity](../phase-2/0031-browser-isolation-and-user-identity.md) | Why a sign-in cookie set for the parent domain reaches every app, and two ways to prevent it: a separate auth domain with one cookie per app, or a separate apps domain on the Public Suffix List. It also covers how an app learns who the user is. |
| [ADR-0009: Product name](../phase-4/0009-product-name.md) | The accepted decision to keep the name "Nook" for v1 and choose the final name in Phase 4. It says the name sets the domain in every app URL. |
| [ADR-0010: CLI sign-in and accounts](0010-cli-sign-in-and-accounts.md) | The accepted decisions: sign-in with a Google or Microsoft account, and accounts in which a user creates a team and adds members by email. |
| [ADR-0017: Data model](0017-data-model.md) | The accepted Phase 1 model: the group is called a team, and its admin adds and removes members and creates and deletes apps. |
