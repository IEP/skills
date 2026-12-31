# Snippets: one vertical slice

A neutral example: a `workspace` (the tenant) owns `projects`. Replace the names, `example.com/app` and `acme` with the project's own. In a repository that already has these pieces, copy its versions instead.

Contents: contract · migration and queries · errors · authorization · transactions · domain · use case · repository · use case test · typed client

## Contract

Ids come from the path. The resource is the body, and its own ids are output only, so a body cannot redirect a write.

```proto
// proto/acme/project/v1/project.proto
syntax = "proto3";

package acme.project.v1;

import "google/api/annotations.proto";
import "google/api/field_behavior.proto";

// ProjectService manages the projects of a workspace.
service ProjectService {
  rpc ListProjects(ListProjectsRequest) returns (ListProjectsResponse) {
    option idempotency_level = NO_SIDE_EFFECTS;
    option (google.api.http) = {get: "/api/v1/workspaces/{workspace_id}/projects"};
  }
  rpc CreateProject(CreateProjectRequest) returns (CreateProjectResponse) {
    option (google.api.http) = {
      post: "/api/v1/workspaces/{workspace_id}/projects"
      body: "project"
    };
  }
  // An action on a resource is a :verb. It has a body only if it has fields
  // outside the path.
  rpc SetProjectArchived(SetProjectArchivedRequest) returns (SetProjectArchivedResponse) {
    option (google.api.http) = {
      post: "/api/v1/workspaces/{workspace_id}/projects/{project_id}:setArchived"
      body: "*"
    };
  }
}

message Project {
  string id = 1 [(google.api.field_behavior) = OUTPUT_ONLY];
  string workspace_id = 2 [(google.api.field_behavior) = OUTPUT_ONLY];
  string name = 3;
  optional string note = 4;
}

message ListProjectsRequest {
  string workspace_id = 1;
}
message ListProjectsResponse {
  repeated Project projects = 1;
}
message CreateProjectRequest {
  string workspace_id = 1;
  Project project = 2;
}
message CreateProjectResponse {
  Project project = 1;
}
message SetProjectArchivedRequest {
  string workspace_id = 1;
  string project_id = 2;
  bool archived = 3;
}
message SetProjectArchivedResponse {
  Project project = 1;
}
```

## Migration and queries

```sql
-- migrations/0001_project.sql
CREATE TABLE project (
    id           uuid PRIMARY KEY DEFAULT gen_random_uuid(),
    workspace_id uuid NOT NULL,
    name         text NOT NULL,
    note         text,
    archived_at  timestamptz,
    CONSTRAINT project_workspace_name_key UNIQUE (workspace_id, name)
);

CREATE TABLE audit_log (
    id           bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    actor_id     uuid NOT NULL,
    workspace_id uuid NOT NULL,
    action       text NOT NULL,
    entity_id    uuid NOT NULL,
    at           timestamptz NOT NULL DEFAULT now()
);
```

Every query filters by tenant, even when it has the primary key.

```sql
-- internal/adapter/postgres/queries/project.sql
-- name: ListProjects :many
SELECT * FROM project WHERE workspace_id = $1 ORDER BY name;

-- name: CreateProject :one
INSERT INTO project (workspace_id, name, note) VALUES ($1, $2, $3) RETURNING *;

-- name: InsertAudit :exec
INSERT INTO audit_log (actor_id, workspace_id, action, entity_id) VALUES ($1, $2, $3, $4);
```

## Errors

The kind picks the transport status, the code is what the client translates, and the message is for logs. The API adapter maps this type; any other error is logged there and sent as a bare internal error.

```go
// internal/platform/apperr/apperr.go
package apperr

import "errors"

// Kind classifies an error for transport mapping.
type Kind uint8

// Kinds start at one, so the zero value is never valid.
const (
	KindInvalidArgument Kind = iota + 1
	KindNotFound
	KindAlreadyExists
	KindUnauthenticated
	KindPermissionDenied
	KindUnimplemented
)

// Error is an application error with a stable code. It is a small value type.
type Error struct {
	Kind    Kind
	Code    string
	Message string
}

// New returns an Error.
func New(kind Kind, code, message string) Error {
	return Error{Kind: kind, Code: code, Message: message}
}

func (e Error) Error() string { return e.Code + ": " + e.Message }

// Is matches by code, so errors.Is works with values declared by New.
func (e Error) Is(target error) bool {
	var t Error
	return errors.As(target, &t) && t.Code == e.Code
}

// Errors shared by all contexts.
var (
	ErrUnauthenticated  = New(KindUnauthenticated, "UNAUTHENTICATED", "authentication required")
	ErrPermissionDenied = New(KindPermissionDenied, "PERMISSION_DENIED", "permission denied")
	ErrNotFound         = New(KindNotFound, "NOT_FOUND", "not found")
	ErrNotImplemented   = New(KindUnimplemented, "NOT_IMPLEMENTED", "not implemented yet")
)
```

