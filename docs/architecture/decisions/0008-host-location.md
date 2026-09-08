# ADR-0008: Where the Firecracker hosts run

**Status:** Open (no default chosen)

## Context
Firecracker needs KVM. With Nook running its own hosts (ADR-0004), we must decide where they live.

## Options to evaluate
- **Bare-metal servers** from a hosting provider: full KVM, best performance and density, more
  procurement and ops work.
- **Cloud VM instances with nested virtualization**: easier to start, performance and availability
  vary by provider.
- **Cloud bare-metal instances**: KVM without nested virtualization, higher cost than commodity
  bare metal.
- Own hardware / on-prem: relevant to the future enterprise story (PRD §14).

## Needed to decide
Expected app density per host, budget, regions, ops capacity, and the redefined M0 spike
(prove: build `app.img` → store → boot on a Nook host → URL).
