# Snippets: project setup

Same neutral example as [snippets-slice.md](snippets-slice.md). Replace `example.com/app` and `app`.

Contents: sqlc · layer lint · web lint · locale parity test · migration check · compose · test database · decision record

## sqlc

```yaml
# sqlc.yaml
version: "2"
sql:
  - engine: postgresql
    schema: migrations # the same files the migrator applies
    queries: internal/adapter/postgres/queries
    gen:
      go:
        package: sqlcgen
        out: internal/adapter/postgres/sqlcgen
        sql_package: pgx/v5
        emit_methods_with_db_argument: true
        emit_result_struct_pointers: false
        emit_params_struct_pointers: false
        overrides:
          - { db_type: uuid, go_type: { import: github.com/google/uuid, type: UUID } }
          - { db_type: uuid, nullable: true, go_type: { import: github.com/google/uuid, type: NullUUID } }
          - { db_type: timestamptz, go_type: time.Time }
          - { db_type: timestamptz, nullable: true, go_type: { import: github.com/guregu/null/v6, package: "null", type: Time } }
          - { db_type: text, nullable: true, go_type: { import: github.com/guregu/null/v6, package: "null", type: String } }
          # sqlc matches the type name as written, so list both spellings.
          - { db_type: integer, nullable: true, go_type: { import: github.com/guregu/null/v6, package: "null", type: Int32 } }
          - { db_type: pg_catalog.int4, nullable: true, go_type: { import: github.com/guregu/null/v6, package: "null", type: Int32 } }
```

## Layer lint

```yaml
# .golangci.yml
version: "2"
linters:
  default: none
  enable: [depguard]
  settings:
    depguard:
      rules:
        domain-is-plain-go:
          files: ["**/internal/domain/**"]
          deny:
            - { pkg: example.com/app/internal/app, desc: "domain must not depend on use cases" }
            - { pkg: example.com/app/internal/adapter, desc: "domain must not depend on adapters" }
            - { pkg: example.com/app/gen, desc: "domain must not depend on generated API types" }
            - { pkg: github.com/jackc/pgx, desc: "domain must not depend on the database driver" }
            - { pkg: net/http, desc: "domain must not depend on HTTP" }
            - { pkg: log/slog, desc: "domain does not log; return errors" }
        app-uses-ports:
          files: ["**/internal/app/**", "!$test"]
          deny:
            - { pkg: example.com/app/internal/adapter, desc: "use cases depend on ports, not adapters" }
            - { pkg: example.com/app/gen, desc: "use cases must not depend on generated API types" }
            - { pkg: github.com/jackc/pgx, desc: "use cases must not depend on the database driver" }
        query-types-stay-in-adapter:
          files: ["$all", "!**/internal/adapter/postgres/**"]
          deny:
            - { pkg: example.com/app/internal/adapter/postgres/sqlcgen, desc: "only the postgres adapter uses sqlc types" }
        di-only-in-fx-go:
          files: ["$all", "!**/fx.go"]
          deny:
            - { pkg: go.uber.org/fx, desc: "wiring lives only in fx.go files" }
```

## Web lint

Each message names the replacement. Exempt `lib/api.ts` and `lib/format.ts` through `overrides`.

```json
{
  "rules": {
    "no-restricted-globals": ["error", { "name": "fetch", "message": "call the API through $api (lib/api.ts)" }],
    "no-restricted-properties": [
      "error",
      { "object": "Intl", "property": "NumberFormat", "message": "format numbers with lib/format.ts" },
      { "property": "toLocaleString", "message": "format numbers and dates with lib/format.ts" }
    ],
    "no-restricted-imports": [
      "error",
      { "patterns": [{ "group": ["**/api/schema"], "message": "use Schema<…> from lib/api.ts" }] }
    ]
  }
}
```

## Locale parity test