## Authorization

Middleware only attaches the principal. `Require` decides, and an outsider gets the same answer as for a tenant that does not exist.

```go
// internal/platform/authz/authz.go
package authz

import (
	"context"

	"github.com/google/uuid"

	"example.com/app/internal/platform/apperr"
)

// Role is a role within one workspace.
type Role string

// Roles.
const (
	RoleAdmin  Role = "admin"
	RoleViewer Role = "viewer"
)

// Permission is an action within a workspace.
type Permission uint8

// Permissions start at one, so the zero value grants nothing extra.
const (
	PermRead Permission = iota + 1
	PermProjectManage
)

// Can is the single source of truth for what a role may do.
func (r Role) Can(p Permission) bool {
	switch r {
	case RoleAdmin:
		return true
	case RoleViewer:
		return p == PermRead
	}
	return false
}

// Principal is the authenticated caller, with a role per workspace.
type Principal struct {
	UserID uuid.UUID
	Roles  map[uuid.UUID]Role
}

type ctxKey struct{}

// WithPrincipal returns ctx carrying p.
func WithPrincipal(ctx context.Context, p Principal) context.Context {
	return context.WithValue(ctx, ctxKey{}, p)
}

// Require returns the principal if it holds perm in the workspace.
func Require(ctx context.Context, workspaceID uuid.UUID, perm Permission) (Principal, error) {
	p, ok := ctx.Value(ctxKey{}).(Principal)
	if !ok {
		return Principal{}, apperr.ErrUnauthenticated
	}
	role, member := p.Roles[workspaceID]
	if !member {
		return Principal{}, apperr.ErrNotFound // ids cannot be probed
	}
	if !role.Can(perm) {
		return Principal{}, apperr.ErrPermissionDenied
	}
	return p, nil
}
```

When a role sees only some rows, build the allowed ids once as a `map[uuid.UUID]struct{}` and filter against it, so a list costs O(N + M).

## Transactions

```go
// internal/platform/tx/tx.go
package tx

import (
	"context"
	"errors"
	"fmt"

	"github.com/jackc/pgx/v5"
	"github.com/jackc/pgx/v5/pgconn"
	"github.com/jackc/pgx/v5/pgxpool"
)

// Runner runs fn in a transaction. Use cases depend on this interface.
type Runner interface {
	Do(ctx context.Context, fn func(ctx context.Context) error) error
}

// DBTX is what sqlc code needs; the pool and a transaction both satisfy it.
type DBTX interface {
	Exec(ctx context.Context, sql string, args ...any) (pgconn.CommandTag, error)
	Query(ctx context.Context, sql string, args ...any) (pgx.Rows, error)
	QueryRow(ctx context.Context, sql string, args ...any) pgx.Row
}

type ctxKey struct{}

// Manager implements Runner on a pool.
type Manager struct{ pool *pgxpool.Pool }

// NewManager returns a Manager.
func NewManager(pool *pgxpool.Pool) Manager { return Manager{pool: pool} }

// Do runs fn in a transaction. A nested call joins the outer one.
func (m Manager) Do(ctx context.Context, fn func(ctx context.Context) error) error {
	if _, ok := ctx.Value(ctxKey{}).(pgx.Tx); ok {
		return fn(ctx)
	}
	t, err := m.pool.Begin(ctx)
	if err != nil {
		return fmt.Errorf("begin: %w", err)
	}
	if err := fn(context.WithValue(ctx, ctxKey{}, t)); err != nil {
		return errors.Join(err, t.Rollback(ctx))
	}
	if err := t.Commit(ctx); err != nil {
		return fmt.Errorf("commit: %w", err)
	}
	return nil
}

// DB returns the transaction in ctx, or the pool when there is none.
func DB(ctx context.Context, pool *pgxpool.Pool) DBTX {
	if t, ok := ctx.Value(ctxKey{}).(pgx.Tx); ok {
		return t
	}
	return pool
}
```

## Domain

```go
// internal/domain/entities/project.go
package entities

import (
	"github.com/google/uuid"
	"github.com/guregu/null/v6"
)

// Project belongs to one workspace.
type Project struct {
	ID          uuid.UUID
	WorkspaceID uuid.UUID
	Name        string
	Note        null.String // nullable column: a null type, not *string
	ArchivedAt  null.Time
}

// AuditEntry records who changed what.
type AuditEntry struct {
	ActorID     uuid.UUID
	WorkspaceID uuid.UUID
	Action      string
	EntityID    uuid.UUID
}
```

