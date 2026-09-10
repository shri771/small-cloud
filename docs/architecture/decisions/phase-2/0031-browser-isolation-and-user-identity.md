# ADR-0031: Browser-side isolation and user identity

**Status:** Open (no default chosen)

**Needed:** before Phase 2 starts. **PRD:** §15 #22, §7.5, §7.6, §9.

## Context
Every app is a subdomain of one domain and runs code Nook does not trust. The platform router
checks sign-in before a request reaches the app (PRD §7.1). The security model (§9) does not say
where the sign-in cookie lives, and no doc says how an app learns who the user is.

- A cookie set for the parent domain is sent to every app. One app could read it, or overwrite it
  for another app.
- A wildcard certificate covers one label, which affects the URL scheme (ADR-0016).

## Options for isolation
1. Sign-in happens on a separate auth domain. Each app gets its own session cookie, limited to
   that app's hostname.
2. Apps live on a different domain from the dashboard, and that domain is added to the Public
   Suffix List so that browsers treat each app as a separate site.

The two can be combined.

## Options for passing identity
1. The router adds headers with the user's ID and email to each request, and removes any such
   headers sent by the client. The app trusts them because only the router can reach the VM.
2. The router adds a signed token that the app can verify.
3. Either of these, wrapped in an SDK helper.
