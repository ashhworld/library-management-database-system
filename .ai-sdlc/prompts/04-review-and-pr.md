# Prompt 04 - Review & Pull Request

You are the reviewer of record. All milestones in `plan.md` are DONE and tests/lint
are green. Your job: audit the diff, then open a GitHub Pull Request.

## 1. Spec compliance audit

- `git diff main...HEAD` (or the repo's default branch) - review every changed file.
- Build a checklist mapping each diff hunk to an acceptance criterion in `spec.md`.
- Flag anything in the diff NOT covered by the spec ? either justify it in the PR
  or remove it.
- Confirm `status.md` shows all milestones DONE.

## 2. Security & hygiene scan

- Search the diff for secrets: tokens, API keys, passwords, private keys, `.env`
  contents, connection strings. Use patterns like `ghp_`, `gho_`, `sk-`,
  `-----BEGIN`, `password=`, `api_key`.
- Check for debug leftovers: `console.log`/`print` spam, `TODO`/`FIXME`/`HACK`,
  commented-out code blocks, hardcoded localhost URLs.
- Confirm no files outside the plan's scope were touched.

## 3. Final verification

- Run the detected test and lint commands one last time on the branch.
- If the repo has the `ai-sdlc-gate` workflow, ensure the branch will pass it
  (same commands the workflow runs).

## 4. Open the PR

- Push the branch: `git push -u origin feat/<slug>`
- Create the PR with `gh pr create` (or GitHub API) using the PR template:

```markdown
## Summary
<2-3 sentences: what and why>

## Spec & Plan
- Spec: `.ai-sdlc/active/spec.md` - <link or path>
- Plan: `.ai-sdlc/active/plan.md` - <link or path>
- Closes #<issue>   (only if a source issue exists)

## Changes
- <bullet per milestone>

## Test Verification
- [ ] `<test command>` - pass
- [ ] `<lint command>` - pass
- [ ] New/updated tests cover all acceptance criteria

## Spec Compliance Checklist
- [ ] Every acceptance criterion in spec.md is satisfied
- [ ] No out-of-scope changes in diff
- [ ] No secrets or debug leftovers
```

## Rules

- PR title: conventional commit style, e.g. `feat(<scope>): <summary>`.
- Never merge the PR yourself - human approval required.
- After the PR is merged by a human, move `.ai-sdlc/active/<feature>/` to
  `.ai-sdlc/archive/<feature>/` in a follow-up `chore:` commit.
