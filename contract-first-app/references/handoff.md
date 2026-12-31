# Hand-off to another session

Use this when the user asks for a separate session or subagent. Otherwise prefer one main agent.

**Roles:** the worker edits and reports. The reviewer (you) reviews and commits. The worker leaves its work uncommitted so the reviewer reads one working tree. Both share that tree, so leave it alone while the worker runs, or give the worker its own worktree.

## 1. Write the brief

The worker knows only what the brief says. Write it to a file outside the repository:

```markdown
You are <task> in this repo (<name>). Another session will review your work when you finish.

## Before you start
- Read <code style doc> and <the decision records that bear on this>.
- Create branch <name> from <base> and work there. Do not commit or push: the reviewer reads the working tree.
- <House rules this task is likely to break: generated code, migrations, locales, value types.>

## What to do
<Numbered. Each: the problem, file:line, and what is wanted. Give the outcome and leave the method open.>

Out of scope: <list>

## Checks
<Exact commands.> Do not stop while a check fails because of your change. If you cannot run one, say so plainly.
<Expected failures, and what to report instead of working around them.>

## When you are done
Print a short report: each item, fixed or not and how; checks with results; anything kept, and why; anything you decided on your own.
Then notify the reviewer: <exact command>. If only a person can decide something, send the question the same way and wait.
```

## 2. Start it

Use the model the user named and the session tool they use. With a subagent, completion is reported automatically. With a terminal multiplexer, load its skill for the commands, open the worker in a named background tab, capture its screen once to confirm it started, and put your own pane's id in the notify command. Then tell the user where it runs, its scope and what you left out, and stop polling.

## 3. Review

- Read the report, then the diff: rules, queries, migrations and decision records line by line.
- Run the checks yourself. The worker's results are a claim. Force a fresh run where a result came from a cache.
- Small problems: fix them. Larger ones: send a follow-up to the same session, with the same flow.
- Tell the user which parts you read and which only the tests cover.

Done when every item in the brief is accounted for and your own check run passes. Then close the worker's tab, and commit or push as far as the user has asked.
