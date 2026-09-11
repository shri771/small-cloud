# 03 — Build pipeline: spec → rootfs → store → boot

Status: base-image build model **Accepted** (ADR-0002); raw ext4 stored in object storage
**Accepted** (ADR-0003). Builder isolation is **Accepted** (ADR-0006): every build runs in a
throwaway microVM.

## What a rootfs is
A rootfs is the disk a microVM boots from: an OS userland, the language runtime, and your app. In
Nook it is a single **ext4 image file** (`app.img`). ext4 is a filesystem *format*; `app.img` is a
regular file whose bytes are laid out as ext4. Firecracker presents the file to the VM as a virtual
disk and the VM's kernel mounts it as `/`.

## Stages

```
 upload source ─► builder (sandbox) ─► app.img ─► scan ─► store ─► host boots it
   (tarball)       build + stage         ext4    trusted   S3 +     Firecracker
                                                 control   DB row
                                                 plane
```

1. **Upload.** The CLI/dashboard sends source only (no `node_modules`, `.venv`). The build happens
   on Nook's side so native dependencies compile for the VM's OS and CPU, not the user's laptop.
2. **Resolve spec.** Use the user's spec or generate one by detection (doc 04).
3. **Build (in the builder).** Unpack the Nook base image into a staging directory, enter it as
   the root, and run `install` / `build` there, so each component is built at the path it runs
   from (ADR-0014).
4. **Stage.** Remove what only the build needed (package caches, dev-only dependencies). The
   staging directory then holds exactly what the app needs to run.
5. **Pack.** Create the ext4 image from the staging directory.
6. **Hand off.** The builder returns `app.img` to the control plane. It holds **no** store
   credentials.
7. **Scan, store, register.** The build coordinator scans the image, uploads it to the user
   artifact store, and records a new version in the DB (digest, spec hash, size).
8. **Boot.** A host fetches the image (or uses its cache), attaches it as the VM disk, and boots.

## Worked example 1: JS frontend + Python backend 

Spec: [02-spec-schema.md](02-spec-schema.md) first example.

```bash
# in the builder VM; the source is unpacked at /src
# /stage is an unpacked copy of base-python: it becomes the image

# --- component "web" (static): built in a separate Node root, only the output is kept ---
cd /src/frontend && npm ci && npm run build        # → /src/frontend/dist/
mkdir -p /stage/app && cp -r /src/frontend/dist /stage/app/web

# --- component "api" (server): built inside /stage, at the path it runs from ---
cp -r /src/backend /stage/app/api
chroot /stage sh -c '
  python -m venv /app/venv &&
  /app/venv/bin/pip install --no-cache-dir -r /app/api/requirements.txt'
```
The virtualenv is created at `/app/venv` inside the root, the same path it has in the VM. A
virtualenv built at one path and moved to another does not run (ADR-0014).

Staging layout (what ends up in the image):

```
/stage
├── (base OS + Python runtime, from base-python)
├── app/web/            ← frontend/dist
├── app/api/            ← backend source
├── app/venv/           ← Python packages
├── sbin/nook-init      ← PID 1 + in-VM proxy
└── etc/nook/app.yaml   ← the resolved spec
```
Node is **not** in the final image: the frontend became static files at build time.

## Worked example 2: TypeScript frontend + TypeScript backend

```bash
cd client && npm ci && npm run build          # → client/dist/
cd ../server && npm ci && npm run build       # tsc → server/dist/*.js
npm prune --omit=dev                          # drop dev-only packages
```
As in example 1, the server component is built inside the staging root, at `/app/api`
(ADR-0014). The commands are shown without the `chroot` wrapper.

Staging layout:
```
/stage
├── (base OS + Node runtime, from base-node)
├── app/web/                 ← client/dist
├── app/api/dist/            ← compiled backend JS
├── app/api/node_modules/    ← production dependencies only
├── sbin/nook-init
└── etc/nook/app.yaml
```
TypeScript is a build-time tool; only compiled JavaScript ships.

## Packing into ext4

```bash
truncate -s "${SIZE}" app.img                 # 1) create an empty file (sparse)
mkfs.ext4 -d /stage -L nook-root app.img      # 2) format it as ext4 AND copy /stage into it
```
- `app.img` does not exist beforehand; `truncate` creates it. It is just a file.
- `mkfs.ext4 -d` populates the filesystem from a directory without mounting and without root.
- `SIZE` = size of `/stage` plus headroom (logs, temp files). Exact policy is a detail to
settle in implementation. These commands need only a Linux shell; they do not need a microVM.
The microVM exists for *isolation of untrusted build steps*, not for `truncate`/`mkfs`.

## Base images
`base-node`, `base-python`: an OS userland + runtime, built by **Nook's CI** (not per deploy),
stored in the internal artifact store, read-only to builders. Updating a base (security patches)
does not change existing app versions; apps pick up a patched base on their next deploy
(the patch cadence is deferred to a later phase, ADR-0012).

Two more base images cover the cases those two do not (ADR-0013, **Accepted**):
- **A combined base** that carries both Node and Python, for an app whose server components use
  both runtimes.
- **A minimal base** that holds only `nook-init` and the proxy, for a static-only app. The build
  still runs on a runtime base, because a static component needs Node to build.

`nook-init` is baked into every base image, and so into every `app.img`.

## Builder isolation (Accepted: ephemeral microVM)
Because `install`/`build` run untrusted code (npm postinstall, `setup.py`), the builder is a
throwaway Firecracker microVM:
1. Boot from the builder image.
2. Attach a read-only drive (source + base) and an empty writable drive (output).
3. Run the build; `mkfs.ext4 -d` writes `app.img` onto the output drive.
4. Shut down; the control plane takes the image; the builder is destroyed.

Alternatives considered: rootless container builder (shared host kernel, weaker isolation) and
build-inside-the-run-VM (weakest build/run separation; the disk must still be saved for
restore).

Every build has a time limit and resource limits; the values are **Proposed** (ADR-0006). In
Phase 1 a build reaches the internet without restriction to download packages. What replaces that
is a Phase 2 decision (ADR-0044, **Open**).

## Why an image at all (vs build in the run VM)
The saved disk *is* the artifact. It is what lets Nook scale to zero, restart after a crash,
move to another host, run several copies, and roll back to a previous version. Building in the
running VM would still require saving its disk at the end, which produces the same image.

## Container Deploy
A Dockerfile or prebuilt image is built/pulled in a sandbox, scanned, then **flattened to an
ext4 `app.img`** and stored exactly like a Source Deploy image. From there the path is identical.

## Updates
Every deploy creates a new immutable version and a new `app.img`. Traffic switches only after
the new version boots and passes its health check; rollback boots an older image
(PRD §7.3.1).
