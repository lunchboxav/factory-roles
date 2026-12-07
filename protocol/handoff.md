# Handoff format

Every handoff between bots is one message in the project's group chat, addressed to exactly one bot.

```text
Handoff: <task id>
To: @<role>
Goal: <one sentence>
Acceptance criteria: <link to the task file, or the list>
Read first: <files the bot needs>
Return: <what you need back, e.g. "PR link + run summary">
```

## Rules

- One recipient per handoff. If two bots need to act, send two handoffs.
- The task file is the source of truth. The handoff points to it and doesn't restate it.
- `Return` always includes a run summary path.
- If the receiving bot can't act on the handoff, it replies to the sender with what's missing and stops.
