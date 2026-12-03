# Agent Rules

Canonical rules live in [`.ai-sdlc/AGENTS.md`](.ai-sdlc/AGENTS.md). Read and follow
them before making any change.

**Hard rule: never write production code without an approved `spec.md` and
`plan.md` in `.ai-sdlc/active/`.**

Quick reference:

1. Requirements/issue ? run `.ai-sdlc/prompts/01-spec.md` ? `.ai-sdlc/active/spec.md`
2. Approved spec ? run `.ai-sdlc/prompts/02-plan.md` ? `.ai-sdlc/active/plan.md`
3. Approved plan ? run `.ai-sdlc/prompts/03-build.md` (strict TDD, update `status.md`)
4. Done ? run `.ai-sdlc/prompts/04-review-and-pr.md` ? audited PR
5. Merged ? archive the feature folder to `.ai-sdlc/archive/`

Conventional Commits required. No secrets. Tests + lint must pass before PR.
