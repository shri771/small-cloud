# Nook — Product Requirements Document

> **A cloud for small software.** Deploy and share bespoke, agent-built internal tools as easily as sharing a Google Doc.

- **Status:** Draft v0.1
- **Last updated:** 2026-12-03
- **Owner:** Shrikant Shingare

---

## 0. How to read this document

Every item below is tagged:

- **[LOCKED]** — a decision explicitly made and approved. Do not change without a new decision.
- **[PROPOSED]** — my recommendation, awaiting your sign-off. Nothing here is final.
- **[OPEN]** — an unresolved question captured for a future decision.

I did not decide anything on my own. All **[LOCKED]** items came from your answers; everything else is flagged for you.

---

## 1. Summary

**Nook** is a cloud purpose-built for *small software* — purpose-built tools that will only ever have one or a small handful of users. Agents (Claude Code, v0, etc.) have made such tools cheap to *build*; Nook makes them trivial to *deploy and share*.

Incumbent clouds (AWS, Azure) were designed for big software that scales to many users at the cost of enormous complexity. Nook deletes that complexity for the small-software case: a builder points an agent (or drags a folder) at Nook, and gets back a shareable URL that their colleagues — technical or not — can open, log into, and use.

Under the hood, every app runs in its own **Firecracker microVM** (hardware-strength isolation), so non-technical people can safely share arbitrary, agent-generated code across a company.

---

## 2. Background & motivation

Distilled from the "A Cloud for Small Software" thesis:

- **Small software is now easy to build, but still hard to deploy and share.** The bottleneck moved from creation to distribution.
- **There is unlimited demand for bespoke team tools** — running workflows, tracking important numbers, managing sprints, sharing prototypes. Every team does things differently.
- **The incumbent clouds are the wrong shape.** They optimize for scale-to-many-users and pay for it in complexity. Small software never needs that scale, so most of the complexity can be deleted.
- **The hard problems that remain:** (a) every company wants to customize the environment the software runs in; (b) auth and permissions; (c) letting *non-technical* users share arbitrary code *securely*.
- **The north star:** small software should be as easy to share with colleagues as a Google Doc.

---

## 3. Goals & non-goals

### 3.1 Goals

1. **Delete deployment complexity** for small software: source → live URL in one step, zero infra config.
2. **Make sharing Google-Doc-simple**: a link + org-scoped permissions.
3. **Run arbitrary, untrusted, agent-generated code safely** via per-app microVM isolation.
4. **Serve both technical builders and non-technical colleagues** from one product.
5. **Support environment customization** for the apps that need it (Container Deploy).
6. **Be agent-native**: the primary deploy path is "the agent deploys for you."

### 3.2 Non-goals (for now)

- Not a platform for **big, high-scale, many-user software** — that's AWS/Azure's job.
- Not a **general-purpose Kubernetes/PaaS** — no cluster management surfaced to users.
- Not an **IDE / code-generation product** — Nook deploys and shares; agents build.
- Not **on-prem / bring-your-own-cluster** in v1 (see §14 Future).

---

## 4. Target audience & personas — [LOCKED]

**Primary market:** small teams inside companies (startups first, departments of larger companies later).

| Persona | Who | Technical level | Need |
|---|---|---|---|
| **The Builder** (wedge) | Founder, PM, ops lead, or a single engineer on a team | Semi-technical → technical; already builds with agents | "I built a tool with my agent — now get it to my teammates without fighting a cloud." |
| **The Colleague** (end-state) | Anyone the builder shares with | Often **non-technical** | "Open a link, log in, use the tool." |
| **The Admin** (later) | Team/org owner | Varies | "Control who can deploy and who can access what." |

**Adoption motion:** bottom-up, self-serve. The Builder brings Nook into the org; usage spreads to Colleagues; Admin/governance features monetize and retain.

---

## 5. Business model — [LOCKED]

**Open-core SaaS (YC-shaped).**

- **Hosted, multi-tenant SaaS** is the business — this is what a non-technical, Google-Doc-style audience requires (they will never self-host).
- **Open-source wedge**: open-source the **CLI, SDK, and runtime conventions** to win developer trust and drive bottom-up adoption.
- **Monetize the hosted platform** + team/enterprise features: SSO, permissions/governance, audit logs, custom environments, higher limits, private networking.

**[PROPOSED] Pricing shape** (needs your sign-off — see §13):
- **Free**: a few apps, personal use, Nook subdomain.
- **Team** (per-seat, per-month): unlimited small apps, org SSO, permissions, custom subdomain.
- **Enterprise**: SAML, audit, environment customization, SLAs.

---

## 6. Product overview — the two deploy paths — [LOCKED]

