# ADR-0007: Project layout, ambiguity policy and component model

**Status:** Accepted. The agent path and when to ask are Defaults.

**PRD:** §15 #9.

## Context
PRD gaps: mixed-language apps (e.g. React + FastAPI), no policy when detection can't decide, and a
too-small spec schema.

## Earlier proposal
1. **Layout:** components are located by explicit `dir:` in the spec. Conventional folder names
   (`frontend/ client/ web/`, `backend/ server/ api/`) are only defaults for detection.
2. **Ambiguity:** with no spec and an ambiguous project, deploy fails with a structured error that
   includes a draft spec the agent can save and re-run. Nook does not guess.
3. **Components:** the spec describes many components (static and server) behind one public entry;
   the in-VM proxy routes by path.

Details in [04-detection-and-ambiguity.md](../../04-detection-and-ambiguity.md) and
[02-spec-schema.md](../../02-spec-schema.md).

## Alternatives
- Ask-once prompt ("single folder or subfolders?") written into the spec.
- Fixed required layout.
- Best-guess deploy.
- Cap v1 at one static + one server component, or one component only.

## Decision
1. **Ask once.** Nook asks the user about the layout; it does not fail and it does not guess. It
   first asks whether the project is a single folder or has subfolders. If it has subfolders, it
   asks which component lives in which folder. This replaces point 2 of the earlier proposal.
2. **The answers are saved in the app spec** as each component's `dir:`, so a project is asked
   once. Point 1 of the earlier proposal stands.
3. **v1 does not cap server components.** The user chooses how many an app has. Point 3 of the
   earlier proposal stands.

## Why
- **The user knows the layout; Nook can only infer it.** Detection reads folder names and
  manifests, and that inference goes wrong on ordinary projects (ADR-0019). Two short questions
  get a certain answer.
- **A question is a better first experience than a failure.** The PRD's builder is semi-technical
  (§4). Answering a prompt is easier than reading an error, saving a file and running the deploy
  again.
- **Asking once keeps later deploys silent and repeatable.** The spec becomes the one record of
  the layout, and every later deploy reads it.
- **No guessing.** A wrong guess deploys an app that looks alive but is wired wrongly, which is
  harder to notice than a question.
- **No cap costs nothing extra.** The spec and the in-VM proxy already handle a list of
  components (ADR-0020). A cap would add a rule without removing any work, and it would push
  ordinary apps with two backends to Container Deploy.

## Consequences
- **A prompt needs a person at a terminal.** The PRD's primary deploy input is an agent calling
  the CLI or the MCP tool (§7.3), where nobody can answer. The same questions need a form an agent
  can answer. The earlier proposal, a structured error that carries a draft spec, is the candidate.
- **PRD §6 says the user never has to say what is frontend and what is backend.** For a project
  with subfolders this question asks roughly that. Detection can still fill in a suggested answer
  so that the user only confirms it.
- **Memory is the practical limit on components.** Each server component is a running process in
  one VM of a fixed size (ADR-0015). Apps that mix Node and Python use the combined base image
  (ADR-0013).
- **Monorepo depth matters less,** because the user can name a folder at any depth.
- [04-detection-and-ambiguity.md](../../04-detection-and-ambiguity.md) and PRD §7.1 now describe
  the question, not the error.

## Defaults (the simplest option; the owner can change them)
- **When nobody is at a terminal,** as when an agent runs the CLI, the deploy fails with the same
  questions and a draft spec to save. This is the earlier proposal, kept for that one case.
- **Nook asks only when detection cannot tell the layout.** A simple app deploys without any
  question.

## Still open
- npm and pnpm workspaces: where `install` runs.