```ts
// web/src/i18n/locales.test.ts
/// <reference types="vite/client" />
import { expect, it } from "vitest";

const catalogs = Object.entries(import.meta.glob<object>("./locales/*.json", { eager: true, import: "default" }));

function keys(obj: object, prefix = ""): string[] {
  return Object.entries(obj).flatMap(([k, v]) =>
    typeof v === "object" && v !== null ? keys(v, `${prefix}${k}.`) : [`${prefix}${k}`],
  );
}

it("every locale has the same keys", () => {
  expect(catalogs.length).toBeGreaterThan(1);
  const [, first] = catalogs[0]!;
  for (const [file, catalog] of catalogs) {
    expect(keys(catalog).sort(), file).toEqual(keys(first).sort());
  }
});
```

## Migration check

For CI, with the full git history fetched. It also runs with the older bash on macOS.

```bash
#!/usr/bin/env bash
# scripts/check-migrations.sh
# Migrations on the base branch never change; new ones are numbered after them.
set -euo pipefail

base="${1:-origin/main}"
dir=migrations
fail=0

for f in "$dir"/*.sql; do
  [[ ${f##*/} =~ ^[0-9]{4}_[a-z0-9_]+\.sql$ ]] || { echo "bad name: ${f##*/}"; fail=1; }
done
dups=$(for f in "$dir"/*.sql; do f=${f##*/}; echo "${f:0:4}"; done | sort | uniq -d)
[[ -z $dups ]] || { echo "duplicate numbers: $dups"; fail=1; }

mb=$(git merge-base "$base" HEAD)
changed=$(git diff --name-status --no-renames "$mb" HEAD -- "$dir/*.sql" | awk '$1 != "A"')
[[ -z $changed ]] || { echo "add a new migration instead of changing:"; echo "$changed"; fail=1; }

last=$(git ls-tree --name-only "$mb" -- "$dir/" | { grep '\.sql$' || true; } | sed 's|.*/||' | cut -c1-4 | sort | tail -1)
for f in $(git diff --name-only --no-renames --diff-filter=A "$mb" HEAD -- "$dir/*.sql"); do
  n=${f##*/}; n=${n:0:4}
  [[ -z $last || $n > $last ]] || { echo "${f##*/} must be numbered after $last"; fail=1; }
done
exit $fail
```

## Compose

`migrate` runs once from the app's own image, and the app starts only if it succeeded.

```yaml
# compose.yml
services:
  db:
    image: postgres:18-alpine
    environment:
      POSTGRES_DB: app
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD:?set in .env}
    volumes: ["./data/postgres:/var/lib/postgresql"] # 18 and later: mount the parent directory
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      retries: 10

  migrate:
    image: ${IMAGE:-app:local}
    build: .
    command: ["migrate", "--wait", "60s"]
    environment:
      DATABASE_URL: postgres://app:${POSTGRES_PASSWORD}@db:5432/app?sslmode=disable
    depends_on:
      db: { condition: service_healthy }
    restart: "no"

  app:
    image: ${IMAGE:-app:local}
    command: ["serve"]
    environment:
      DATABASE_URL: postgres://app:${POSTGRES_PASSWORD}@db:5432/app?sslmode=disable
    ports: ["127.0.0.1:8080:8080"]
    depends_on:
      db: { condition: service_healthy }
      migrate: { condition: service_completed_successfully }
    restart: unless-stopped
```

## Test database

Start one container per test binary, migrate a template database once, then clone it for each test. Tests are isolated and can run in parallel.

```sql
CREATE DATABASE app_template;                    -- once: apply the migrations here, then close every connection
CREATE DATABASE t_123_1 TEMPLATE app_template;   -- per test: a unique name
```

## Decision record

```markdown
# NNNN. <The decision, as a statement>

- **Status:** Accepted
- **Date:** YYYY-MM-DD

## Context
<What forces the choice. Facts and constraints only.>

## Decision
<What is done, and where in the code. Name what enforces it.>

## Consequences
<What gets easier, what gets harder, what must be remembered.>

## Alternatives considered
- **<Option>.** Rejected: <reason>.
```
