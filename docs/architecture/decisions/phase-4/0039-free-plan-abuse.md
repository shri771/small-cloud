# ADR-0039: Free-plan abuse

**Status:** Open (no default chosen)

**Needed:** before Phase 4 starts. **PRD:** §15 #26.

## Context
A free plan runs code from anyone who signs up and gives it a public hostname and outbound network
access. The usual misuse of such platforms is crypto mining, sending spam and hosting phishing
pages. The PRD has nothing on it.

## Controls to choose from
- Sign-up only through Google or Microsoft accounts, which the PRD already requires (§7.6).
- CPU caps and scale-to-zero, which make mining unrewarding.
- Egress rules (ADR-0035), which limit spam.
- Public links off by default (§7.6), or not available on the free plan.
- Limits on the number of apps and deploys per account.
- A way to report an app and take it down.
