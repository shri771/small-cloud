# ADR-0043: KV and managed Postgres add-ons

**Status:** Proposed (not confirmed by the owner)

**Needed:** after v1. No phase depends on it. **PRD:** §7.4, §11.

## Proposal in the PRD
Key-value storage and managed Postgres as later add-ons for apps that outgrow SQLite. PRD §11
keeps both out of v1.

## Related
Where the v1 SQLite data lives (ADR-0025) affects how an app would later move to another store.