Both deploy paths **collapse onto the same runtime**: "a root filesystem booted in a Firecracker microVM." They differ only in *who builds that filesystem*.

| | **Source Deploy (default)** | **Container Deploy — bring your own container (advanced)** |
|---|---|---|
| Who it's for | Everyone (90% case) | Technical builders needing a custom environment |
| Input | App source (files/repo) | Dockerfile-from-source **or** prebuilt image |
| Stack | Auto-detected (TS/JS, Python) | User-defined via container |
| Rootfs built by | **Nook** (from detected source) | **User** (their image) → Nook flattens to rootfs |
| Visibility | Default, front-and-center | Behind an "advanced" toggle |

> **Design principle:** the user never categorizes their app as "frontend" or "backend." They ship *one app*; Nook figures out what's static, what's a server endpoint, and wires them behind one URL.

---

## 7. Detailed requirements

### 7.1 Source Deploy — [LOCKED]

- **Unit of deploy:** a project folder / repo = one app.
- **Auto-detection** of app shape:
  - *Static* (raw HTML/CSS/JS or a built SPA) → served by Nook's in-VM web server inside the app's microVM.
  - *Full-stack JS/TS* (Next.js, Vite + `/api`, or a single server file) → one microVM runs both: static files are served directly, server code runs as a process, behind the in-VM reverse proxy (see "In-VM reverse proxy" below).
  - *Backend API* (Python/Node service) → microVM; optional static frontend served from the same microVM.
  - **No CDN/edge in v1.** Everything for an app runs in one microVM (see §14 for the CDN as a possible future paid lever).
- **Supported runtimes (v1):** **TypeScript/JavaScript** and **Python**. Anything else → route to Container Deploy.
- **Detection signals:** `package.json` (Node/JS; inspect deps/scripts), `requirements.txt` / `pyproject.toml` (Python), root `index.html` with no build (static).
- **App spec** (YAML, optional, agent-writable) replaces the earlier `smallapp.json` and removes ambiguity. It lists the app's **components** (static or server, each with its own `dir`, `runtime`, build/start commands and output) and the **routes** between them. Nook turns the spec into the rootfs. For simple apps detection generates it. Full schema and examples: [architecture/02-spec-schema.md](architecture/02-spec-schema.md). Draft shape:
  ```yaml
  version: 1
  name: sales-dashboard
  components:
    - { name: web, type: static, dir: frontend, runtime: node,
        build: "npm ci && npm run build", output: dist }
    - { name: api, type: server, dir: backend, runtime: python,
        install: "pip install -r requirements.txt",
        start: "uvicorn main:app --host 127.0.0.1 --port 8001", port: 8001 }
  routes:
    - { path: /api, to: api }
    - { path: /,    to: web }
  ```
- **Ambiguity [PROPOSED]:** if detection cannot decide and there is no spec, the deploy fails with a structured error that includes a draft spec (see [architecture/04-detection-and-ambiguity.md](architecture/04-detection-and-ambiguity.md), ADR-0007).
- **Output:** a live shareable URL (see §7.5) with permissions applied.

**In-VM reverse proxy — [PROPOSED]**

Each Source Deploy microVM runs a small Nook-supplied supervisor (`nook-init`) that includes a lightweight reverse proxy. This is what makes a frontend + backend app behave as one unit.

**Request flow**

1. A visitor opens `myapp.team.nook.io`. Nook's platform router checks auth, then forwards the request to the app's single microVM port. The router knows nothing about `/` vs `/api`.
2. If the VM is asleep, that one request restores the snapshot. The frontend and backend come up together because they live in the same VM, so there is nothing to wake separately.
3. Inside the VM, `nook-init` starts the app's processes, for example the Python API on `:8001` and a Node frontend server on `:3000`, if the app has one.
4. A small in-VM reverse proxy listens on the public port and routes by path, using the `routes` from the app spec:
   - Static files are served straight from disk, with no process needed.
   - `/api/*` goes to `127.0.0.1:8001`.
   - `/` goes to the frontend process, if there is one.
5. The response goes back through the router to the user.

Properties: one wake-up, one URL, one auth check (done by the platform router before the request reaches the VM). Mixed-language apps (e.g. Vite frontend + FastAPI backend) work because `nook-init` just starts N processes; it does not care about language.

### 7.2 Container Deploy — bring your own container — [LOCKED]

