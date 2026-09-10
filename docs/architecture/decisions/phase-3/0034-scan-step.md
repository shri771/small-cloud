# ADR-0034: Where the scan step runs

**Status:** Open (no default chosen)

**Needed:** before Phase 3 starts. **PRD:** §15 #28, §7.2, §8.3, §9.

## Context
The docs order the scan three ways:

- PRD §7.2 scans the container image, then flattens it. It also says the image is "stored in a
  registry", which ADR-0003 replaced with object storage.
- PRD §8.3 flattens, then scans.
- [03-build-pipeline.md](../../03-build-pipeline.md) scans the finished ext4 file in the trusted
  control plane, where that file is untrusted input.

## Options
1. Scan the files before they are packed, inside the build sandbox. The result then comes from an
   environment Nook does not trust.
2. Scan in a second sandbox after the build, with the image attached read-only.
3. Scan the ext4 file in the control plane, which then has to parse untrusted input safely.

## Needed to decide
- Whether Source Deploy images are scanned, or only Container Deploy images. PRD §9 says
  "Container Deploy especially".
- Which severity of finding stops a deploy.
- The scanner. The PRD names the Trivy/Grype class.
