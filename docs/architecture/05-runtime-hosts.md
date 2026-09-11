# 05 — Runtime: Nook-run Firecracker hosts

Status: self-run Firecracker hosts **Accepted** (ADR-0004). For Phase 1 the host is an AWS VM
with nested virtualization (ADR-0008, **Accepted**); the instance type and region are **Open**. Sections marked *(Proposed)* are design sketches, not decisions.

## Why Nook runs its own hosts
Nook stores a raw ext4 `app.img` and boots it with its own kernel and `nook-init`. That requires
controlling the Firecracker configuration, which a managed platform that only accepts container
images would not allow. The cost: Nook now operates the hypervisor layer.

## What Nook now owns
| Area | Responsibility |
|---|---|
| Host fleet | KVM-capable machines, OS patching, capacity, replacement |
| Host agent | Per-host daemon: start/stop/restore VMs, report health |
| Kernel + init | Build, version and ship the guest kernel and `nook-init` |
| Networking | Per-VM tap device, IP allocation, isolation between VMs, egress policy |
| Snapshots | Create, store and restore VM snapshots for scale-to-zero |
| Image cache | Fetch `app.img` from the artifact store, cache on the host, copy-on-write per VM |
| Scheduling | Place VMs on hosts by capacity and image locality |

## Booting an app VM *(Proposed)*
1. Scheduler picks a host; host agent ensures the app's `app.img` is cached locally.
2. Create a per-VM writable copy-on-write overlay of the image (the stored image stays immutable).
3. Start Firecracker under the **jailer** with: Nook's kernel; the overlay as `/dev/vda`;
   the app's data disk as a second drive (ADR-0025); boot args
   `root=/dev/vda rw init=/sbin/nook-init`; a tap network device.
4. `nook-init` mounts pseudo filesystems, mounts the data disk at `/data`, configures networking,
   injects env/secrets and the SQLite binding, starts the app processes, and starts the in-VM
   proxy.
5. Router forwards requests to the VM's single port.

## Scale to zero *(Proposed)*
- After an idle timeout, host agent pauses the VM and writes a **snapshot** (memory + device
  state) to the user artifact store or local disk.
- The next request restores the snapshot (target: sub-second) instead of cold-booting.
- Snapshots are tied to the exact image version; a new deploy invalidates them.
- Idle timeout and always-on behaviour are future paid levers (PRD §14).

## Security
Firecracker + jailer + seccomp contain the VMM (PRD §9). Each tenant's image and snapshots live in
their own artifact namespace. Egress policy is enforced at the host network layer (default-deny is
**Open**, PRD §15 #6).

## Open questions
- Hosting: the AWS instance type and region (ADR-0008).
- Snapshot storage: local disk vs object store, and restore latency targets.
- Host fleet size for M0 and how many apps per host.
- Redefinition of the M0 spike now that Fly Machines is not the host.
