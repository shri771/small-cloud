# ADR-0014: Build each component at the path it runs from

**Status:** Open (no default chosen)

**Needed:** before Phase 1 starts. **PRD:** §15 #27.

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

## Needed to decide
The mechanism is part of the builder design (ADR-0006). The worked example in 03 has to be
corrected either way.
