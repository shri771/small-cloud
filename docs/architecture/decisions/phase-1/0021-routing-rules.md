# ADR-0021: Routing rules in the in-VM proxy

**Status:** Default for Phase 1 (the simplest option was taken; not reviewed by the owner).

**Needed:** during Phase 1, before multi-component apps are built. **PRD:** §15 #29.

## Context
The spec's `routes` send a path prefix to a component, and the longest prefix wins
([02-spec-schema.md](../../02-spec-schema.md)). Two behaviours are not defined.

## Route prefix
With a route from `/api` to the `api` component, does `/api/users` reach the backend as
`/api/users` or as `/users`?

1. Keep the prefix. The backend defines its routes under `/api`.
2. Strip the prefix. The backend defines its routes at the root.
3. A per-route field such as `strip_prefix`, with a default.

## Unknown paths on a static component
A single-page app handles a route such as `/reports/42` in the browser. If the proxy returns 404
for a path that has no file, refreshing that page breaks.

1. A static component always serves `index.html` for a path with no file.
2. A per-component field such as `spa: true`.
3. Always 404.

## Default (the simplest option; the owner can change it)
- **Prefix:** the path is passed on unchanged, so `/api/users` reaches the backend as
  `/api/users`.
- **Unknown paths:** a static component serves `index.html` for a path that has no file.

Why: the backend sees the same URL as the browser, so the links and redirects it produces are
right without any setting; and a single-page app survives a refresh.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #29](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [02-spec-schema.md](../../02-spec-schema.md) | The draft schema. Its `routes[]` table has two fields: `path`, a prefix where the longest match wins, and `to`, the target component. It says nothing about stripping the prefix or about unknown paths. |
