# ADR-0008: Where the Firecracker hosts run

**Status:** Open (no default chosen)

## Context
Firecracker needs KVM. With Nook running its own hosts (ADR-0004), we must decide where they live.
For the current project, the available environments are a small local PC and ordinary cloud VMs
from providers such as AWS, Azure, or Google Cloud. Renting dedicated servers or cloud bare-metal
instances, and acquiring additional hardware, are out of scope.

## Options to evaluate
- **Small local PC**: run Linux, KVM, and Firecracker directly. Best for development and the first
  M0 spike, but limited in capacity, availability, and public-network reliability.
- **Cloud VM with nested virtualization**: run Nook's Linux host inside a cloud VM, then run KVM
  and Firecracker inside that VM. Easier to provision and expose publicly, but only supported on
  specific instance types and with provider-dependent performance.

## Needed to decide
For each candidate cloud provider, verify that the selected VM exposes usable KVM (`/dev/kvm`) and
supports the required nested-virtualization features. Compare cost, expected app density, network
reachability, storage, and availability against the small PC. The M0 spike should prove:
build `app.img` → store → boot on a Nook host → URL.


