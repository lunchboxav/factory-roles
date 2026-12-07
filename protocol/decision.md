# Decision format

Choices with lasting effect go in `.factory/decisions/<date>-<short-name>.md`, one decision per file. Examples: a library, a data model, a folder structure, a product scope call.

```markdown
# Decision: <short title>

- Date: <YYYY-MM-DD>
- Status: proposed | approved | replaced by <file>
- Decided by: Didit | Tech Lead

## Context
<what forced the choice, in two or three sentences>

## Decision
<what we chose>

## Alternatives considered
- <option>: <why not>

## Consequences
- <what this makes easier or harder>
```

## Rules

- Big or hard-to-undo decisions stay `proposed` until Didit approves them.
- Never edit an approved decision to reverse it. Write a new one and set the old one to `replaced by <file>`.
