# ADR-0016: URL scheme

**Status:** Proposed (not confirmed by the owner)

**Needed:** before Phase 1 starts (minimum form) and before Phase 2 starts (final scheme, custom
domains). **PRD:** §15 #2, §7.5.

## Proposal in the PRD
Each app gets `https://<app>.<team>.nook.<tld>`.

## Open points
- **Phase 1 has no teams.** The minimum form needs a rule for the name, for example
  `<app>.<domain>`, and a rule for two users who pick the same app name.
- **Certificates.** A wildcard certificate covers one label. `*.nook.<tld>` does not cover
  `<app>.<team>.nook.<tld>`. Two-level names need a wildcard certificate per team or a certificate
  per app.
- **Isolation between apps.** Apps on sibling subdomains can share cookies unless the scheme
  prevents it (ADR-0031).
- **Custom domains.** Whether a team can bring its own domain, and in which plan.
- **Domain.** It follows the product name (ADR-0009).

## Options for the shape
1. Two levels, `<app>.<team>.<domain>`, as proposed.
2. One level, `<app>-<team>.<domain>`, which one wildcard certificate covers.
3. A separate domain for apps, different from the dashboard's domain (ADR-0031).
