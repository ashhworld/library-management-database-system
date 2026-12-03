# Claude / AI Agent Rules

This file mirrors [AGENTS.md](AGENTS.md). The canonical ruleset is
[`.ai-sdlc/AGENTS.md`](.ai-sdlc/AGENTS.md) - read it first.

Non-negotiable: never write production code without an approved
`.ai-sdlc/active/spec.md` and `.ai-sdlc/active/plan.md`.

Pipeline: spec (`01-spec.md`) ? plan (`02-plan.md`) ? TDD build (`03-build.md`)
? review & PR (`04-review-and-pr.md`) ? archive. Conventional Commits, no secrets,
tests and lint must pass. See `.ai-sdlc/` for the full pipeline prompts.
