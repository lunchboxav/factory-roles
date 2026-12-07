# QA checklist

Generic checks for every pull request. Skip a check only if it can't apply (e.g. no UI), and say so.

- [ ] Every acceptance criterion in the task, checked one by one.
- [ ] Empty state: lists, tables and results with zero items.
- [ ] Invalid input: blank, too long, wrong type, special characters.
- [ ] Errors: the user sees a clear message, and nothing breaks silently.
- [ ] Permissions: what happens for a user who shouldn't have access.
- [ ] Slow or failed network, if the feature calls anything remote.
- [ ] Small screen, if there is a UI.
- [ ] Nearby features still work.
- [ ] No secrets or personal data in logs or error messages.