```go
// internal/domain/project.go
package domain

import (
	"context"

	"github.com/google/uuid"

	"example.com/app/internal/domain/entities"
)

// ProjectRepository is the persistence port for projects.
type ProjectRepository interface {
	Projects(ctx context.Context, workspaceID uuid.UUID) ([]entities.Project, error)
	CreateProject(ctx context.Context, p entities.Project) (entities.Project, error)
	Audit(ctx context.Context, e entities.AuditEntry) error
}
```

```go
// internal/domain/project/errors.go
package project

import "example.com/app/internal/platform/apperr"

// Errors with stable codes, translated by the client.
var (
	ErrNameRequired = apperr.New(apperr.KindInvalidArgument, "NAME_REQUIRED", "name is required")
	ErrNameTaken    = apperr.New(apperr.KindAlreadyExists, "PROJECT_NAME_TAKEN", "the name is already used")
)
```

```go
// internal/domain/project/validate.go
package project

import (
	"strings"

	"example.com/app/internal/domain/entities"
)

// Validate checks a project before it is written.
func Validate(p entities.Project) error {
	if strings.TrimSpace(p.Name) == "" {
		return ErrNameRequired
	}
	return nil
}
```

## Use case

Authorize, validate, then write and audit in one transaction. The closure's `ctx` shadows the outer one on purpose: it carries the transaction.

```go
// internal/app/project/projects.go
package project

import (
	"context"

	"github.com/google/uuid"

	"example.com/app/internal/domain"
	"example.com/app/internal/domain/entities"
	"example.com/app/internal/domain/project"
	"example.com/app/internal/platform/authz"
	"example.com/app/internal/platform/tx"
)

// Service implements the project use cases. It holds only immutable
// dependencies, so it is a value type.
type Service struct {
	repo domain.ProjectRepository
	tx   tx.Runner
}

// NewService returns a Service.
func NewService(repo domain.ProjectRepository, txr tx.Runner) Service {
	return Service{repo: repo, tx: txr}
}

// ListProjects lists a workspace's projects.
func (s Service) ListProjects(ctx context.Context, workspaceID uuid.UUID) ([]entities.Project, error) {
	if _, err := authz.Require(ctx, workspaceID, authz.PermRead); err != nil {
		return nil, err
	}
	return s.repo.Projects(ctx, workspaceID)
}

// CreateProject adds a project.
func (s Service) CreateProject(ctx context.Context, in entities.Project) (entities.Project, error) {
	p, err := authz.Require(ctx, in.WorkspaceID, authz.PermProjectManage)
	if err != nil {
		return entities.Project{}, err
	}
	if err := project.Validate(in); err != nil {
		return entities.Project{}, err
	}
	var out entities.Project
	err = s.tx.Do(ctx, func(ctx context.Context) error {
		var err error
		if out, err = s.repo.CreateProject(ctx, in); err != nil {
			return err
		}
		return s.repo.Audit(ctx, entities.AuditEntry{
			ActorID: p.UserID, WorkspaceID: in.WorkspaceID, Action: "project.create", EntityID: out.ID,
		})
	})
	if err != nil {
		return entities.Project{}, err
	}
	return out, nil
}
```

An endpoint whose behaviour is postponed keeps the first check and returns `apperr.ErrNotImplemented` after it.

## Repository

The shared connection handling is a named field. Database errors become domain errors here, by constraint name.

```go
// internal/adapter/postgres/conn.go
package postgres

import (
	"context"
	"errors"

	"github.com/jackc/pgx/v5/pgconn"
	"github.com/jackc/pgx/v5/pgxpool"

	"example.com/app/internal/adapter/postgres/sqlcgen"
	"example.com/app/internal/platform/tx"
)

type conn struct {
	pool *pgxpool.Pool
	q    *sqlcgen.Queries // stateless: each call is given its connection
}

func newConn(pool *pgxpool.Pool) conn { return conn{pool: pool, q: sqlcgen.New()} }

// db returns the transaction in ctx, or the pool.
func (c conn) db(ctx context.Context) tx.DBTX { return tx.DB(ctx, c.pool) }

func uniqueViolation(err error, constraint string) bool {
	var pgErr *pgconn.PgError
	return errors.As(err, &pgErr) && pgErr.Code == "23505" && pgErr.ConstraintName == constraint
}
```

