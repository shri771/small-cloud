# ADR-0008: Where the Firecracker hosts run

**Status:** Accepted for Phase 1 (an AWS VM with nested virtualization). The instance type is a
Default.

**PRD:** §15 #11.

## Context
Firecracker needs KVM. With Nook running its own hosts (ADR-0004), we must decide where they live.
For the current project, the available environments are a small local PC and ordinary cloud VMs
from providers such as AWS, Azure, or Google Cloud. Renting dedicated servers or cloud bare-metal
instances, and acquiring additional hardware, are out of scope.

## Options
- **Small local PC**: run Linux, KVM, and Firecracker directly. Best for development and the first
  M0 spike, but limited in capacity, availability, and public-network reliability.
- **Cloud VM with nested virtualization**: run Nook's Linux host inside a cloud VM, then run KVM
  and Firecracker inside that VM. Easier to provision and expose publicly, but only supported on
  specific instance types and with provider-dependent performance.

## Decision
1. For now the host is a cloud VM with nested virtualization: Linux runs in the cloud VM, and KVM
   and Firecracker run inside it.
2. The provider is AWS.

## Why
- **Nothing else is within reach.** We have no access to expensive hardware and cannot rent a
  whole server. An ordinary cloud VM is the only option that needs neither.
- **The owner has AWS credits.** That is the reason for AWS over the other providers: the host
  costs nothing while the credits last.
- **AWS documents nested KVM on ordinary instances** and charges nothing extra for it (see the
  comparison below).
- **It costs money only while it runs.** A cloud VM is billed by the hour and can be stopped
  between test sessions.
- **It is reachable.** It has a public address and a stable network, which app URLs need. The
  small PC has neither reliably.
- **Storage sits beside it.** Amazon S3 holds the images (ADR-0012).

## Consequences
- **Apps run two virtualization layers deep.** AWS recommends bare metal for work that is
  sensitive to performance or latency. Google states that nested VMs can be 10% or more slower
  for CPU-bound work, and more than that for I/O-bound work. Boot and restore times measured in
  Phase 1 will be worse than on bare metal.
- **Nested KVM on AWS is new and unproven for Firecracker.** AWS added it in February 2026.
  Firecracker's own guide for AWS still uses bare metal only, and its team says "We exclusively
  use .metal instance types". The M0 spike is the first proof that it works for us.
- **Only some instance types work:** M7i, C7i, R7i, M8i, C8i and R8i, their `-flex` variants, and
  a few others. Graviton instances do not.
- **The host stops being free when the credits run out.** A 2 vCPU, 8 GB instance is about
  $0.096 an hour, or about $70 a month if it never stops.
- **Density and cold-start numbers will not carry over** to bare metal. The choice needs
  revisiting before launch; Phase 3 adds more hosts.
- The small PC stays useful for local development.

## Providers compared

| | AWS (chosen) | Google Cloud | Azure |
|---|---|---|---|
| Nested KVM on ordinary VMs | Documented since February 2026, for KVM and Hyper-V | Documented. Linux KVM is the only hypervisor it supports inside a VM | Size pages list "Nested Virtualization: Supported", and link to Hyper-V documentation |
| VM types that work | M7i, C7i, R7i, M8i, C8i, R8i and their `-flex` variants, X8i, I7i. Not Graviton | Intel N1 (Haswell or later) and N2. Not E2, not Arm, not AMD except N4D | Dsv5 confirmed; Dv3 and Ev3 were the first |
| How it is switched on | `--cpu-options "NestedVirtualization=enabled"` | `--enable-nested-virtualization` when the VM is created | No switch found |
| Firecracker's own guide | Uses bare-metal `c5.metal` only | Step-by-step section for a nested VM (`n1-standard-2` or `n2-standard-2`) | The section is a "[TODO]" placeholder |
| Price for 2 vCPUs and 8 GB | `m7i-flex.large`, about $0.096 an hour | `n2-standard-2`, about $0.097 an hour | `Standard_D2s_v5`, about $0.096 an hour |

- The prices come from price-aggregator sites, not the providers' own pages, so check them before
  budgeting.
- **What AWS gives up against Google Cloud:** Firecracker's guide walks through a nested setup on
  Google Cloud, and nested KVM has been documented there for longer.
- **Azure and KVM.** A Microsoft Q&A answer says KVM inside an Azure Linux VM is possible but not
  officially supported. No Microsoft page was found that documents it.
- **DigitalOcean** was also checked. It has no official statement on nested virtualization, and
  community reports conflict.

## Starting point on AWS
- `m7i-flex.large` (2 vCPUs, 8 GB) and `c7i-flex.large` (2 vCPUs, 4 GB) are the smallest types
  that support nested virtualization. Both are Free Tier eligible for AWS accounts created on or
  after 15 July 2025. Whether the owner's credits cover them depends on the account.
- Nested virtualization is off by default. It is enabled when the instance is launched, or later
  while the instance is stopped.
- To list the types that support it in a region:
  `aws ec2 describe-instance-types --filters "Name=processor-info.supported-features,Values=nested-virtualization"`

## Default (the owner can change it)
The host is one `m7i-flex.large` (2 vCPUs, 8 GB), in the AWS region nearest the owner that offers
nested virtualization on it. The M0 spike runs directly on that instance. It is the smallest type
with enough memory for a build and a few apps at once.

## Still open
- Whether Firecracker snapshots behave on the chosen instance. Phase 2 depends on them (ADR-0032).

## What to check on the chosen instance
`/dev/kvm` exists and is usable; Firecracker boots a guest; boot time for a small app. The M0
spike should prove: build `app.img` → store → boot on a Nook host → URL.

## Sources
- [AWS: Use nested virtualization to run hypervisors in Amazon EC2 instances](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/amazon-ec2-nested-virtualization.html)
- [AWS: EC2 supports nested virtualization on virtual instances (February 2026)](https://aws.amazon.com/about-aws/whats-new/2026/02/amazon-ec2-nested-virtualization-on-virtual)
- [AWS: Track your Free Tier usage for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html)
- [Google Cloud: About nested virtualization](https://docs.cloud.google.com/compute/docs/instances/nested-virtualization/overview)
- [Azure: Dsv5 size series](https://learn.microsoft.com/en-us/azure/virtual-machines/sizes/general-purpose/dsv5-series)
- [Microsoft Q&A: nested VMs with KVM in Azure](https://learn.microsoft.com/en-us/answers/a/1845089)
- [Firecracker: dev-machine-setup.md](https://github.com/firecracker-microvm/firecracker/blob/main/docs/dev-machine-setup.md)
- [Firecracker: getting-started.md](https://github.com/firecracker-microvm/firecracker/blob/main/docs/getting-started.md)
- [DigitalOcean community: nested KVM](https://www.digitalocean.com/community/questions/does-digitalocean-support-nested-kvm-now)
- Prices: [m7i-flex.large](https://instances.vantage.sh/aws/ec2/m7i-flex.large), [n2-standard-2](https://www.economize.cloud/resources/gcp/pricing/compute-engine/n2-standard-2/), [Standard_D2s_v5](https://www.azurespeed.com/AzureVmPricing/Standard_D2s_v5)
