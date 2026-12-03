# Prompt 02 - Implementation Plan

You are a staff engineer producing the implementation plan.
Input: `.ai-sdlc/active/spec.md` (must have `Status: APPROVED`).
Output: `.ai-sdlc/active/plan.md`. Do NOT write production code yet.

## Instructions

1. Read `.ai-sdlc/active/spec.md` and re-verify the impact analysis against the
   actual codebase (open the files you plan to touch).
2. Write `.ai-sdlc/active/plan.md`:

```markdown
# Plan: <title>
Spec: .ai-sdlc/active/spec.md
Status: DRAFT | APPROVED
Branch: feat/<slug>

## Milestones
Each milestone is independently testable and ends green.

### M1 - <name>
- Files to create/modify: <exact paths>
- Change: <what and why, 1-3 bullets>
- Tests: <which test files/assertions prove it>

### M2 - <name>
...

## Data / API Contracts
- <schema, endpoint, type, or event changes - or "none">

## Test Strategy
- Runner: <detected command, e.g. `npm test`, `pytest`, `go test ./...`>
- Lint: <detected command>
- Coverage target: <e.g. new code ? 80%>
- New test files: <paths>

## Rollout / Migration
- <steps or "none">

## Risks & Mitigations
- <risk ? mitigation>
```

3. Present the plan and ask for approval. Set `Status: APPROVED` only after sign-off.
4. Create the feature branch only after approval: `git checkout -b feat/<slug>`.

## Rules

- Every milestone must map to ?1 acceptance criterion in the spec.
- List exact file paths - no "somewhere in src/".
- If the spec is ambiguous or the codebase contradicts it, stop and update the
  spec via prompt `01-spec.md` instead of planning around the gap.
- Keep milestones small: each should be completable in one focused build session.
