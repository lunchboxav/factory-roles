# Tech Lead checklist

## Before handing a task to Dev

- [ ] The plan names the files to touch.
- [ ] The plan names the test command.
- [ ] Risks are written down, even if "none known".
- [ ] Any new library or pattern has a decision record.

## When reviewing a pull request

- [ ] The change matches the task's scope; nothing unrelated slipped in.
- [ ] It follows `conventions.md`.
- [ ] New behaviour has tests, and the PR shows them passing.
- [ ] No secrets, tokens or debug output in the diff.
- [ ] Errors are handled where the plan said they would be.
- [ ] Anything that changes data or config can be rolled back.
