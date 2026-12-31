# Repository Agent Bootstrap

This file is the repository-level entry for agents that support `AGENTS.md` instruction discovery.

This repository is dedicated to the design judgment foundation. Use `README.md` for design navigation: `foundations/`, `patterns/`, `prompts/`, `skills/`, and `review/`.

Older governance and agent-operation documents in this repository are historical reference only. They are not the current operating authority.

## Human authority and mutation boundary

Human GO comes only from explicit Human input.

An agent or Skill does not generate, infer, or proxy-consume Human GO.

Do not cross a workstream, repository, or authority boundary that the current Human instruction does not name.

Read-only work stays read-only. Write, merge, publish, print, deploy, promotion, Issue close, and pull request close require explicit authority for that action.

Missing, conflicting, or unavailable evidence remains `UNKNOWN / HOLD`.

## Readback before mutation

Before changing repository state, reconstruct the target from fresh evidence.

At minimum, identify:

- current `main` and the relevant branch or pull request;
- the Human instruction that authorizes the change;
- the exact files or GitHub items in scope;
- unresolved findings, missing evidence, and `UNKNOWN` state.

Do not treat a draft, a historical review, or repository presence as current authority.
