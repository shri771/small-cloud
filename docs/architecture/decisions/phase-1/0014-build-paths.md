# ADR-0014: Build each component at the path it runs from

**Status:** Accepted (build inside a root that mirrors the image).

**PRD:** §15 #27.

## Context
The first worked example in [03-build-pipeline.md](../../03-build-pipeline.md) creates a Python
virtualenv at `/stage/app/venv` in the builder, and the image then runs it from `/app/venv`. A
virtualenv records the absolute path it was created at in its launcher scripts. In the docs review
a virtualenv was built and moved, and its `pip` failed with "No such file or directory". `uvicorn`
would fail the same way, so the example as written does not run.

The rule is general: a component has to be built at the same path it will have inside the VM.

## Options
1. Build inside a root that mirrors the image. Unpack the base image, enter it, and build at
   `/app/...`. That root is then the staging directory.
2. Build at `/app/...` in the builder and copy `/app` into the staging directory unchanged.

## Decision
The builder unpacks the base image into a directory, enters that directory as its root, and builds
each component at `/app/...`, the path it will run from (option 1). That directory is then packed
into `app.img`.

## Why
- **Build paths equal run paths.** A virtualenv, and anything else that records where it was
  built, keeps working because it never moves.
- **The build uses the files that will run the app.** Python, Node and the system libraries come
  from the base image, so a package compiled during the build links against the same libraries it
  finds in the VM. Option 2 builds in the builder's own system and only works if that system
  matches the base image exactly.
- **Nothing is copied or rewritten afterwards.** The build root is the image's content.
- **It is easy in the chosen builder.** Each build has its own microVM (ADR-0006), where entering
  a root directory needs no extra rights on the host.

## Consequences
- The builder has to enter the root and give it what tools expect there, such as `/proc` and DNS
  settings.
- Whatever the build leaves behind ends up in the image. Package caches and dev-only dependencies
  have to be removed before packing.
- The base image is unpacked for every build.
- A static component builds in a separate Node root, and only its output is copied into the
  image's root.
- Worked example 1 in [03-build-pipeline.md](../../03-build-pipeline.md) is corrected to build
  this way.

## Still open
Nothing at this level. The details belong to the builder's implementation.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #27](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [03-build-pipeline.md](../../03-build-pipeline.md) | The build stages from upload to boot, with two worked examples. The first one runs `python -m venv /stage/app/venv` in the builder and lists `app/venv/` in the image layout. |
| [ADR-0006: Builder isolation](0006-builder-isolation.md) | The accepted decision to run every build in its own throwaway Firecracker microVM, with a time limit and resource limits. It notes that a build inside its own VM can enter a root directory without extra rights on the host. |
