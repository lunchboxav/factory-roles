# Lesson format

Bots append lessons to `.factory/lessons/<role>.md` in the project repo, newest at the bottom.

```markdown
## L-<date>-<n>
- role: <role the lesson is for>
- scope: local | candidate
- trigger: correction | failure | self
- evidence: runs/<run file>
- rule: <one instruction an agent can follow>
- why: <what went wrong or what was learned>
```

Optional, added later by Boss: `- promoted: <tag>`.

## Fields

- **scope**
  - `local`: only true for this project ("Benteng scans must stay passive").
  - `candidate`: would be true in a project that doesn't exist yet ("test empty states").
  - Test: would this still hold in a brand-new project? Yes means candidate.
- **trigger**, strongest first
  - `correction`: Didit corrected a bot.
  - `failure`: something was caught later (by QA, CI, Tech Lead review).
  - `self`: the bot noticed on its own.
- **evidence**: required. A lesson without evidence is never promoted.
- **rule**: specific and actionable. "Be more careful" is not a rule; "Test every list view with zero items" is.

## Example

```markdown
## L-2026-12-07-01
- role: qa
- scope: candidate
- trigger: correction
- evidence: runs/2026-12-06-qa-03.md
- rule: Test every list view with zero items before marking done.
- why: Shipped a blank page on the empty scan-history view.
```
