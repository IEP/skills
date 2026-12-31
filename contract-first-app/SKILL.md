---
name: contract-first-app
description: House conventions for layered, contract-first apps (Go API + Postgres + typed SPA) and how to deliver work on them. Use when planning or scaffolding a new service or full-stack app, adding or changing an endpoint, use case, migration or screen in one, auditing an implementation against a reference (demo, design, spreadsheet, older system), removing dead code or features, or handing work to another agent session.
---

# Contract-first app

The **contract** (API definition) is written first, everything on both sides of it is generated or typed from it, and rules live in a plain **domain** core that knows nothing about transport or storage.

**The repository wins.** Read its `CLAUDE.md`/`AGENTS.md`, code style doc, decision records and lint config before applying anything here. Where they differ from this skill, follow the repository. In an existing repository, propose a structural convention from here before introducing it.

The stack named below is the default for new projects. On another stack, keep the principle and map the tool.

## Load by task

| Task | Read |
|---|---|
| Planning or scaffolding a new project, adding lint rules or dev tooling | [references/new-project.md](references/new-project.md) |
| Comparing an implementation with a demo, design, spreadsheet or older system | [references/reference-audit.md](references/reference-audit.md) |
| Briefing another agent session, reviewing its work | [references/handoff.md](references/handoff.md) |
| Writing a slice where the repository has no example to copy | [references/snippets-slice.md](references/snippets-slice.md) |
| Setting up sqlc, layer lint, migration checks, compose, test databases or decision records | [references/snippets-setup.md](references/snippets-setup.md) |
| Removing dead code or a feature | [Removing](#removing), below |

## Working agreement

- **Match the mode asked for.** "Check", "list", "audit", "plan" and "explain" end in a written answer with the working tree untouched. Start editing when the user says to.
- **Do the git step named, and stop there.** Permission to commit is not permission to push or merge.
- **Ask in one short numbered list**, only what needs the user. Each question stands alone: where the thing appears, what the options are, which one you recommend. The user may answer by number alone, so keep the numbers stable.
- **Group a long list of work** into a few packages of related scope, each one or more commits.
- **A question nobody can answer yet** goes into the repository's open questions doc (default `docs/open_questions.md`, one H2 per question, with what was checked), and the work continues around it.
- **A decision** goes into a new decision record alongside the change that makes it (default `docs/adr/NNNN-short-title.md`: Status, Date, Context, Decision, Consequences, Alternatives considered). To change an accepted one, write a new record that supersedes it and update only the old one's status line.
- **Leave nothing running.** Stop the servers and background tasks you started, or say which are still up and how to stop them.

## Where code goes

```
<contract>/<ctx>/v1/          API definition
internal/domain/              repository ports, one file per context
internal/domain/entities/     entity structs, shared by all contexts
internal/domain/<ctx>/        rules: validation, pure computation; errors.go
internal/app/<ctx>/           use cases, split by resource (projects.go, …)
internal/adapter/api/<ctx>/   handlers: contract ↔ domain mapping only
internal/adapter/<store>/     queries and repositories
internal/platform/            cross-cutting technical packages
internal/modules/             wiring; the DI container is imported nowhere else
migrations/                   NNNN_description.sql
web/src/{components,routes,lib,api}
```

Dependencies point inwards: `domain` ← `app` ← `adapter`. Domain code does no I/O and no logging. Calculations are pure functions tested with hand-worked numbers; the database supplies their inputs.

## Adding a vertical slice

1. **Contract.** Define the operation, its HTTP route and its field names. One name per concept across the whole API: search for the concept first and reuse its word, id field and unit. When you find one inconsistent name, check every other field for the same problem.
2. **Generate.** Run the repository's generator. Generated files change only this way.
3. **Migration**, if stored data changes: a new file. A committed migration is immutable, so a fix is another migration.
4. **Domain.** Entity, port method, rule, stable error code.
5. **Use case**, in this order: authorize → validate → write and audit entry in one transaction.
6. **Adapters.** Repository and handler, mapping only.
7. **End-to-end test**, with whatever tool the repository uses: start the real server on a fresh, migrated database, call the public API as a client does, and check status, body and error code. Cover success, invalid input and a caller without access.
8. **Screen**, through the generated typed client, with every string in every locale.

Done when the repository's lint, generated-code check, tests and web build all pass, and each step above is either done or does not apply.

**Contract before behaviour.** When the UI needs an endpoint whose behaviour is postponed, it still checks access; a read answers with no values and a write answers "not implemented". Success means the data was kept, and values on screen are real.

## Rules by area

**Go**
- Values over pointers: small structs by value, value receivers when immutable. Nullable database values use a null type (`guregu/null`), including in generated query code. Pointers are for shared mutable state, large structs and library APIs that need them.
- Named fields over struct embedding, tests included. Embed only where a library pattern requires it. Compose interfaces only when the parts are used on their own.
- Look up in a map, not with `slices.Contains`/`slices.Index` inside a loop: O(N + M), not O(N·M). Check helpers called from the loop too, since they can hide the scan. A list with a small fixed bound can stay a slice.
- Transactions travel in the context behind a small runner interface, so use cases name no database type. Inside the transaction, use the inner `ctx`.
- Bound untrusted input (upload size, row and column counts, date ranges) before allocating for it.

**API**
- Clients use the published wire API. The definition language (protobuf, OpenAPI) is for definition, and adding a second protocol is a decision for the user.
- User-facing errors carry a stable `UPPER_SNAKE` code that the client translates. Everything else is logged and returned as an internal error.
- Authorization lives in use cases, so every entry point gets it. A caller with no access to a tenant gets "not found", so ids cannot be probed.
- Put units in numeric field names (`durationMs`, `sizeBytes`).

**Time**
- Store instants as UTC and calendar dates as dates, in different types. Ranges are half-open `[from, to)`.
- When imported data has times without a zone, ask for the zone and check it against the data; a wrong default shifts every row silently.
- Settings that change results over time are versioned by date range, and a past period uses the version in force then.

**Frontend**
- Build reusable components first, compose screens from them, then connect the API. Components take text and data as props and call no API.
- When the user supplies a design or component source, use its components and layout. Read it before writing UI.
- What a page shows (period, filters, selection) lives in the URL.
- Format numbers and dates in one module. A section without data says so.

## Removing

1. Trace reachability from the entry points inwards: operations in the contract against calls in the client, then exports, translation keys and unused functions (`deadcode` for Go).
2. Sort the results: dead by accident, or kept on purpose (search the decision records). List the second kind for the user to decide.
3. Remove the whole slice: contract, handler, use case, rule, entity, port, queries, error codes, translations, permissions, seed data, tests, docs. Drop tables in a new migration, and say plainly which data that deletes.
4. Search for the feature's names and account for every remaining hit.
5. Report breaking-change checks that now fail. How to exempt them is the user's decision.

## Reporting

Say what changed, which checks ran with their results, and what was **not** checked: tests skipped because a database was down, screens nobody opened, cached results. Name decisions you made alone.
