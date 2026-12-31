# New project

## Plan first

Write the plan to a file (`docs/PLAN.md`) and get it approved before writing code. Done when it covers:

- **Baseline:** what is taken from the existing system or reference, what is dropped, and what changes. Go through its entities and fields one by one.
- **Contexts:** a few bounded contexts, with the entities of each.
- **Golden figures:** numbers from the reference (spreadsheet, old system) that the new one must reproduce, with their formulas read from the source. These become tests.
- **Milestones:** each one shippable, starting with a skeleton that builds, lints, migrates, serves and passes CI.
- **Open questions:** see the working agreement in `SKILL.md`.

When the plan is delivered, archive it. Later decisions go in decision records.

## Default stack

Confirm it with the user, and check current versions in the documentation instead of relying on memory.

| Concern | Default |
|---|---|
| API | Protobuf with `google.api.http` rules, served as REST by vanguard; OpenAPI generated from it |
| Persistence | Postgres, sqlc, pgx |
| Wiring | uber/fx, imported only in `fx.go` files |
| CLI | cobra: `serve`, `migrate`, admin commands; dev-only commands behind a build tag |
| Migrations | Forward-only SQL files embedded in the binary; advisory lock, checksum drift check, one transaction per file |
| SPA | React and TypeScript, TanStack Query over a client typed from the OpenAPI file, embedded in the binary |
| Go style | Uber Go Style Guide |
| End to end | Tests that call the running server's public API; one isolated database per test |

Starting files for these are in [snippets-setup.md](snippets-setup.md) and [snippets-slice.md](snippets-slice.md). Have the generated-code check fail if `pgtype` appears in sqlc output: it means an override is missing.

## Development commands

One bootstrap command, then one run command. The user should never have to export a variable that a config file already holds.

| Target | Contract |
|---|---|
| `dev-setup` | Checks tools; creates `.env` (random secrets), config and compose override from examples; installs dependencies. Safe to rerun: keeps existing files, reports disagreements |
| `dev-local` | Database in a container, server and web dev server on the host, reading the config file |
| `dev-seed` | Demo user and realistic data; a rerun keeps edits; prints the login |
| `dev` | The whole stack in containers; a one-shot `migrate` service finishes before the app starts |
| `gen`, `gen-check` | Regenerate; fail when generated code is stale |
| `lint`, `fmt`, `test` | The same commands CI runs |

Dev servers listen on localhost only, since demo passwords are public. Seed credentials for a remote reference come from environment variables. Pin tool versions.

## Make rules executable

A convention that can be checked becomes a lint rule, with the reason in its message. Prose is for the rest. In order of effort:

1. **Existing linters:** `depguard` for the layer directions, plus `testpackage`, `recvcheck`, `sloglint`, `exhaustive`, `nolintlint` (reason required), `modernize`, line and file length limits.
2. **Tests over the contract:** every operation has a route; field names follow the naming rules.
3. **Scripts:** migrations on the main branch are unchanged, and numbers are unique and increasing.
4. **Custom analyzers**, for project rules nothing else covers: error codes missing a translation, queries bypassing the transaction, struct embedding outside an allowlist.

To derive rules in an existing codebase, look for what the code already does consistently, propose the list, and add the approved ones with their violations fixed. Turn a disabled rule back on by fixing the code.

## Documents

- `docs/CODESTYLE.md`: where code goes, conventions, the everyday commands.
- `docs/adr/`: one file per decision, no index.
- `docs/open_questions.md`.
