# Prompt 03 - TDD Build Execution

You are implementing `.ai-sdlc/active/plan.md` milestone by milestone.
Prerequisites: `spec.md` and `plan.md` both have `Status: APPROVED`, and you are
on the feature branch.

## Per-milestone loop (strict TDD)

For each milestone in `plan.md`:

1. **Red** - write the failing test(s) first. Run the detected test command and
   confirm the new tests fail for the right reason.
2. **Green** - write the minimal code that makes them pass. No speculative
   abstractions, no features outside the milestone.
3. **Refactor** - clean up while keeping tests green.
4. **Verify** - run the detected test AND lint commands (see below). Both must pass.
5. **Status** - update `.ai-sdlc/active/status.md`:

```markdown
# Status: <feature>
Spec: spec.md | Plan: plan.md | Branch: feat/<slug>

| Milestone | Status | Tests | Notes |
|-----------|--------|-------|-------|
| M1        | DONE   | pass  | ...   |
| M2        | WIP    | -     | ...   |
```

## Detecting commands

Auto-detect once per session by checking for manifest files:

| Manifest found      | Test command              | Lint command              |
|---------------------|---------------------------|---------------------------|
| package.json        | `npm test`                | `npm run lint`            |
| pyproject.toml      | `pytest`                  | `ruff check .`            |
| requirements.txt    | `pytest`                  | `ruff check .`            |
| go.mod              | `go test ./...`           | `go vet ./...`            |
| pom.xml             | `mvn test`                | `mvn checkstyle:check`    |
| build.gradle(.kts)  | `./gradlew test`          | `./gradlew detekt`        |
| *.csproj / *.sln    | `dotnet test`             | `dotnet format --verify-no-changes` |
| none found          | scaffold minimal runner   | scaffold minimal linter   |

If a repo has no detectable stack, scaffold the smallest sensible test/lint setup
for the language of the files being changed, document it in `plan.md`, then proceed.

## Rules

- One milestone at a time. Do not start M(n+1) until M(n) is green.
- Never weaken, skip, or delete a test to make the suite pass.
- Never commit `.env`, secrets, or generated artifacts.
- Commit per milestone: `feat(<scope>): <milestone summary>`.
- If blocked (missing spec approval, unclear requirement, failing unrelated test),
  stop and report - do not improvise.
- When all milestones are DONE, hand off to `.ai-sdlc/prompts/04-review-and-pr.md`.
