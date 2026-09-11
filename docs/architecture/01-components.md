# 01 — Components

Expanded version of PRD §8.1. Status of the hosting model: **Accepted** (ADR-0004). Items marked
*(Open)* are not yet decided.

```
 Builder/Agent (CLI, MCP)  ─┐
 Drag-and-drop upload      ─┼─►  Product surface (TypeScript)
                            │    Dashboard · CLI/SDK · REST API
                            ▼
 ┌────────────────────────────────────────────────────────────────────────┐
 │ Control plane (Go)                                                       │
 │  Deploy orchestrator   Build coordinator    Scheduler / placement        │
 │  Router / gateway      Auth / permissions   Data provisioning            │
 │  Version & metadata DB (apps, versions, hosts, secrets refs)             │
 └───────┬───────────────────────────┬───────────────────────────┬─────────┘
         │ build jobs                │ store / fetch              │ start / stop / restore
         ▼                           ▼                            ▼
 ┌───────────────┐   ┌──────────────────────────┐   ┌───────────────────────────┐
 │ Builder fleet │   │ Artifact stores (S3-style)│   │ Host fleet (Nook-run)      │
 │ sandboxed,    │──►│ internal: bases, builder, │──►│ Host agent                 │
 │ ephemeral     │   │   kernel, nook-init       │   │ Firecracker + jailer       │
 │ one microVM   │   │ user: app.img per version │   │ local image cache          │
 │ per build     │   │ snapshots                 │   │ per-VM network (tap)       │
 └───────┬───────┘   └──────────────────────────┘   └───────────┬───────────────┘
         │ scan                                                  │ one microVM per app
         ▼                                                       ▼
   Scanner (Trivy/Grype-class)                       app.img · nook-init · proxy · app processes
                                                      SQLite-per-app binding · secrets
```

## Components

### Product surface (TypeScript)
React dashboard, CLI + SDK, public REST API, MCP deploy tool. Talks only to the control plane API.

### Control plane (Go)
- **Deploy orchestrator:** owns the lifecycle of a deploy (upload → detect/spec → build → scan →
  store → release). Creates a new immutable **version** per deploy (PRD §7.3.1).
- **Build coordinator:** schedules build jobs on the builder fleet, collects the resulting image,
  triggers the scan, and pushes the image to the user artifact store. **Builders never hold store
  credentials.**
- **Scheduler / placement:** picks a host for each app VM (capacity, locality to the artifact).
- **Router / gateway:** terminates TLS, checks auth, wakes the app VM if asleep, forwards to the
  VM's single port.
- **Auth / permissions:** SSO (Google/Microsoft), org-scoped sharing (PRD §7.6).
- **Data provisioning:** creates each app's data disk, which holds its SQLite database and
  survives updates, and injects the binding (ADR-0025).
- **Version & metadata DB:** apps, versions (image digest, spec hash, status), host inventory.

### Builder fleet
Runs untrusted build steps (`npm ci`, `pip install`, user `build` commands). Takes source + spec
+ base image, produces `app.img`. Each build runs in its own throwaway Firecracker microVM, with
a time limit and resource limits (ADR-0006, **Accepted**).

### Artifact stores
S3-style object storage with a logical split (ADR-0005):
- **Internal:** base images, builder image, kernel, `nook-init`/proxy binary. Written only by
  Nook's CI. Read-only to builders and hosts. The `nook-init` binary is an input for building
  base images: it is baked into every base image, and so into every `app.img` (ADR-0013). Hosts
  read only the kernel from this store.
- **User:** `app.img` per app version plus VM snapshots, namespaced per team/app. Written only by
  the control plane. Tenants never read each other's namespaces.

### Scanner
Vulnerability scan of every image before it is allowed to run (PRD §9).

### Host fleet (Nook-run)
KVM-capable machines. For Phase 1 the host is an AWS VM with nested virtualization (ADR-0008).
Each runs a **host agent** that
launches Firecracker under the **jailer**, wires networking, caches images locally, and
snapshots/restores VMs. See [05-runtime-hosts.md](05-runtime-hosts.md).

### Inside every app VM
`nook-init` (PID 1) → starts the app's processes → in-VM reverse proxy routes by path
(PRD §7.1 request flow).

## Trust boundaries

| Boundary | Rule |
|---|---|
| User code ↔ host | Firecracker microVM + jailer + seccomp |
| Builder ↔ everything | Untrusted; no store credentials; no internal network; destroyed after the job |
| Tenant ↔ tenant | Separate VMs, separate artifact namespaces, separate SQLite stores |
| Internet ↔ app | Always through the router (auth first) |
