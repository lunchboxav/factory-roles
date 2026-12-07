# M0: Context

Goal: an approved PRD and tech spec before any code is written.

## M0-T1: Critique the brief
- Owner: PM
- Depends on: none
- Acceptance criteria:
  - [ ] A list of gaps, contradictions and uncheckable success criteria is sent to Boss.
  - [ ] Didit has answered every item, and the brief is updated.

## M0-T2: Write the PRD
- Owner: PM
- Depends on: M0-T1
- Acceptance criteria:
  - [ ] context/prd.md exists, with every requirement numbered.
  - [ ] Its first line is "Status: approved" (set by Didit).

## M0-T3: Write the tech spec
- Owner: Tech Lead
- Depends on: M0-T2
- Acceptance criteria:
  - [ ] context/tech-spec.md exists, including the test command.
  - [ ] Key choices are recorded in decisions/.
  - [ ] Its first line is "Status: approved" (set by Didit).

## M0-T4: Plan Milestone 1
- Owner: PM, then Tech Lead
- Depends on: M0-T3
- Acceptance criteria:
  - [ ] A tasks/M1-<name>.md file exists, with acceptance criteria and a plan for every task.
