# ADR-0022: Spec fields for ports and static builds

**Status:** Default for Phase 1 (the simplest option was taken; not reviewed by the owner).

**Needed:** during Phase 1, before multi-component apps are built. **PRD:** §15 #30.

## Context
The draft schema in [02-spec-schema.md](../../02-spec-schema.md) has two gaps.

## Port written twice
A server component states its port in `start` (`--port 8001`) and again in `port: 8001`. The two
can drift apart.

1. Nook injects `$PORT`, the start command uses it, and `port` becomes optional. Container Deploy
   already injects `PORT` (PRD §7.2).
2. Keep both fields.

## Static builds
`install` and `runtime_version` apply only to server components. Static examples therefore chain
`npm ci && npm run build` and cannot pin a Node version. There is also no build-time environment,
which tools such as Vite need for values like `VITE_API_URL`.

1. Allow `install` and `runtime_version` on static components.
2. Add a build-time environment field.
3. Leave the schema as it is and document the workaround.

Options 1 and 2 can both be taken.

## Default (the simplest option; the owner can change it)
- **Port:** Nook sets `$PORT` for each server component, the start command uses it, and `port` in
  the spec becomes optional.
- **Static builds:** static components may use `install` and `runtime_version`, and the spec gets
  a map of build-time environment values.

Why: the port then has one source, as in Container Deploy, and a static build gets the same
controls as a server build.

## References
What each document cited in this record contains.

| Reference | What it contains |
|---|---|
| [PRD §15 #30](../../../PRD.md) | This question as one line in the PRD's list of open questions. |
| [02-spec-schema.md](../../02-spec-schema.md) | The draft schema. Its `components[]` table limits `install`, `runtime_version`, `port` and `env` to server components, and its first example writes the port in both `start` and `port`. |
| [PRD §7.2, Container Deploy](../../../PRD.md) | Container Deploy and its limits. It says Nook sends all traffic to a single port and injects `PORT` at runtime. |
