# ADR-0015: VM size and limits

**Status:** Accepted for Phase 1 (one fixed size for every app). The size values are a Default.
Limits per plan are Open (Phase 4).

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

## Decision
For now every app gets the same fixed VM size (option 1).

## Why
- **It is the least to build.** There is no size field in the spec, no rule for placing VMs of
  different sizes, and one number says how many apps fit on the host.
- **Phase 1 runs only our own apps** (PRD §12), which are small.
- **Sizes by plan need the pricing decision,** which belongs to Phase 4 (ADR-0037).

## Consequences
- An app that needs more than the fixed size fails until the size is raised for every app.
- An app with several server components shares that one size among all its processes, so memory
  is what limits the number of components (ADR-0007).
- The host's memory, minus what a running build takes (ADR-0006), divided by the app size gives
  how many apps can run at once.

## Size values (Default; the owner can change them)
Starting values, to adjust after the M0 spike:

| | Starting value |
|---|---|
| CPU | 1 vCPU |
| Memory | 512 MB |
| Disk | The app's files plus 1 GB of free space |

On an 8 GB host these leave room for about six apps while a build is running.

## Still open
- Limits per plan (Phase 4, ADR-0038).

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #17](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [03-build-pipeline.md](../../03-build-pipeline.md) | The build stages and the two packing commands. It sets the image size to the staging directory plus headroom for logs and temp files, and leaves the exact policy to implementation. |
| [ADR-0037: Pricing model](../phase-4/0037-pricing-model.md) | The PRD's proposed pricing shape (Free, Team per seat, Enterprise) and the open choice between plans, pay-as-you-go and a hybrid. |
| [ADR-0038: Prices and free-plan limits](../phase-4/0038-pricing-specifics.md) | The numbers still open: free-plan limits, the price per seat, and which features are held for Enterprise. |
| [ADR-0008: Host location](0008-host-location.md) | The accepted decision to run the Phase 1 host on an AWS VM with nested virtualization. It names the smallest instance types that work, with 2 vCPUs and 4 or 8 GB, and leaves the instance type open. |
| [ADR-0006: Builder isolation](0006-builder-isolation.md) | The accepted decision to run every build in a throwaway microVM with a time limit and resource limits. It proposes starting values: 10 minutes, 2 vCPUs, 4 GB of memory, 8 GB of disk and one build at a time. |