- **Accepts both** (a) a **Dockerfile-from-source** (Nook builds it) and (b) a **prebuilt image** from a registry (Nook pulls it).
- **Build is treated as untrusted** — Dockerfile `RUN` steps execute arbitrary code, so builds run in a **sandboxed builder** (rootless BuildKit or an ephemeral microVM), never on a shared privileged daemon.
- **Store + scan:** built/pulled image is stored in a registry and **vulnerability-scanned** (Trivy/Grype-class) before it is allowed to run.
- **Run:** image is flattened to an ext4 rootfs and booted as a Firecracker microVM (**Option A**), with Nook supplying the kernel + a minimal init that reads the OCI config (Entrypoint/Cmd/Env/WorkingDir) and execs the app. **No container runtime / CRI in the serving path.**
- To a Colleague, a Container Deploy app is indistinguishable from a Source Deploy app.

**Container Deploy limitations — [LOCKED]**

1. **One process.** Nook's minimal init reads the image's OCI config (Entrypoint/Cmd) and execs **exactly one** process. It is not a process supervisor and does not start multiple processes.
2. **One port.** Nook routes all traffic to a **single port**. It is declared, in priority order, by the app spec (a `port` field), the image's `EXPOSE`, or the `PORT` env var (default `8080`). Nook injects `PORT` at runtime.
3. **No CDN/edge.** Static files in the image are served by the app itself from inside the microVM.

**Guide for multi-component apps (frontend + backend) on Container Deploy**

If your image contains more than one component, you must combine them behind one entry process yourself:

- **Recommended — reverse proxy as the single process.** Run nginx or Caddy as the container's Entrypoint. It listens on `$PORT`, serves the built frontend files, and proxies `/api` to the backend. Start the backend from a small entrypoint script (`backend & exec nginx -g 'daemon off;'`) or use a supervisor (`supervisord`, `s6-overlay`, `tini` + script).
- **Alternative — let the backend serve the frontend.** Build the frontend in an earlier Docker stage, copy the output into the backend image, and have FastAPI/Express serve it as static files. One process, one port; no proxy needed.
- **Rules of thumb:** bind to `0.0.0.0:$PORT`, not `localhost`; keep the entry process in the foreground; if any child process dies, exit non-zero so Nook restarts the VM; log to stdout/stderr.
- If this feels heavy, check whether the app fits **Source Deploy**, where Nook does this wiring for you.

**Advanced-user guide as a deliverable — [PROPOSED]**

The guidance above ships as a published docs page, "Bring your own container: multi-process apps", not only as PRD text.

- **Content:** copy-paste examples for an nginx + backend `Dockerfile`, a Caddy variant, and a "backend serves the frontend" multi-stage build.
- **Discoverability:** linked from the "advanced" toggle in the dashboard and from the CLI's `--container` help.
- **Contextual errors:** if a deploy fails because a child process died or nothing is listening on `$PORT`, the error message links to the guide.
- **Agent-readable:** also exposed through the MCP deploy tool, so a builder's agent can read it and write a correct Dockerfile itself.

### 7.3 Deploy input methods — [LOCKED]

- **Primary — agent-native CLI / MCP:** the builder's agent calls a Nook deploy tool and pastes back a URL. No dashboard, no git required. This is the "agent deploys for you" magic moment.
- **Secondary — drag-and-drop upload:** upload a folder in the browser, get a URL. The non-technical fallback.
- **[OPEN]** Git-push-to-deploy and a browser editor are explicitly deferred (candidates for later phases).

### 7.3.1 Updating a deployed app — [PROPOSED]

Shipping v1 is only half the job; builders will iterate on the same app many times. An update is a **redeploy of the same app**, not a new app.

- **Same identity.** Deploying again from the same project (via the CLI/MCP, or by re-uploading) targets the existing app. The **URL, permission scope, secrets and SQLite data are all preserved**. Colleagues keep using the same link.
- **How Nook knows it's an update.** The app is identified by an app name/ID, stored in a local `.nook` file (or the app spec) created on first deploy. `nook deploy` in that folder updates it; `nook deploy --new` creates a separate app.
- **Pipeline.** The same as a first deploy (§8.3): Source Deploy detect → build rootfs from the new source; Container Deploy build or pull → scan → flatten. Only the rootfs changes.
- **Immutable versions.** Every deploy creates a new numbered **version** (rootfs + config). Versions are never edited in place.
- **Safe cutover.** Nook builds and boots the new version first and runs a **health check** (the app answers on its port). Only then does the router switch traffic to it. If the build, scan or health check fails, the **old version keeps serving** and the deploy returns an error.
- **Rollback.** The builder can revert to a previous version in one command (`nook rollback`, optionally `--to <version>`) or from the dashboard. Nook keeps the last N versions (**[OPEN]** N).
- **Data and schema.** SQLite data is **not** reset on update. A rollback does not roll back data, so builders must keep schema changes backward-compatible. This is a documented caveat, not something Nook solves in v1.
- **Running instances.** The microVM running the old version is drained and replaced. A sleeping app simply restores from the new version's snapshot on the next request; the old snapshot is discarded.
- **Permissions.** Only Editors and Owners can redeploy (§7.6).
- **Config-only changes.** Changing secrets or env vars (§7.7) restarts the app on the same version without a rebuild.

