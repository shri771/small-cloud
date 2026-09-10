# ADR-0037: Pricing model

**Status:** Open. The PRD has a Proposed pricing shape.

**Needed:** before Phase 4 starts. **PRD:** §15 #8, §5.

## Proposal in the PRD (pricing shape)
- **Free:** a few apps, personal use, Nook subdomain.
- **Team**, per seat per month: unlimited small apps, org SSO, permissions, custom subdomain.
- **Enterprise:** SAML, audit, environment customization, SLAs.

## The open question
Whether Nook sells plans, pay-as-you-go usage, or a hybrid.

1. **Plans.** A fixed price per seat, as the shape above assumes. Predictable for the buyer.
2. **Pay-as-you-go.** Metered compute and storage. Cost follows use, and idle apps cost almost
   nothing.
3. **Hybrid.** A plan with an included allowance, metered beyond it.

## What it decides
Whether always-on or long-warm VMs and CDN serving (PRD §14) are features of a plan or metered
add-ons, and what the limits in ADR-0015 and ADR-0038 look like.