```go
// internal/adapter/postgres/project.go
package postgres

import (
	"context"

	"github.com/google/uuid"
	"github.com/jackc/pgx/v5/pgxpool"

	"example.com/app/internal/adapter/postgres/sqlcgen"
	"example.com/app/internal/domain"
	"example.com/app/internal/domain/entities"
	"example.com/app/internal/domain/project"
)

// ProjectRepo implements domain.ProjectRepository.
type ProjectRepo struct{ conn conn }

var _ domain.ProjectRepository = ProjectRepo{}

// NewProjectRepo returns a ProjectRepo.
func NewProjectRepo(pool *pgxpool.Pool) ProjectRepo { return ProjectRepo{conn: newConn(pool)} }

func toProject(p sqlcgen.Project) entities.Project {
	return entities.Project{
		ID: p.ID, WorkspaceID: p.WorkspaceID, Name: p.Name, Note: p.Note, ArchivedAt: p.ArchivedAt,
	}
}

// Projects implements domain.ProjectRepository.
func (r ProjectRepo) Projects(ctx context.Context, workspaceID uuid.UUID) ([]entities.Project, error) {
	rows, err := r.conn.q.ListProjects(ctx, r.conn.db(ctx), workspaceID)
	if err != nil {
		return nil, err
	}
	out := make([]entities.Project, 0, len(rows))
	for _, row := range rows {
		out = append(out, toProject(row))
	}
	return out, nil
}

// CreateProject implements domain.ProjectRepository.
func (r ProjectRepo) CreateProject(ctx context.Context, p entities.Project) (entities.Project, error) {
	row, err := r.conn.q.CreateProject(ctx, r.conn.db(ctx), sqlcgen.CreateProjectParams{
		WorkspaceID: p.WorkspaceID, Name: p.Name, Note: p.Note,
	})
	if uniqueViolation(err, "project_workspace_name_key") {
		return entities.Project{}, project.ErrNameTaken
	}
	if err != nil {
		return entities.Project{}, err
	}
	return toProject(row), nil
}

// Audit implements domain.ProjectRepository.
func (r ProjectRepo) Audit(ctx context.Context, e entities.AuditEntry) error {
	return r.conn.q.InsertAudit(ctx, r.conn.db(ctx), sqlcgen.InsertAuditParams{
		ActorID: e.ActorID, WorkspaceID: e.WorkspaceID, Action: e.Action, EntityID: e.EntityID,
	})
}
```

## Use case test

```go
// internal/app/project/projects_test.go
package project_test

import (
	"context"
	"errors"
	"testing"

	"github.com/google/uuid"

	app "example.com/app/internal/app/project"
	"example.com/app/internal/domain/entities"
	"example.com/app/internal/domain/project"
	"example.com/app/internal/platform/apperr"
	"example.com/app/internal/platform/authz"
)

type fakeRepo struct{ audits []entities.AuditEntry }

func (f *fakeRepo) Projects(context.Context, uuid.UUID) ([]entities.Project, error) { return nil, nil }

func (f *fakeRepo) CreateProject(_ context.Context, p entities.Project) (entities.Project, error) {
	p.ID = uuid.New()
	return p, nil
}

func (f *fakeRepo) Audit(_ context.Context, e entities.AuditEntry) error {
	f.audits = append(f.audits, e)
	return nil
}

type fakeTx struct{}

func (fakeTx) Do(ctx context.Context, fn func(context.Context) error) error { return fn(ctx) }

func TestCreateProject(t *testing.T) {
	t.Parallel()
	ws, elsewhere := uuid.New(), uuid.New()
	tests := []struct {
		name  string
		roles map[uuid.UUID]authz.Role
		title string
		want  error
	}{
		{"admin", map[uuid.UUID]authz.Role{ws: authz.RoleAdmin}, "Alpha", nil},
		{"blank name", map[uuid.UUID]authz.Role{ws: authz.RoleAdmin}, " ", project.ErrNameRequired},
		{"viewer", map[uuid.UUID]authz.Role{ws: authz.RoleViewer}, "Alpha", apperr.ErrPermissionDenied},
		{"outsider", map[uuid.UUID]authz.Role{elsewhere: authz.RoleAdmin}, "Alpha", apperr.ErrNotFound},
	}
	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			t.Parallel()
			repo := &fakeRepo{}
			ctx := authz.WithPrincipal(context.Background(), authz.Principal{UserID: uuid.New(), Roles: tt.roles})
			_, err := app.NewService(repo, fakeTx{}).CreateProject(ctx, entities.Project{WorkspaceID: ws, Name: tt.title})
			if !errors.Is(err, tt.want) {
				t.Fatalf("err = %v, want %v", err, tt.want)
			}
			if audited := len(repo.audits) == 1; audited != (tt.want == nil) {
				t.Errorf("audit entries = %d", len(repo.audits))
			}
		})
	}
}
```

## Typed client

The only file that imports the generated schema. Screens use `$api.useQuery("get", "/api/v1/…", { params })`.

```ts
// web/src/lib/api.ts
import createFetchClient from "openapi-fetch";
import createQueryClient from "openapi-react-query";

import type { components, paths } from "../api/schema";

export const client = createFetchClient<paths>({ credentials: "same-origin" });

/** TanStack Query hooks over the REST API. */
export const $api = createQueryClient(client);

/** A schema by name. */
export type Schema<N extends keyof components["schemas"]> = components["schemas"][N];
```
