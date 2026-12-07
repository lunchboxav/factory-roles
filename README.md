# factory-roles

The shared rules for Didit's software factory. Six bots work from this repo:

| Bot | Where it runs | Job |
| --- | --- | --- |
| Boss | Grok | Routes work, tracks status, reports to Didit. Never writes code. |
| PM | Grok | Brief critique, PRD, milestones, tasks with acceptance criteria. |
| Tech Lead | Grok | Tech spec, task plans, reviews Dev's pull requests. |
| Dev | Grok | Implements one task per run on a branch, opens a pull request. |
| QA | Grok | Tests pull requests against acceptance criteria, gives pass or fail. |
| Sparring | Grok private chat (or a Claude Project) | Brainstorms an idea into a brief. Never touches repos. |

## The idea in four lines

1. **This repo holds the rules.** Each project repo holds its own state in a `.factory/` folder.
2. **Projects pin a version.** A project's `.factory/factory.yaml` names a tag of this repo (`roles_version`). A rule change only reaches a project when you bump that pin.
3. **Bot profiles are loaders.** `profiles/` holds one file per bot. Each bot is told once to remember where its file lives, and it re-reads that file at the start of every task, so editing the file updates the bot. Nothing is pasted.
4. **Lessons flow back by pull request.** Bots log lessons in their project. Boss collects the candidates weekly and opens a pull request here. You review, merge and tag.

## Layout

```text
factory-roles/
├── profiles/             paste-once loaders, one per bot
├── roles/
│   ├── pm/               ROLE.md, checklist.md, skills/
│   ├── tech-lead/
│   ├── dev/
│   ├── qa/
│   └── sparring/
├── manager/
│   ├── ROLE.md           Boss rules
│   └── projects.yaml     group chat name -> project checkout
├── protocol/             formats every bot writes
│   ├── handoff.md
│   ├── run-summary.md
│   ├── decision.md
│   └── lesson.md
├── templates/
│   ├── brief.md          the brief template
│   └── project/.factory/ starter folder for every new project repo
└── CHANGELOG.md
```

## Who can change this repo

- **Didit:** merges pull requests and tags releases.
- **Boss:** may commit `manager/projects.yaml` directly when it starts a project. Every other change goes on a `boss/<date>-<what>` branch as a pull request.
- **All other bots:** never commit here. If a rule looks wrong, they log a lesson with `scope: candidate`.

## First-time setup

1. Create a GitHub repo called `factory-roles` and push this folder to it.
2. Tag the first release: `git tag v0.1.0 && git push --tags`.
3. On the Grok cloud computer, clone it to `~/work/factory-roles`.
4. Give the cloud computer GitHub access with a fine-grained token limited to the factory repos. Enter it through Grok's secure secret card, never in chat. All bots share the computer, so one token serves them all.
5. Create the six bots in Grok (+ New Bot). Personal bots have no instructions field, so send each one this first message, with its own name and file:

   ```text
   You are <Bot> in my software factory. Remember this permanently:
   1. Your full instructions are in ~/work/factory-roles/profiles/<file>.md.
   2. At the start of every task, run: git -C ~/work/factory-roles pull
      Then read that file and follow it exactly.
   3. If that file and your memory disagree, the file wins. Don't save any other rules to memory.
   Confirm by summarizing your role in three lines.
   ```

6. Create a group chat per project with Boss, PM, Tech Lead, Dev and QA. Your private chat with Boss is HQ.

## Starting a new project

1. **Brief.** Write it yourself from `templates/brief.md`, or brainstorm it with Sparring. Change its first line to `Status: approved` when you're happy.
2. **Setup.** In HQ, tell Boss: "start project X with this brief". Boss creates the repo from `templates/project/`, saves the brief, adds the project to `manager/projects.yaml` and opens a group chat with the same name.
3. **Milestone 0.** PM critiques the brief, then writes `prd.md`. Tech Lead writes `tech-spec.md`. You approve both.
4. **Build.** Only now does PM write tasks and Dev start.

## Releasing a rule change

1. Review the pull request. Watch for rules that contradict existing ones, checklists growing past a page or two, and rules that belong in `protocol/` because they apply to every role.
2. Merge, move the `Unreleased` entries in `CHANGELOG.md` under a new version, and tag it (`v0.2.0`).
3. Bump `roles_version` in one project first. Watch a few runs, then bump the rest.

## Naming conventions

| What | Pattern | Example |
| --- | --- | --- |
| Run summary | `runs/<date>-<role>-<n>.md` | `runs/2026-12-07-qa-01.md` |
| Decision | `decisions/<date>-<short-name>.md` | `decisions/2026-12-07-scanner-stays-passive.md` |
| Task file | `tasks/<milestone>-<short-name>.md` | `tasks/M1-first-scan.md` |
| Lesson entry | `L-<date>-<n>` heading in `lessons/<role>.md` | `L-2026-12-07-01` |
| Dev branch | `<task id>-<short-name>` | `M1-T3-scan-headers` |
| Commit to `.factory/` | `<role>: <task id> <what>` | `qa: M1-T3 verdict pass` |
| Release of this repo | Semantic version tag | `v0.4.0` |

## The one rule that holds it together

Bots keep pointers in memory, never rules. Rules live in this repo; project facts and decisions live in the project's `.factory/`. If Git and a bot's memory disagree, Git wins.
