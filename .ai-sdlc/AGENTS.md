# AI SDLC Agent Rules - library-management-database-system

This repository follows an automated, spec-driven SDLC pipeline.
All AI agents (Devin, Claude, Codex, Gemini, Copilot, Windsurf) MUST follow these rules.

## Non-negotiable rule

> **Never write production code without an approved `spec.md` and `plan.md`
> in `.ai-sdlc/active/`.**

If those files do not exist for the current feature, your first action is to run the
spec pipeline (`.ai-sdlc/prompts/01-spec.md`) - not to start coding.

## Repository layout

```
.ai-sdlc/
  AGENTS.md            # full agent rules (mirror of root AGENTS.md)
  prompts/
    01-spec.md         # requirements -> .ai-sdlc/active/spec.md
    02-plan.md         # spec.md -> .ai-sdlc/active/plan.md
    03-build.md        # TDD execution loop
    04-review-and-pr.md# audit diff, open PR
  active/              # work-in-progress feature lifecycle (one feature at a time)
  archive/             # completed feature folders, moved after PR merge
.github/
  workflows/ai-sdlc-gate.yml
  pull_request_template.md
```

## Pipeline

1. **Spec** - feed raw requirements or a GitHub issue into `.ai-sdlc/prompts/01-spec.md`.
   Output: `.ai-sdlc/active/spec.md` (user stories, acceptance criteria, edge cases, out-of-scope).
   Human approval required before proceeding.
2. **Plan** - run `.ai-sdlc/prompts/02-plan.md`. Output: `.ai-sdlc/active/plan.md`
   (atomic milestones, exact files, contracts, test strategy). Human approval required.
3. **Build** - run `.ai-sdlc/prompts/03-build.md`. Strict TDD:
   failing test ? minimal implementation ? run detected test + lint commands ?
   update `.ai-sdlc/active/status.md` after every milestone.
4. **Review & PR** - run `.ai-sdlc/prompts/04-review-and-pr.md`.
   Audit `git diff` vs the default branch, scan for secrets, run final checks,
   open a PR that links the source issue and the spec/plan.
5. **Archive** - after merge, move the feature folder from `active/` to `archive/`.

## Tech stack

Stack not yet detected - auto-detection table lives in `.ai-sdlc/prompts/03-build.md` and `.github/workflows/ai-sdlc-gate.yml`. Update this section once manifests are added.

## Coding conventions

- Conventional Commits: `feat:`, `fix:`, `chore:`, `docs:`, `test:`, `refactor:`
- One feature = one branch = one PR. Branch: `feat/<slug>` or `chore/<slug>`.
- Never commit secrets, tokens, `.env` files, or credentials.
- Keep diffs minimal and scoped to the approved plan.

## Test & lint policy

- Every milestone must leave the repo in a passing state for the detected test suite.
- If no test runner is detected, the build prompt must scaffold the minimal one
  for the detected stack before writing feature code.
- The `ai-sdlc-gate` GitHub Action is the source of truth for CI; do not weaken it.
