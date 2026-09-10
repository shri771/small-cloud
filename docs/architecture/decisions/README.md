# Decisions

Every open decision and every proposal has a record here, filed under the phase that needs it.
The phases are defined in PRD §12 and the numbered questions in PRD §15
([PRD.md](../../PRD.md)).

| Folder | Phase | Records |
|---|---|---|
| [phase-1/](phase-1/README.md) | CLI and Source Deploy | ADR-0001 to ADR-0029 |
| [phase-2/](phase-2/README.md) | Sharing | ADR-0030 to ADR-0032 |
| [phase-3/](phase-3/README.md) | Container Deploy and hardening | ADR-0033 to ADR-0036 |
| [phase-4/](phase-4/README.md) | Launch | ADR-0037 to ADR-0042 |
| [after-v1/](after-v1/README.md) | Not needed by any phase | ADR-0043 |

## How the folders work

- A record sits in the folder of the phase it blocks. Each folder's README lists every decision
  that phase needs, with its status.
- Phase 0 (docs) has no folder. Its job is to make the "needed to start" decisions in `phase-1/`.
- A decision that two phases need is filed under the first one and listed in both READMEs.
- A record is an ADR file. ADR numbers run across all folders, and the next one is 0044.
- Every question in PRD §15 and every item tagged `[PROPOSED]` in the PRD body has a record. The
  13 locked product decisions stay in the PRD's decision log (§16).
- Statuses are Accepted, Proposed and Open, as defined in the
  [architecture README](../README.md). When a decision is made, change the status in its record
  and in the phase README; the record stays in its folder.
- PRD §12 is the source for which phase a decision belongs to. Change it and the phase README
  together.
