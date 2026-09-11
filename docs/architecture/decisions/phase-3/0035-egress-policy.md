# ADR-0035: Egress policy

**Status:** Proposed (not confirmed by the owner)

**Needed:** before Phase 3 starts. **PRD:** §15 #6, §9.

## Proposal in the PRD
Outbound traffic from each app is denied by default, with an allowlist as needed. It is enforced
at the host network layer ([05-runtime-hosts.md](../../05-runtime-hosts.md)). PRD §11 defers a UI
for it.

## Context
Most tools call an external API or an LLM (PRD §7.7), so default-deny means almost every app needs
an allowlist entry before it works.

## Options
1. Default-deny with an allowlist in the spec or the CLI, as proposed.
2. Allow the public internet by default and block only private address ranges. Add allowlists
   later.
3. Defer egress rules past v1.

## Needed regardless of the choice
An app VM must not reach the host, other VMs, or the cloud provider's instance-metadata address.
This applies from Phase 1, because the Phase 1 host is a cloud VM (ADR-0008).

Network access for builds is a separate question: open in Phase 1 (ADR-0006), and replaced in
Phase 2 (ADR-0044).
