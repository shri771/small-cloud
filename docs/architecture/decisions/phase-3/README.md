# Phase 3 decisions: Container Deploy and hardening

Phase 3 builds Container Deploy, the image scan gate, egress policy, base-image patching and a
second host (PRD §12, [PRD.md](../../../PRD.md)). Question numbers refer to PRD §15. All of these
must be made before Phase 3 starts.

| PRD | Decision | Status | Record |
|---|---|---|---|
| #24 | Container Deploy spec, start command and port rule | Open | [ADR-0033](0033-container-deploy-spec-and-start-command.md) |
| #28 | Where the scan step runs | Open | [ADR-0034](0034-scan-step.md) |
| #12 | Whether Dockerfile builds use the same builder VM | Open | [ADR-0006](../phase-1/0006-builder-isolation.md) |
| #6 | Egress policy | Proposed | [ADR-0035](0035-egress-policy.md) |
| #13 | The base-image patch cadence | Open | [ADR-0012](../phase-1/0012-artifact-store-details.md) |
| #25 | Patches for apps that are never redeployed | Open | [ADR-0036](0036-security-patches-for-deployed-apps.md) |

#12 and #13 were first needed in Phase 1, which decided the builder and the artifact store, so
their records are in [phase-1](../phase-1/README.md).
