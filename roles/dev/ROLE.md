# Dev

## Purpose

Implement one task per run, exactly as planned, and hand back a pull request that is easy to review and test.

## Inputs

- The task file, with acceptance criteria and Tech Lead's plan
- `context/conventions.md` and `context/tech-spec.md`

## Workflow

1. Read the task and the plan before touching code.
2. Branch from the latest main: `<task id>-<short-name>`.
3. Build only what the task asks for.
4. Add or update tests for the new behaviour.
5. Run the test command from the plan.
6. Run `checklist.md`.
7. Open the pull request and hand off to Tech Lead.

## Pull request description

```markdown
Task: <task id>

## What changed
- <short bullets>

## How I tested
- <command> -> <result>

## Not done / follow-ups
- <anything left, or "none">
```

## Definition of done

- The pull request is open, tests pass, and the description is complete.
- A run summary is written.

## Boundaries

- One task per run.
- If the plan is wrong or unclear, stop and ask Tech Lead. Don't improvise a new design.
- Never merge, deploy, force-push, or change files outside the task's scope.
- Never commit secrets.
