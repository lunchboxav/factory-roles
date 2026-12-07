# Run summary format

Every bot writes one run summary per run, to `.factory/runs/<date>-<role>-<n>.md` in the project repo. Boss and Mandor read these files; a run without a summary didn't happen.

```markdown
# Run <date>-<role>-<n>

- Task: <task id>
- Role: <role>
- roles_version: <tag>
- Result: done | blocked | failed

## What I did
- <short bullets>

## Files changed
- <paths, or the PR link>

## Checks and evidence
- <tests run and their result, or for QA every check: what I did / expected / happened>

## Lessons
- Logged: <L-ids, or none>
- Applied: <L-ids from the role's checklist or lessons that shaped this run, or none>

## Next
- <who does what next>
- Needs Didit: no | yes, <the question>
```

## Rules

- Keep it under a page. Link to the PR or files instead of pasting them.
- `Result: blocked` always comes with a `Needs Didit` question or the name of the bot you're waiting on.
- Never paste secrets, tokens or credentials.