### 7.4 Data store — [LOCKED]

- **Zero-config SQLite-per-app** (LibSQL/Turso-style) in v1.
- Auto-provisioned on first deploy; connection injected as an **environment binding** — no user setup, no credentials to manage.
- Isolated per app; backed up by the platform.
- **[PROPOSED]** KV and managed Postgres as later add-ons for apps that outgrow SQLite.

### 7.5 URLs, networking & sharing — [LOCKED]

- Each app gets an instant URL: **[PROPOSED]** `https://<app>.<team>.nook.<tld>`.
- One URL fronts the whole app. The platform router forwards all requests to the app's single microVM port; path-based routing (`/` → UI, `/api/*` → backend) happens inside the microVM (§7.1 in-VM reverse proxy for Source Deploy; the user's own entry process for Container Deploy).
- **Scale-to-zero:** idle apps are paused/snapshotted; next request restores/relaunches. Small software is mostly idle, so idle cost ≈ zero.
- **Sharing model:** a link + permission scope (see §7.6).

### 7.6 Auth & permissions — [LOCKED]

- **Identity:** **Google/Microsoft SSO** (Workspace / Entra). Enables the true Google-Doc move — **"anyone in my org"** scoping via verified email domain.
- **[PROPOSED] Permission scopes per app:**
  - *Private* — only the builder.
  - *Specific people* — named users/emails.
  - *Anyone in my org* — any verified member of the builder's domain.
  - *Public link* — anyone with the URL (off by default).
- **[PROPOSED] Roles:** Viewer/User (can use the app) vs. Editor (can redeploy) vs. Owner.
- **[OPEN]** SAML, SCIM, and audit logs → Enterprise tier, later.

### 7.7 Secrets & environment — [PROPOSED]

- Simple per-app secrets UI + CLI (`nook secrets set KEY=...`), injected as env vars at runtime (most tools call an external API or an LLM).

---

## 8. Architecture

### 8.1 High-level

```
                         ┌─────────────────────────────────────────────┐
   Builder + Agent  ───►  │  Product surface (TypeScript)                │
   (CLI / MCP)            │  • Dashboard (React)  • SDK/CLI  • REST API  │
   Drag-drop  ─────────►  └───────────────┬─────────────────────────────┘
                                          │
                                          ▼
                         ┌─────────────────────────────────────────────┐
                         │  Control plane (Go)                          │
                         │  • Deploy orchestrator  • Scheduler          │
                         │  • Build coordinator    • Router/gateway     │
                         │  • Auth/permissions     • Data provisioning  │
                         └───────┬───────────────────────┬──────────────┘
                                 │                        │
                Source Deploy    │                        │  Container Deploy
             (detect → rootfs)   ▼                        ▼  (Dockerfile/img → rootfs, sandboxed + scanned)
                         ┌─────────────────────────────────────────────┐
                         │  Unified runtime: Firecracker microVMs        │
                         │  on Nook-run hosts   (app.img → microVM)      │
                         │  • per-app isolation  • snapshot/scale-to-zero │
                         └───────────────┬─────────────────────────────┘
                                         │
                         ┌───────────────┴───────────────┐
                         │  SQLite-per-app  •  Secrets     │
                         │  (static files live in the rootfs)│
                         └─────────────────────────────────┘
```

### 8.2 Components — [LOCKED stack: TypeScript + Go]

- **Product surface — TypeScript:** React dashboard, the **CLI + SDK** (shared types), and the public REST API. Chosen for speed and to match the JS-heavy agent-app ecosystem.
- **Control plane — Go:** deploy orchestrator, scheduler, build coordinator, router/gateway, auth, data provisioning. Chosen for a robust, concurrent infra core.
- **Runtime substrate:** **Nook-run Firecracker hosts.** Nook supplies the kernel and `nook-init`, attaches a raw ext4 `app.img` as the VM disk, and operates scheduling, networking and snapshots. (Supersedes the earlier choice of Fly Machines; see "Why we run our own hosts" below and [ADR-0004](architecture/decisions/phase-1/0004-self-run-firecracker-hosts.md).)
- **Artifact storage:** each deploy produces an immutable `app.img`, stored in S3-style object storage with its version tracked in a database. Two stores, split logically: **internal** (base images, builder image, kernel, `nook-init`) and **user** (app images and snapshots, one namespace per team/app). Builders never hold store credentials. ([ADR-0003](architecture/decisions/phase-1/0003-raw-ext4-in-object-storage.md), [ADR-0005](architecture/decisions/phase-1/0005-internal-and-user-artifact-stores.md))
- **Source Deploy build model:** Nook-owned base images (`base-node`, `base-python`) plus per-component layers, packed into ext4 with `mkfs.ext4 -d`. ([ADR-0002](architecture/decisions/phase-1/0002-base-images-and-layers.md), [architecture/03-build-pipeline.md](architecture/03-build-pipeline.md))

