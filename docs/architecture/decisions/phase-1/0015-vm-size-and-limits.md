# ADR-0015: VM size and limits

**Status:** Open (no default chosen)

**Needed:** before Phase 1 starts (one default size) and before Phase 4 starts (limits per plan).
**PRD:** §15 #17.

## Context
No doc says how much CPU, memory and disk an app's VM gets.
[03-build-pipeline.md](../../03-build-pipeline.md) sizes `app.img` as the staging directory plus
headroom and leaves the policy open. Phase 1 needs one default to boot anything. Limits per plan
belong with pricing.

## Options
1. One fixed size for every app in Phase 1.
2. A size declared in the spec, up to a cap.
3. Sizes set by plan in Phase 4 (ADR-0037, ADR-0038).

## Needed to decide
- The default vCPU count, memory and disk headroom.
- How many app VMs one host is expected to hold (ADR-0008).
- Limits for builds: time, CPU and memory (ADR-0006).