**Why we run our own hosts — [LOCKED]**

We store a raw ext4 `app.img` and boot it with Nook's own kernel and `nook-init` (§7.2, Option A). To our understanding, Fly Machines boot container images on a platform-supplied kernel and do not accept a raw ext4 disk or a custom kernel, so they cannot run this design. (Re-verify against Fly's current documentation.) Running our own Firecracker hosts gives us:
- control of the kernel, init and boot path, with no container runtime in the serving path;
- the simplest and fastest boot and snapshot restore, since the image attaches directly as the disk;
- one artifact format for both deploy paths (Container Deploy images are flattened to ext4 and stored the same way);
- control of unit economics at scale and no dependence on a vendor's image-only model.

Trade-off: Nook takes on the hypervisor operations layer that a managed host would have handled: a KVM-capable host fleet and patching, a scheduler, per-VM networking, snapshot storage, an image cache, and capacity planning. v1 takes longer as a result. Where the hosts run is still open (§15).

Detailed component architecture: [architecture/](architecture/README.md).

### 8.3 Deploy flow (both deploy paths)

1. Input arrives (agent CLI/MCP, or drag-drop).
2. **Source Deploy:** resolve the app spec (user-written or detected) → build rootfs from source in a sandboxed builder. **Container Deploy:** build (sandboxed) or pull image → flatten to rootfs. Both → scan → store `app.img` as a new version.
3. (Optional) pre-boot + **snapshot** for fast cold-start.
4. On request: a Nook host fetches `app.img` (or uses its cache), then launches/restores a **Firecracker microVM**, attaching rootfs + network + SQLite binding + secrets.
5. Router maps the app subdomain → the microVM.
6. Idle → pause/snapshot. Next request → restore.

### 8.4 Data model — [PROPOSED]

Core entities: `User`, `Org` (by SSO domain), `Team`, `App`, `Deployment`, `Runtime/Machine`, `DataStore`, `Secret`, `Permission`, `Membership`.

---

## 9. Security model (defense in depth) — [LOCKED principles]

1. **Sandboxed build** — building untrusted source/Dockerfiles happens in rootless BuildKit or an ephemeral microVM.
2. **Image/dependency scan** — vulnerability gate before run (Container Deploy especially).
3. **microVM boundary** — every app runs in its own Firecracker microVM with its own kernel (the core wall that makes non-technical arbitrary-code sharing safe).
4. **Jailer + seccomp** — contain even a compromised VMM.
5. **[PROPOSED] Egress policy** — default-deny outbound per app, allowlist as needed (stops data exfiltration / internal attacks).
6. **Auth on every URL** — SSO-gated by default; public is opt-in.

---

## 10. Key user flows

### 10.1 Builder ships a tool (happy path)
1. Builder finishes an app with their agent.
2. Says "deploy this and give me a share link."
3. Agent calls Nook's deploy tool → Nook detects, builds, provisions SQLite, boots a microVM → returns a URL.
4. Builder sets scope to "anyone in my org."
5. Builder pastes the link in Slack.

### 10.2 Non-technical colleague uses it
1. Opens the link → Google SSO → in.
2. Uses the tool. State persists (SQLite). Done.

### 10.3 Container Deploy custom environment
1. Builder's app needs a system binary.
2. Agent adds a `Dockerfile`; deploy via CLI with `--container` (or auto-fallback when Source Deploy detection can't satisfy deps).
3. Nook builds (sandboxed) → scans → runs as a microVM. Same URL/sharing/data experience.

### 10.4 Builder updates a deployed tool
1. A colleague asks for a change; the builder has their agent edit the code.
2. Says "redeploy it." Agent calls Nook's deploy tool from the same project folder.
3. Nook recognizes the existing app, builds a new version, boots it, and passes the health check.
4. Traffic switches to the new version. The URL, permissions and data are unchanged; colleagues just see the new behavior.
5. If something is wrong, the builder runs `nook rollback` and the previous version serves again.

---

## 11. MVP scope — [LOCKED: Full two-path v1]

**In scope for v1:**
- **Source Deploy** source deploy, **both runtimes** (TS/JS **and** Python), auto-detect + YAML app spec.
- **Container Deploy** BYO container: **both** Dockerfile-from-source and prebuilt image, sandboxed build + scan, image→microVM.
- **Deploy inputs:** agent CLI/MCP **and** drag-and-drop upload.
- **Data:** zero-config SQLite-per-app.
- **Auth:** Google/Microsoft SSO with org-scoped sharing + permission scopes.
- **Runtime:** Firecracker microVMs on Nook-run hosts, with snapshot/scale-to-zero.
- **Secrets/env**, instant URLs, dashboard, CLI/SDK.
- **Open-source:** CLI + SDK + runtime conventions published.

**Out of v1 (deferred):** git-push deploy, browser editor, KV/Postgres, SAML/audit, egress-policy UI, on-prem/Kata, isolate-based cost optimization, marketplace/templates.

---

## 12. Phases — [PROPOSED]

The project and its open decisions are split into phases. Phase 0, the outline of Phase 1 and the choice to keep the CLI and all Source Deploy work in one phase come from the owner; the detail of Phase 1 and all of Phases 2–4 are proposals. Each phase lists what it builds and the decisions it needs (numbers refer to §15). A decision must be made **before its phase starts**. Phase 1 is long, so its list is split into decisions needed to start and decisions needed before the feature they block. The phases only put the v1 scope in §11 in order and drop none of it: v1 is complete at the end of Phase 4. Decision records are filed by phase in [architecture/decisions/](architecture/decisions/README.md).

| Phase | Goal | Done when |
|---|---|---|
| **0 — Docs** (current) | The PRD and architecture docs agree, and Phase 1 can start | Every "needed to start" decision under Phase 1 is made |
| **1 — CLI and Source Deploy** | One CLI command puts a real project on a microVM on a cloud host, with users kept apart | Two users each deploy a frontend + backend project without a spec, update it, roll it back and keep its data; neither can see or change the other's apps |
| **2 — Sharing** | Colleagues open an app from a link; idle apps cost nothing | A non-builder signs in and uses a shared app; an idle app sleeps and wakes on the next request |
| **3 — Container Deploy and hardening** | Custom environments; safe to run code from people we don't know | A Dockerfile app deploys; builds are isolated; scan and egress rules are enforced |
| **4 — Launch** | Pricing, limits, open source, beta | Design partners use the product under real plans and limits |

**Phase 0 — Docs (current)**
- **Work:** finish the PRD and architecture docs and remove the contradictions between them.
- **Decisions:** the "needed to start" list under Phase 1, because those block the first code.

**Phase 1 — CLI and Source Deploy**
- **Builds, in this order:**
  - One host: a cloud VM with nested virtualization that runs Firecracker, with a minimal control plane beside it.
  - The **M0 spike**: a hard-coded app taken by hand through the whole path, build → `app.img` → object storage → boot → URL.
  - A CLI that signs in, deploys, lists and deletes apps. No dashboard.
  - Separate users: each person signs in from the CLI, every app has an owner, and a user can list and change only their own apps.
  - Deploys of the simplest app: one `server` component described by a spec file.
  - Apps with several components (static + server) behind the in-VM reverse proxy, in both runtimes (TS/JS and Python).
  - Auto-detection with the ambiguity error.
  - Updates with immutable versions, health-check cutover and rollback (§7.3.1).
  - SQLite data that survives redeploys; secrets; logs.
- **Leaves out:** dashboard and drag-and-drop, sign-in on app URLs, sharing and permissions, scale-to-zero, Container Deploy, image scanning.
- **Limit:** app URLs have no sign-in until Phase 2, so Phase 1 is for our own testing and not for outside users.
- **Decisions needed to start:**
  - #11 host: which cloud provider and VM type (ADR-0008)
  - #15 product name, which sets the CLI command and the spec file name
  - #16 how a user signs in from the CLI
  - #14 spec file name and the minimum schema (ADR-0001)
  - #12 what builds run in during Phase 1; the final answer can wait until Phase 3 (ADR-0006)
  - #13 where `app.img` files are stored (ADR-0005)
  - #19 how `nook-init` gets into the VM
  - #27 building each component at the path it runs from
  - #17 default VM size
  - #2 the minimum URL form
  - #4 the minimum data model: user, app, version
- **Decisions needed during the phase, before the feature they block:**
  - #9 layout, ambiguity and component rules (ADR-0007)
  - #32 which signals detection trusts
  - #14 the remaining schema details, including the health check
  - #29 routing rules in the in-VM proxy
  - #30 spec fields for ports and static builds
  - #31 supported package managers
  - #33 background work: workers and scheduled jobs
  - #19 base images for static-only and mixed-runtime apps
  - #18 where app data lives
  - #10 update details
  - #5 secrets
  - #20 logs
  - #21 app deletion and data retention

**Phase 2 — Sharing**
- **Builds:** Google/Microsoft SSO in front of every app URL; orgs by email domain; permission scopes and roles; the dashboard with drag-and-drop upload; scale-to-zero (pause, snapshot, restore).
- **Decisions needed first:**
  - #3 roles and scopes
  - #2 the final URL scheme and custom domains
  - #22 browser-side isolation between apps, and passing the user's identity to the app
  - #4 the full data model
  - #23 snapshots: storage, what invalidates one, and whether to start with stop-and-cold-boot

**Phase 3 — Container Deploy and hardening**
- **Builds:** Container Deploy (Dockerfile and prebuilt image, flattened to `app.img`); the image scan gate; isolated builds; egress policy; base-image patching; clean-up of old images and snapshots; more than one host.
- **Decisions needed first:**
  - #24 Container Deploy spec, start command and port rule
  - #28 where the scan step runs
  - #12 final builder isolation and the package-download path for builds
  - #6 egress policy
  - #13 retention, garbage collection and patch cadence
  - #25 patches for apps that are never redeployed

**Phase 4 — Launch**
- **Builds:** plans, limits and billing; free-plan abuse controls; the MCP deploy tool; the open-source release of the CLI, SDK and runtime conventions; the advanced-user guide (§7.2); onboarding; the design-partner beta.
- **Decisions needed first:**
  - #8 pricing model
  - #1 prices and free-plan limits
  - #17 limits per plan
  - #26 free-plan abuse
  - #7 design partners

---

## 13. Success metrics — [PROPOSED]

- **Activation:** % of new builders who ship a first app that gets ≥1 non-builder user.
- **Time-to-first-URL:** median seconds from deploy command to live URL.
- **Sharing coefficient:** avg. distinct users per app (are Colleagues actually using tools?).
- **Retention:** teams with ≥1 active app after 4 weeks.
- **Cost:** infra $/idle-app-month (validates scale-to-zero economics).

---

## 14. Future / out of scope

- **Enterprise on-prem** via **Kata Containers** as a K8s `RuntimeClass` (kept in back pocket).
- **firecracker-containerd** to borrow containerd's image caching/lazy-pull if DIY image handling hurts.
- **Managed microVM hosts** (e.g. Fly Machines) as an alternative substrate: not usable with the raw-ext4 design (ADR-0004), but could be revisited if the artifact format moves to OCI images.
- **CDN/edge static serving** and **always-on / long-warm VMs** as optional **paid levers** (per-app settings such as `idle_timeout`, `static_edge`), tied to the pricing model decision (§15 #1). Removed from v1 because small internal apps get negligible cost/latency benefit.
- **V8 isolates** as a cheaper runtime tier for the simplest static/JS apps.
- More runtimes, git-push, browser editor, templates/marketplace, richer datastores.

---

## 15. Open questions — [OPEN]

§12 assigns every question to the phase it blocks. Questions 15–33 came out of the docs review and were not tracked before.

1. **Pricing specifics** (§5, §13) — free-tier limits, per-seat price, enterprise gating.
2. **URL scheme** (§7.5) — subdomain structure and custom domains.
3. **Permission granularity** (§7.6) — exact roles/scopes for v1.
4. **Data model details** (§8.4) — confirm entities/relationships before build.
5. **Secrets UX** (§7.7) — confirm inclusion in v1.
6. **Egress policy** — v1 default-deny or deferred?
7. **Design partners** — which 3–5 teams do we build the Phase 4 beta around?
8. **Pricing model: plans vs pay-as-you-go vs hybrid** — decides whether warm/always-on and CDN are plan features or metered add-ons (§14).
9. **Source Deploy detection of mixed/monorepo apps** — [PROPOSED] explicit `dir:` per component, conventional folder names as defaults, and a structured error with a draft spec when ambiguous (ADR-0007). Still to confirm: monorepo depth, workspaces, whether v1 caps server components.
10. **Update/redeploy details** (§7.3.1) — how many versions to retain, how an app is bound to a project folder (`.nook` file vs the app spec), health-check definition, and whether schema migrations get any platform support after v1.
11. **Host location** (§8.2, ADR-0008) — small-PC development host vs cloud instances with nested
    virtualization; provider and regions; fleet size for M0.
12. **Builder isolation** (§9, ADR-0006) — ephemeral microVM (recommended) vs rootless container vs build-in-run-VM; egress/package-cache path for builds; build limits.
13. **Artifact store details** (ADR-0005) — one object-storage service with separate buckets or two physically separate services; image/snapshot retention and garbage collection; base-image patch cadence.
14. **Spec file name and schema details** (ADR-0001) — final file name (draft `nook.yaml`), health-check definition, cap on server components.
15. **Product name** (§16 #1) — "Nook" is being reconsidered. The CLI command, the spec file name and `nook-init` follow from it.
16. **CLI sign-in and accounts** — how a person signs in from the CLI in Phase 1 (Google/Microsoft sign-in from the start, or a simpler token first) and the minimum account model.
17. **VM size and limits** — default CPU, memory and disk per app; limits per plan.
18. **App data location** (§7.4, §7.3.1) — where an app's SQLite file lives relative to the immutable `app.img`, how it survives redeploy and rollback, and how that fits the health-check cutover, during which the old and new VM run at the same time.
19. **Base images and `nook-init` delivery** — which base image static-only and mixed-runtime apps use; whether `nook-init` is baked into each `app.img` or supplied by the host.
20. **Logs** — how a builder reads build logs and runtime logs.
21. **App deletion and data retention** — what deleting an app removes, and how long its images and data are kept.
22. **Browser-side isolation and user identity** (§7.5, §7.6) — keeping one app's cookies away from another app on a sibling subdomain, certificate coverage for two-level subdomains, and how an app learns which signed-in user sent a request.
23. **Snapshots** — where snapshots of paused apps are stored, and what happens to a snapshot when the app is redeployed or a secret changes. Also whether the first version skips snapshots and simply stops idle VMs and cold-boots them.
24. **Container Deploy spec and start command** (§7.2) — what the spec looks like for a container app, how the image's Entrypoint, Cmd and Env survive flattening to ext4, and how the user's process runs under `nook-init`. The port priority in §7.2 is tagged LOCKED but was only a proposal, so it needs confirming too.
25. **Security patches for deployed apps** — how a patched base image reaches an app that is never redeployed (extends #13).
26. **Free-plan abuse** — the limits and checks that stop the free plan being used for mining, spam or phishing.
27. **Build paths** ([architecture/03-build-pipeline.md](architecture/03-build-pipeline.md)) — each component must be built at the path it runs from, because a Python virtualenv records the absolute path it was created at: one built at `/stage/app/venv` fails at `/app/venv`. How the builder arranges that.
28. **Scan step** (§7.2, §8.3) — where the image scan sits in the pipeline, which §7.2, §8.3 and the build-pipeline doc each order differently; whether Source Deploy images are scanned too. §7.2 also still mentions a registry.
29. **Routing rules in the in-VM proxy** — whether the route prefix is stripped, so that `/api/users` reaches the backend as `/users`, and whether a static component serves `index.html` for unknown paths so that single-page apps survive a refresh.
30. **Spec fields for ports and static builds** — the port is written twice, in `start` and in `port`, where injecting `$PORT` would match Container Deploy; static components have no `install`, no `runtime_version` and no build-time env for values such as `VITE_*`.
31. **Package managers** — only npm and `requirements.txt` have install commands; whether v1 supports pnpm, yarn, uv and Poetry.
32. **Detection signals** (ADR-0007) — whether a folder name such as `api/` or `server/` counts as a signal by itself. Today it makes an ordinary Express app "ambiguous".
33. **Background work** — every server component needs a port, so there is no worker or scheduled job. Whether v1 has one, given that scale-to-zero would stop it.

---

## 16. Decision log

| # | Decision | Value |
|---|---|---|
| 1 | Product / name | **Nook** — cloud for small software |
| 2 | Audience | Small teams; builder wedge → all colleagues |
| 3 | Business model | Open-core SaaS (hosted business + OSS CLI/SDK/runtime) |
| 4 | Deploy model | Two deploy paths, unified on microVMs |
| 5 | Source Deploy | Source deploy, auto-detect, TS/JS + Python, YAML app spec (replaces `smallapp.json`) |
| 6 | Container Deploy | BYO container — Dockerfile **and** prebuilt image → image→microVM |
| 7 | Isolation | Firecracker microVMs (Option A, no CRI in serving path) |
| 8 | Host | **Nook-run Firecracker hosts** (supersedes Fly Machines; ADR-0004) |
| 9 | Deploy input | Agent CLI/MCP + drag-and-drop |
| 10 | Data store | Zero-config SQLite-per-app (v1) |
| 11 | Auth | Google/Microsoft SSO, org-scoped sharing |
| 12 | Platform stack | TypeScript (product surface) + Go (control plane) |
| 13 | MVP scope | Full two-path v1 |
